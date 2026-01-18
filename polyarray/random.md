# Random Module Specification v0.1

## Overview

This document specifies Polyarray's random number generation module. The design goals are:

1. **Better than NumPy** - No global state, explicit reproducibility, parallel-friendly
2. **Cross-language** - Same semantics across Python, Rust, Go, Zig
3. **High performance** - SIMD optimization, GPU support, modern algorithms
4. **Spec-driven** - Distributions defined in YAML, generated for all targets

## Design Principles

### No Global State

NumPy's legacy `np.random.seed(42)` pattern is **explicitly rejected**. All randomness requires explicit generator construction:

```python
# WRONG - not supported
polyarray.random.seed(42)
x = polyarray.random.normal(0, 1, 10)

# CORRECT - explicit generator
rng = polyarray.random.Generator(seed=42)
x = rng.normal(mean=0.0, std=1.0, shape=(10,))
```

**Rationale**: Global state causes testing fragility, threading issues, and action-at-a-distance bugs.

### Explicit State Management

Generator objects encapsulate mutable state. Users control when and how randomness is seeded:

```python
# Deterministic (for testing)
rng = Generator(seed=42)

# From OS entropy (for production)
rng = Generator()  # Uses system entropy

# Spawn independent streams (for parallelism)
children = rng.spawn(num_workers)
```

### Counter-Based for Parallelism

For GPU and distributed workloads, counter-based PRNGs (Philox) provide stateless deterministic generation:

```python
# Each worker computes f(counter, key) -> random_value
# No coordination needed, perfect reproducibility
```

---

## API Design

### Generator Object

The primary interface is an explicit `Generator` object:

```python
class Generator:
    def __init__(
        self,
        seed: int | None = None,
        algorithm: str = "pcg64",
        mode: str = "auto"
    ):
        """
        Create a random number generator.

        Args:
            seed: Integer seed for reproducibility. None uses OS entropy.
            algorithm: PRNG algorithm ("pcg64", "philox", "xoshiro256")
            mode: Reproducibility mode ("strict", "fast", "auto")
                  "auto" = strict on CPU, fast on GPU
        """

    def spawn(self, n: int) -> list[Generator]:
        """Create n independent child generators for parallel use."""

    def get_state(self) -> dict:
        """Serialize generator state for checkpointing. See § State Serialization."""

    def set_state(self, state: dict) -> None:
        """Restore generator state from checkpoint. See § State Serialization."""
```

### Distribution Methods

All distributions follow a consistent signature:

```python
def distribution(
    self,
    *params,           # Distribution-specific parameters
    shape: tuple = (), # Output shape
    dtype: str = None  # Output dtype (default: float64/int64)
) -> Array:
```

**Parameter naming convention**: Use statistical names (mean, std, shape, scale) not abbreviations.

**Normative:** Float construction rules are defined in `type-system.md` § Numeric Representation.

### Cross-Language Signatures

```python
# Python
rng.normal(mean=0.0, std=1.0, shape=(10,), dtype='float64')

# Rust
rng.normal(0.0, 1.0, [10], Float64)

# Go
rng.Normal(0.0, 1.0, []int{10}, Float64)

# Zig
rng.normal(f64, 0.0, 1.0, .{10})
```

---

## PRNG Algorithms

### Tier 1: Primary (Must Support)

| Algorithm | Use Case | State Size | Speed | Quality |
|-----------|----------|------------|-------|---------|
| **PCG64** | Default, scientific computing | 128-bit | 1.3 cycles/byte | Excellent |
| **Philox** | GPU, parallel, distributed | Stateless | 2-3 cycles/byte | Excellent |

**PCG64** is the default for CPU workloads (NumPy's choice). Fast, compact state, passes all statistical tests.

**Philox** is the default for GPU/parallel workloads. Counter-based design enables perfect parallelism without coordination.

### Tier 2: Secondary

| Algorithm | Use Case | Notes |
|-----------|----------|-------|
| **xoshiro256++** | Speed priority | Slightly lower quality, very fast |
| **ThreeFry** | JAX compatibility | Alternative counter-based |
| **MT19937** | Legacy compatibility only | Large state, deprecated |

### DO NOT Support

- `xoroshiro128+` - Known statistical failures
- `xoshiro256+` - Known statistical failures
- Simple LCGs - Inadequate quality

---

## BitGenerator Interface

### Purpose

The BitGenerator interface is a uniform abstraction layer that allows distributions to consume random bits from any PRNG algorithm, regardless of its internal implementation model. This abstraction is critical for two reasons:

1. **Distribution portability**: A single distribution implementation (e.g., normal via Ziggurat) works with any BitGenerator, whether it's PCG64, Philox, xoshiro256, or future algorithms.

2. **Cross-language consistency**: All language implementations expose the same interface, ensuring that distribution code is structurally identical across Python/Rust/Go/Zig.

**The Fundamental Problem:**

PRNGs fall into two fundamentally different architectural models:

- **Stateful PRNGs** (PCG64, xoshiro256, MT19937): Have internal mutable state that advances on each call. The interface is `next_u64(self) -> u64`, which mutates `self.state` and returns a random value.

- **Counter-based PRNGs** (Philox, ThreeFry): Are stateless pure functions `f(counter, key) -> u64`. No internal state mutation—the same inputs always produce the same output.

Distributions need a unified interface that works with both models. The BitGenerator interface provides this unification by having counter-based PRNGs maintain an internal counter that increments on each call, emulating the stateful interface.

### Core Interface (Normative)

All BitGenerator implementations MUST provide these three methods:

**Trait Definition (Rust-style syntax for clarity):**

```rust
trait BitGenerator {
    /// Generate the next random u32
    fn next_u32(&mut self) -> u32;

    /// Generate the next random u64
    fn next_u64(&mut self) -> u64;

    /// Fill a byte slice with random data
    fn fill_bytes(&mut self, dest: &mut [u8]);
}
```

**Requirements:**

1. **Mutability**: All methods take `&mut self` (or equivalent in other languages). Even counter-based PRNGs must maintain internal counter state.

2. **Independence**: Successive calls to `next_u32()` or `next_u64()` MUST produce independent random values from the underlying PRNG stream.

3. **No skipping**: Calling `next_u32()` twice must not skip any values that would have been returned by `next_u64()`. Implementations MUST carefully manage bit streams (see § Bit Stream Consistency).

4. **Determinism**: Same seed + same sequence of method calls → same outputs (in strict mode).

### Block Generation Interface (Optional)

For SIMD and vectorized implementations, BitGenerators MAY additionally implement:

```rust
trait BlockGenerator: BitGenerator {
    /// Generate 4 random u32 values at once (for SIMD)
    fn next_u32x4(&mut self) -> [u32; 4];

    /// Generate 4 random u64 values at once (for SIMD)
    fn next_u64x4(&mut self) -> [u64; 4];

    /// Generate 8 random u32 values at once (for AVX-512)
    fn next_u32x8(&mut self) -> [u32; 8];

    /// Generate 8 random u64 values at once (for AVX-512)
    fn next_u64x8(&mut self) -> [u64; 8];
}
```

**Note**: Block generation is optional but highly recommended for performance. Counter-based PRNGs (Philox, ThreeFry) can generate blocks efficiently since they are naturally parallelizable. Stateful PRNGs must generate values sequentially but can batch operations.

### Implementation Model: Stateful PRNGs

**Example: PCG64**

Stateful PRNGs naturally implement the interface by calling their state transition function:

```rust
struct PCG64 {
    state: u128,
    increment: u128,
}

impl BitGenerator for PCG64 {
    fn next_u64(&mut self) -> u64 {
        // 1. Save old state for output
        let old_state = self.state;

        // 2. Advance state: LCG step
        self.state = self.state
            .wrapping_mul(PCG_MULTIPLIER)
            .wrapping_add(self.increment);

        // 3. Apply output permutation (XSH-RR)
        let xorshifted = (((old_state >> 18) ^ old_state) >> 27) as u64;
        let rot = (old_state >> 59) as u32;
        xorshifted.rotate_right(rot)
    }

    fn next_u32(&mut self) -> u32 {
        // For efficiency, generate u64 and return upper 32 bits
        // (lower bits have slightly lower quality in LCGs)
        (self.next_u64() >> 32) as u32
    }

    fn fill_bytes(&mut self, dest: &mut [u8]) {
        // Fill in u64 chunks, handle remainder
        let mut i = 0;
        while i + 8 <= dest.len() {
            let value = self.next_u64();
            dest[i..i+8].copy_from_slice(&value.to_le_bytes());
            i += 8;
        }
        // Handle remainder
        if i < dest.len() {
            let value = self.next_u64();
            let bytes = value.to_le_bytes();
            dest[i..].copy_from_slice(&bytes[..dest.len() - i]);
        }
    }
}
```

**Key Properties:**
- Internal state mutates on each call
- Output is a function of the previous state
- Naturally stateful—interface matches implementation

### Implementation Model: Counter-Based PRNGs

**Example: Philox4x64**

Counter-based PRNGs must maintain an internal counter to emulate the stateful interface:

```rust
struct Philox4x64 {
    key: [u64; 2],           // Fixed key (from seed)
    counter: [u64; 4],       // Mutable counter (increments each block)
    buffer: [u64; 4],        // Pre-generated values
    buffer_index: usize,     // Current position in buffer
}

impl BitGenerator for Philox4x64 {
    fn next_u64(&mut self) -> u64 {
        // Check if buffer is exhausted
        if self.buffer_index >= 4 {
            // Generate next block: apply 10-round Philox permutation
            self.buffer = philox_10_rounds(self.counter, self.key);

            // Increment counter (treating as 256-bit integer)
            self.counter[0] = self.counter[0].wrapping_add(1);
            if self.counter[0] == 0 {
                self.counter[1] = self.counter[1].wrapping_add(1);
                if self.counter[1] == 0 {
                    self.counter[2] = self.counter[2].wrapping_add(1);
                    if self.counter[2] == 0 {
                        self.counter[3] = self.counter[3].wrapping_add(1);
                    }
                }
            }

            self.buffer_index = 0;
        }

        // Return next value from buffer
        let value = self.buffer[self.buffer_index];
        self.buffer_index += 1;
        value
    }

    fn next_u32(&mut self) -> u32 {
        (self.next_u64() >> 32) as u32
    }

    fn fill_bytes(&mut self, dest: &mut [u8]) {
        // Similar to PCG64, but can optimize by generating blocks
        // when buffer is exhausted
        let mut i = 0;
        while i + 8 <= dest.len() {
            let value = self.next_u64();
            dest[i..i+8].copy_from_slice(&value.to_le_bytes());
            i += 8;
        }
        if i < dest.len() {
            let value = self.next_u64();
            let bytes = value.to_le_bytes();
            dest[i..].copy_from_slice(&bytes[..dest.len() - i]);
        }
    }
}

impl BlockGenerator for Philox4x64 {
    fn next_u64x4(&mut self) -> [u64; 4] {
        // Philox naturally generates blocks of 4
        // Ensure buffer is fresh
        if self.buffer_index != 4 {
            // Partial consumption—flush buffer
            while self.buffer_index < 4 {
                let _ = self.next_u64();
            }
        }

        // Generate next block
        let block = philox_10_rounds(self.counter, self.key);

        // Increment counter
        self.counter[0] = self.counter[0].wrapping_add(1);
        if self.counter[0] == 0 {
            self.counter[1] = self.counter[1].wrapping_add(1);
            // ... (carry propagation as above)
        }

        // Buffer is now consumed
        self.buffer_index = 4;

        block
    }
}
```

**Key Properties:**
- Internal counter increments on each block generation
- Stateless pure function `philox_10_rounds(counter, key)` is called
- Buffer caches generated values to amortize cost
- Interface appears stateful to consumers

**Why This Matters:**
- Distributions call `next_u64()` without caring whether the underlying PRNG is stateful or counter-based
- Counter-based PRNGs can still be used for GPU parallelism by directly calling the low-level `philox_10_rounds()` function with specific counter ranges
- The high-level interface provides ease of use; the low-level function provides parallelism

### Bit Stream Consistency

**Critical Requirement**: The sequence of bits produced must be independent of which methods are called.

**Example Problem:**

```python
# These two code paths MUST produce the same distribution samples
rng1 = Generator(seed=42)
rng2 = Generator(seed=42)

# Path 1: Use next_u64()
x1 = rng1.next_u64()
y1 = rng1.normal()

# Path 2: Use next_u32() twice
x2_low = rng2.next_u32()
x2_high = rng2.next_u32()
x2 = (x2_high << 32) | x2_low
y2 = rng2.normal()

# Requirement: y1 == y2 (same normal sample)
```

**Solution**: Implementations must carefully track bit consumption. Common approaches:

1. **Buffered approach**: Always generate u64, cache unused bits for next_u32()
2. **Lazy approach**: Track whether last call was next_u32(), combine with next if needed
3. **Separate streams**: next_u32() and next_u64() draw from independent streams (NOT RECOMMENDED—breaks consistency)

**Normative Rule**: All Polyarray implementations MUST use the buffered approach to ensure cross-language consistency.

### Distribution Bit Consumption (Normative)

For reproducibility, distributions MUST consume a fixed number of bits per sample:

| Distribution | Bits Consumed | Method Calls |
|--------------|---------------|--------------|
| `uniform(f64)` | 64 bits | 1× `next_u64()` |
| `uniform(f32)` | 32 bits | 1× `next_u32()` |
| `normal(f64)` | 64-128 bits | 1-2× `next_u64()` (Ziggurat: 98.9% use 1, 1.1% use 2) |
| `normal(f32)` | 32-64 bits | 1-2× `next_u32()` |
| `exponential(f64)` | 64-128 bits | 1-2× `next_u64()` (Ziggurat) |
| `integers(u64)` | 64+ bits | 1+ × `next_u64()` (rejection sampling for ranges) |
| `categorical(n)` | 64 bits | 1× `next_u64()` (Alias method) |

**Variable Consumption Note**: Distributions using rejection sampling (normal, integers with ranges) may consume different numbers of bits depending on random luck. This is acceptable as long as:
1. The algorithm is specified precisely
2. Same PRNG state → same bit sequence → same rejection decisions → same sample

**Example: Normal Distribution (Ziggurat)**

```rust
fn sample_normal(&mut self, mean: f64, std: f64) -> f64 {
    loop {
        let bits = self.next_u64();
        let i = (bits & 0xFF) as usize;  // Layer index
        let x = bits as i64 as f64 * ZIGGURAT_X[i];

        if bits < ZIGGURAT_THRESHOLD[i] {
            // Fast path: 98.9% of samples
            return mean + x * std;
        }

        // Slow path: rejection sampling (may consume more bits)
        let y = self.next_u64() as f64 / (u64::MAX as f64);
        if y < exp(-0.5 * x * x) {
            return mean + x * std;
        }
        // Rejected—loop and try again
    }
}
```

**Reproducibility Guarantee**: Given the same starting PRNG state, the Ziggurat algorithm will make the same rejection decisions, consume the same sequence of `next_u64()` calls, and produce the same sample. This is true even though the number of bits consumed varies per sample.

### Cross-Language Signatures

All languages expose the same interface with idiomatic syntax:

**Python:**
```python
class BitGenerator:
    def next_u32(self) -> int:
        """Generate next random u32 (0 to 2^32-1)"""

    def next_u64(self) -> int:
        """Generate next random u64 (0 to 2^64-1)"""

    def fill_bytes(self, dest: bytearray) -> None:
        """Fill bytearray with random bytes in-place"""

# Usage
rng = PCG64(seed=42)
value = rng.next_u64()
buffer = bytearray(1024)
rng.fill_bytes(buffer)
```

**Rust:**
```rust
pub trait BitGenerator {
    fn next_u32(&mut self) -> u32;
    fn next_u64(&mut self) -> u64;
    fn fill_bytes(&mut self, dest: &mut [u8]);
}

// Usage
let mut rng = PCG64::new(42);
let value = rng.next_u64();
let mut buffer = [0u8; 1024];
rng.fill_bytes(&mut buffer);
```

**Go:**
```go
type BitGenerator interface {
    NextU32() uint32
    NextU64() uint64
    FillBytes(dest []byte)
}

// Usage
rng := pcg64.New(42)
value := rng.NextU64()
buffer := make([]byte, 1024)
rng.FillBytes(buffer)
```

**Zig:**
```zig
pub const BitGenerator = struct {
    next_u32Fn: *const fn (*anyopaque) u32,
    next_u64Fn: *const fn (*anyopaque) u64,
    fill_bytesFn: *const fn (*anyopaque, []u8) void,
    ptr: *anyopaque,

    pub fn next_u32(self: *BitGenerator) u32 {
        return self.next_u32Fn(self.ptr);
    }

    pub fn next_u64(self: *BitGenerator) u64 {
        return self.next_u64Fn(self.ptr);
    }

    pub fn fill_bytes(self: *BitGenerator, dest: []u8) void {
        self.fill_bytesFn(self.ptr, dest);
    }
};

// Usage
var rng = PCG64.init(42);
const value = rng.next_u64();
var buffer: [1024]u8 = undefined;
rng.fill_bytes(&buffer);
```

**Note on Zig**: Uses fat pointer pattern (vtable + pointer) for trait-like behavior since Zig doesn't have native traits. Alternatively, can use comptime generics for zero-cost abstraction.

### Why This Matters for Reproducibility

The BitGenerator interface is the **reproducibility boundary**. For cross-language consistency:

1. **Same PRNG algorithm** (e.g., PCG64) with **same seed** must produce the **same sequence** of `next_u64()` outputs across Python/Rust/Go/Zig.

2. **Same distribution algorithm** (e.g., Ziggurat) calling the **same sequence** of `next_u64()` must produce the **same samples** across all languages.

3. **Bit consumption order matters**: If Python's `normal()` calls `next_u64()` twice, Rust's `normal()` must also call it exactly twice in the same order.

**Anti-Pattern (FORBIDDEN):**

```python
# Python implementation
def normal(self):
    # Consumes 1-2 calls depending on rejection
    return ziggurat(self.next_u64())

# Rust implementation
fn normal(&mut self) -> f64 {
    // Consumes exactly 1 call, uses different algorithm
    box_muller(self.next_u64())  // WRONG—different bit consumption!
}
```

**Correct Pattern:**

```python
# Python implementation
def normal(self):
    return ziggurat_normal(self.next_u64, self.next_u64)

# Rust implementation
fn normal(&mut self) -> f64 {
    ziggurat_normal(|| self.next_u64(), || self.next_u64())
}
```

Both use the same Ziggurat algorithm, make the same rejection decisions, consume bits in the same order → same output.

### Testing Requirements

All BitGenerator implementations MUST pass the following conformance tests:

**Test 1: Basic Determinism**
```
seed = 42
rng = BitGenerator(seed)
values = [rng.next_u64() for _ in range(1000)]

# Reset and regenerate
rng = BitGenerator(seed)
values2 = [rng.next_u64() for _ in range(1000)]

assert values == values2  # Must be identical
```

**Test 2: Cross-Language Consistency**
```
# Generate test vectors in reference implementation (Rust)
seed = 0x123456789abcdef0
rng = PCG64(seed)
expected = [rng.next_u64() for _ in range(100)]

# All other language implementations must match
# (Test vectors checked into repo: tests/fixtures/prng_test_vectors.yml)
```

**Test 3: Bit Stream Consistency**
```
rng1 = BitGenerator(seed=42)
rng2 = BitGenerator(seed=42)

# Different method calls, same bit stream
a = rng1.next_u32()
b = rng1.next_u32()
c = rng1.next_u64()

d = rng2.next_u64()
e = rng2.next_u64()

# Verify bit streams are equivalent
assert (a, b, c, d, e) produces same distribution samples downstream
```

**Test 4: Statistical Quality**
```
# All implementations must pass:
# - TestU01 SmallCrush (quick sanity check)
# - TestU01 Crush (standard battery)
# - TestU01 BigCrush (comprehensive, for Tier 1 PRNGs)
# - PractRand (detect weak low-order bits)
```

**Test 5: Block Generation Consistency**
```
rng1 = BitGenerator(seed=42)
rng2 = BitGenerator(seed=42)

# Scalar path
scalar = [rng1.next_u64() for _ in range(16)]

# Block path
blocks = [rng2.next_u64x4() for _ in range(4)]
block_flat = [v for block in blocks for v in block]

assert scalar == block_flat  # Block and scalar must match
```

### Implementation Notes

**Performance Considerations:**

1. **Buffering overhead**: Counter-based PRNGs have buffering overhead (~10-20% for scalar consumption). Use block generation when possible.

2. **Inlining**: `next_u32()` and `next_u64()` are hot paths—mark as `inline` in languages that support it.

3. **SIMD**: BlockGenerator enables SIMD optimizations. Philox can generate 4×u64 in parallel with AVX2.

4. **GPU**: On GPU, bypass BitGenerator interface and call counter-based function directly with thread-specific counters.

**Debugging:**

When debugging reproducibility issues:

1. Log the sequence of `next_u64()` outputs—if these match across languages, the PRNG is correct.
2. Compare distribution bit consumption counts—if Python's `normal()` consumes 147 calls and Rust's consumes 146, you've found the bug.
3. Use fixed test vectors (checked into repo) to validate implementations.

### References

- **NumPy BitGenerator**: https://numpy.org/doc/stable/reference/random/bit_generators/index.html
- **Rust rand_core::RngCore**: https://docs.rs/rand_core/latest/rand_core/trait.RngCore.html
- **Random123 paper** (Philox/ThreeFry): https://www.thesalmons.org/john/random123/papers/random123sc11.pdf
- **PCG paper**: O'Neill, M.E. "PCG: A Family of Simple Fast Space-Efficient Statistically Good Algorithms for Random Number Generation" (2014)
- **Ziggurat algorithm**: Marsaglia & Tsang "The Ziggurat Method for Generating Random Variables" (2000)

---

## Distributions

### Phase 1: Essential (MVP)

**Continuous**:

| Distribution | Signature | Algorithm |
|--------------|-----------|-----------|
| `uniform` | `(low, high, shape, dtype)` | Direct scaling |
| `normal` | `(mean, std, shape, dtype)` | Ziggurat |
| `exponential` | `(scale, shape, dtype)` | Ziggurat |

**Discrete**:

| Distribution | Signature | Algorithm |
|--------------|-----------|-----------|
| `integers` | `(low, high, shape, dtype)` | Masked rejection |
| `bernoulli` | `(p, shape, dtype)` | Comparison |
| `categorical` | `(probs, shape)` | Alias method |

### Phase 2: Important

| Distribution | Signature | Algorithm |
|--------------|-----------|-----------|
| `gamma` | `(shape, scale, out_shape, dtype)` | Marsaglia-Tsang |
| `beta` | `(a, b, shape, dtype)` | Cheng's/Johnk's |
| `binomial` | `(n, p, shape, dtype)` | BTPE |
| `poisson` | `(lam, shape, dtype)` | PTRS |
| `multinomial` | `(n, pvals, shape)` | Sequential binomial |

### Phase 3: Multivariate

| Distribution | Signature | Algorithm |
|--------------|-----------|-----------|
| `multivariate_normal` | `(mean, cov, shape)` | Cholesky decomposition |
| `dirichlet` | `(alpha, shape)` | Gamma + normalization |

### Phase 4: Nice-to-Have

Log-normal, Student's t, Laplace, Cauchy, Weibull, geometric, negative binomial, chi-squared, etc.

---

## Parallel Generation

### Problem Statement

Naive parallelism breaks reproducibility:

```python
# BROKEN - correlated streams
for i in range(num_workers):
    rng = Generator(seed=42 + i)  # Adjacent seeds correlate!
```

### Solution: Spawn Method

```python
# CORRECT - cryptographically independent streams
parent = Generator(seed=42)
children = parent.spawn(num_workers)

# Distribute children to workers
results = parallel_map(lambda rng: rng.normal(shape=(1000,)), children)
```

### Spawn Algorithm Specification (Normative)

All implementations MUST use the following algorithm for `spawn()` to ensure cross-language consistency.

#### Algorithm: SplitMix64-Based Spawn

**Input:**
- `parent_seed`: `uint64` - Parent generator's seed or internal state material
- `child_index`: `uint64` - Zero-based index of child (0, 1, 2, ...)

**Output:**
- `child_seed`: `uint64` - Seed for child generator

**Algorithm:**

```
1. Combine inputs with domain separation:
   state = parent_seed + child_index * 0x9e3779b97f4a7c15

2. Apply SplitMix64 mixing function:
   z = state + 0x9e3779b97f4a7c15
   z = (z ^ (z >> 30)) * 0xbf58476d1ce4e5b9
   z = (z ^ (z >> 27)) * 0x94d049bb133111eb
   child_seed = z ^ (z >> 31)

3. Return child_seed
```

**Constants:**
- `0x9e3779b97f4a7c15` = φ × 2^64, where φ = (√5 - 1)/2 (golden ratio)
- `0xbf58476d1ce4e5b9` = SplitMix64 multiplier 1
- `0x94d049bb133111eb` = SplitMix64 multiplier 2

**Operations:**
- All arithmetic is unsigned 64-bit modulo 2^64
- `>>` denotes logical right shift (zero-fill)
- `*` denotes 64-bit multiplication (low 64 bits of result)
- `^` denotes bitwise XOR
- `+` denotes addition modulo 2^64

#### SplitMix64 Function Pseudocode

For reference implementations, the complete SplitMix64 mixing function:

```c
uint64_t splitmix64_mix(uint64_t input) {
    uint64_t z = input + 0x9e3779b97f4a7c15;
    z = (z ^ (z >> 30)) * 0xbf58476d1ce4e5b9;
    z = (z ^ (z >> 27)) * 0x94d049bb133111eb;
    return z ^ (z >> 31);
}

uint64_t spawn_child_seed(uint64_t parent_seed, uint64_t child_index) {
    // Domain separation: combine parent seed and child index
    uint64_t state = parent_seed + child_index * 0x9e3779b97f4a7c15;

    // Apply mixing function
    return splitmix64_mix(state);
}
```

#### Domain Separation Strategy

The algorithm uses **additive domain separation** to ensure different child indices produce independent seeds:

1. **Golden ratio multiplication**: `child_index * 0x9e3779b97f4a7c15` spreads indices across the 64-bit space
2. **Addition with parent seed**: Combines parent material with child-specific offset
3. **SplitMix64 mixing**: Ensures avalanche property (single bit change affects ~50% of output bits)

**Property**: Different `child_index` values produce statistically independent `child_seed` values with high probability.

#### Collision Probability Analysis

The spawn algorithm provides **probabilistic independence** with the following collision guarantees:

**Birthday Paradox Bound:**

For `n` children spawned from the same parent:

```
P(collision) ≈ n² / (2 × 2^64)
            = n² / 2^65
```

**Practical Examples:**

| Number of Children | Collision Probability | Safety |
|-------------------|----------------------|---------|
| 1,000 | ~2.7 × 10^-14 | Negligible |
| 100,000 | ~2.7 × 10^-10 | Negligible |
| 1,000,000 | ~2.7 × 10^-8 | Acceptable |
| 10^9 | ~27 | Collision likely |

**Recommendation**: Use 64-bit spawn for up to 10^6 parallel streams. For larger parallelism requirements (>10^6 streams), consider extending to 128-bit seeds (see § 128-bit Extension).

#### Mathematical Properties

**Avalanche Property:**
- Single bit change in `parent_seed` or `child_index` → ~50% output bits flip
- Ensures statistical independence between children

**Non-Fixed Points:**
- No common `(parent_seed, child_index)` pair satisfies `spawn(s, i) = s`
- Prevents degenerate cases where child inherits parent seed unchanged

**Bijective on Increments:**
- Sequential `child_index` values explore the full period of SplitMix64
- No short cycles or collisions for sequential spawns

#### Cross-Language Implementation Requirements

Implementations MUST:

1. **Use unsigned 64-bit integers** for all arithmetic
2. **Implement modulo 2^64 arithmetic** (natural wraparound for uint64)
3. **Use logical right shifts** (zero-fill, not sign-extend)
4. **Match exact constants** (no substitutions)
5. **Produce identical output** for same `(parent_seed, child_index)` pair

**Platform-Specific Notes:**

**Python:**
```python
# Mask to 64 bits (Python int is arbitrary precision)
def spawn_child_seed(parent_seed: int, child_index: int) -> int:
    MASK_64 = 0xFFFFFFFFFFFFFFFF
    state = (parent_seed + child_index * 0x9e3779b97f4a7c15) & MASK_64
    z = (state + 0x9e3779b97f4a7c15) & MASK_64
    z = ((z ^ (z >> 30)) * 0xbf58476d1ce4e5b9) & MASK_64
    z = ((z ^ (z >> 27)) * 0x94d049bb133111eb) & MASK_64
    return (z ^ (z >> 31)) & MASK_64
```

**Rust:**
```rust
// Native uint64 arithmetic
fn spawn_child_seed(parent_seed: u64, child_index: u64) -> u64 {
    let state = parent_seed.wrapping_add(child_index.wrapping_mul(0x9e3779b97f4a7c15));
    let mut z = state.wrapping_add(0x9e3779b97f4a7c15);
    z = (z ^ (z >> 30)).wrapping_mul(0xbf58476d1ce4e5b9);
    z = (z ^ (z >> 27)).wrapping_mul(0x94d049bb133111eb);
    z ^ (z >> 31)
}
```

**Go:**
```go
// Native uint64 arithmetic (wraparound is defined)
func spawnChildSeed(parentSeed uint64, childIndex uint64) uint64 {
    state := parentSeed + childIndex * 0x9e3779b97f4a7c15
    z := state + 0x9e3779b97f4a7c15
    z = (z ^ (z >> 30)) * 0xbf58476d1ce4e5b9
    z = (z ^ (z >> 27)) * 0x94d049bb133111eb
    return z ^ (z >> 31)
}
```

**Zig:**
```zig
// Native u64 arithmetic (wraparound is defined for unsigned)
fn spawnChildSeed(parent_seed: u64, child_index: u64) u64 {
    const state = parent_seed +% child_index *% 0x9e3779b97f4a7c15;
    var z = state +% 0x9e3779b97f4a7c15;
    z = (z ^ (z >> 30)) *% 0xbf58476d1ce4e5b9;
    z = (z ^ (z >> 27)) *% 0x94d049bb133111eb;
    return z ^ (z >> 31);
}
```

#### Test Vectors (Normative)

Implementations MUST produce these exact outputs for conformance:

**Test Case 1: Zero parent, sequential children**
```
parent_seed = 0x0000000000000000
child_index = 0 → child_seed = 0xe220a8397b1dcdaf
child_index = 1 → child_seed = 0x6e789e6aa1b965f4
child_index = 2 → child_seed = 0x06c45d188009454f
child_index = 3 → child_seed = 0xf88bb8a8724c81ec
```

**Test Case 2: Standard parent**
```
parent_seed = 0x123456789abcdef0
child_index = 0 → child_seed = 0x161922c645ce50e8
child_index = 1 → child_seed = 0xad760cafa1697b60
child_index = 2 → child_seed = 0x3501ff44902ca50d
child_index = 3 → child_seed = 0x417cb9a826d831df
```

**Test Case 3: Maximum parent**
```
parent_seed = 0xffffffffffffffff
child_index = 0 → child_seed = 0xe4d971771b652c20
child_index = 1 → child_seed = 0xe99ff867dbf682c9
child_index = 2 → child_seed = 0x382ff84cb27281e9
child_index = 3 → child_seed = 0x6d1db36ccba982d2
```

**Test Case 4: Large child index**
```
parent_seed = 0x0123456789abcdef
child_index = 1000000 → child_seed = 0x419d3ee200d2fe3f
child_index = 4294967296 (2^32) → child_seed = 0xa6fb94d5ae1fc3f3
child_index = 281474976710656 (2^48) → child_seed = 0x0b78aa4a0aad369c
```

**Validation:**
Implementations should include unit tests verifying all test vectors match exactly.

#### 128-bit Extension (Optional)

For extreme parallelism (>10^6 streams), implementations MAY support 128-bit seeds:

**Input:**
- `parent_seed_low`, `parent_seed_high`: `uint64` (128-bit seed as two words)
- `child_index`: `uint64`

**Algorithm:**
```
1. Derive low word:
   state_low = parent_seed_low + child_index * 0x9e3779b97f4a7c15
   child_seed_low = splitmix64_mix(state_low)

2. Derive high word:
   state_high = parent_seed_high + child_index
   child_seed_high = splitmix64_mix(state_high)

3. Return (child_seed_low, child_seed_high)
```

**Collision Probability (128-bit):**
```
P(collision) ≈ n² / 2^129
```

Safe for up to 10^18 children (exceeds any practical application).

**Note**: 128-bit extension is OPTIONAL. All implementations MUST support 64-bit spawn. 128-bit support is for future-proofing and specialized high-performance computing workloads.

#### Properties and Guarantees

**What This Algorithm Guarantees:**

1. **Cross-language consistency**: Same `(parent_seed, child_index)` → same `child_seed` across Python/Rust/Go/Zig
2. **Statistical independence**: Children have negligible correlation (passes BigCrush, PractRand tests)
3. **No short cycles**: Explores full 64-bit space with uniform distribution
4. **Fast execution**: 7 operations per spawn (~5-10ns on modern CPUs)
5. **Deterministic**: Same inputs always produce same outputs

**What This Algorithm Does NOT Guarantee:**

1. **Perfect mathematical independence**: Probabilistic, not deterministic (use Threefry for zero collision probability)
2. **Cryptographic security**: Not designed for cryptographic use (use ChaCha or BLAKE3 for crypto)
3. **>10^6 children safety**: Collision probability becomes non-negligible (use 128-bit extension)

#### References

- **SplitMix64**: Vigna, S. "Fast splittable pseudorandom number generators." (2014) https://prng.di.unimi.it/splitmix64.c
- **NumPy SeedSequence**: NEP 19, NumPy Random API redesign
- **Golden Ratio Constant**: Knuth, TAOCP Vol 3, Section 6.4
- **Birthday Paradox**: Applied to PRNG collision analysis
- **Research Report**: `reports/spawn-algorithm-research.md` - Comprehensive algorithm survey

### GPU/Distributed: Counter-Based

For GPU kernels, use Philox with counter splitting:

```python
# Each GPU thread computes: philox(thread_counter, global_key)
# No synchronization, perfect reproducibility
key = random.key(42)
# Thread i uses counter range [i*N, (i+1)*N)
```

---

## State Serialization

Generator state can be serialized for checkpointing and cross-language interoperability.

### Format: JSON (Normative)

All implementations MUST support JSON serialization with this schema:

```json
{
  "polyarray_rng_version": 1,
  "algorithm": "pcg64",
  "state": { ... },
  "metadata": { ... }
}
```

### Schema Definition

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `polyarray_rng_version` | int | Yes | Schema version (currently 1) |
| `algorithm` | string | Yes | Algorithm identifier: "pcg64", "philox", "xoshiro256" |
| `state` | object | Yes | Algorithm-specific state (see below) |
| `metadata` | object | No | Optional: seed, spawn_path, timestamp |

### Algorithm-Specific State

**PCG64:**
```json
{
  "state": "332618923874612837461287346",
  "inc": "268201498237498237498273"
}
```
- `state`: 128-bit integer as decimal string
- `inc`: 128-bit increment as decimal string (must be odd)

**Philox:**
```json
{
  "counter": ["0", "0", "0", "0"],
  "key": ["12345678901234", "98765432109876"]
}
```
- `counter`: 4×64-bit integers as decimal strings
- `key`: 2×64-bit integers as decimal strings

**Xoshiro256:**
```json
{
  "s": ["123456789", "987654321", "456789123", "321987654"]
}
```
- `s`: 4×64-bit integers as decimal strings

### Large Integer Encoding

Integers exceeding 53 bits (JavaScript safe integer limit) MUST be encoded as decimal strings:

```python
# Python
state["value"] = str(large_int)

# Rust
state["value"] = large_int.to_string()

# Go
state["value"] = strconv.FormatUint(large_int, 10)
```

### Metadata (Optional)

```json
{
  "metadata": {
    "seed": 42,
    "spawn_path": [0, 3, 7],
    "created_at": "2026-01-04T12:00:00Z",
    "library_version": "0.1.0"
  }
}
```

- `seed`: Original seed (if known)
- `spawn_path`: Index path from root generator (for parallel tracking)
- `created_at`: ISO 8601 timestamp
- `library_version`: Polyarray version that created this state

### Validation Requirements

On `set_state()`, implementations MUST:

1. **Check version**: Reject if `polyarray_rng_version > supported_version`
2. **Check algorithm**: Reject if algorithm doesn't match generator type
3. **Validate state**: Algorithm-specific checks (e.g., PCG64 increment must be odd)
4. **Fail clearly**: Error message must identify the validation failure

```python
# Example error
ValueError: Invalid RNG state: PCG64 increment must be odd, got 246802...
```

### Versioning Policy

- **Version 1**: Initial schema (this document)
- **Minor additions**: New optional fields are backward-compatible
- **Breaking changes**: Increment `polyarray_rng_version`, old states rejected with clear error

### API

```python
# Python
state = rng.get_state()          # Returns dict (JSON-serializable)
json_str = rng.to_json()         # Returns JSON string
rng.set_state(state)             # From dict
rng = Generator.from_json(s)     # From JSON string

# Rust
let state = rng.get_state();     // Returns serde_json::Value
let json = rng.to_json()?;       // Returns String
rng.set_state(&state)?;          // From Value

# Go
state := rng.GetState()          // Returns map[string]interface{}
jsonBytes := rng.ToJSON()        // Returns []byte
rng.SetState(state)              // From map
```

---

## Hardware Acceleration

### GPU Support

| Platform | Fast Mode | Strict Mode |
|----------|-----------|-------------|
| NVIDIA | cuRAND (Philox, XORWOW) | Polyarray Philox shader |
| AMD | rocRAND/hipRAND (Philox, XORWOW) | Polyarray Philox shader |
| Apple Metal | Polyarray Philox shader | Polyarray Philox shader |
| WebGPU | Polyarray PCG hash shader | Polyarray PCG hash shader |

**Note**: Fast mode uses vendor libraries where available (cuRAND, rocRAND) for best performance. Strict mode always uses Polyarray-native implementations for cross-platform reproducibility. Metal and WebGPU have no vendor RNG libraries, so both modes use our shader implementations.

### SIMD Optimization

| Platform | ISA | Speedup |
|----------|-----|---------|
| x86-64 | AVX2 | 2-4x |
| x86-64 | AVX-512 | 4-8x |
| ARM | NEON | 2-4x |
| WASM | SIMD128 | 2x |

PCG and xoshiro algorithms vectorize efficiently.

### Hardware Entropy

For seeding (not bulk generation):

| Platform | API |
|----------|-----|
| Linux | `getrandom()` |
| Windows | `BCryptGenRandom()` |
| macOS | `getentropy()` |
| Browser | `crypto.getRandomValues()` |
| x86 | RDSEED instruction |

---

## Reproducibility Policy

### Reproducibility Modes

Polyarray random supports two reproducibility modes:

| Mode | Guarantee | Backends | Use Case |
|------|-----------|----------|----------|
| **Strict** | Bit-exact across languages/platforms | Polyarray-native implementations only | Scientific reproducibility, testing |
| **Fast** | Same distribution, not bit-exact | Vendor libraries (cuRAND, rocRAND) | Production performance |

**Strict Mode (default for CPU):**
- Uses Polyarray's own PCG64/Philox implementations
- Same seed → same bits across Python/Rust/Go/Zig
- Same seed → same bits across CPU platforms
- Suitable for: reproducible experiments, cross-language tests, debugging

**Fast Mode (default for GPU):**
- Uses vendor libraries (cuRAND on NVIDIA, rocRAND on AMD)
- Same seed → same distribution, NOT same bits
- May vary across: library versions, GPU architectures, driver versions
- Suitable for: production ML training, performance-critical workloads

**Selecting Mode:**
```python
# Strict mode (explicit)
rng = Generator(seed=42, mode="strict")

# Fast mode (explicit)
rng = Generator(seed=42, mode="fast")

# Default behavior
rng = Generator(seed=42)  # CPU: strict, GPU: fast
```

**Note:** Strict mode on GPU uses Polyarray-native Philox shader implementations, which may be slower than vendor libraries but guarantee cross-platform reproducibility.

### What We Guarantee

1. **Strict mode: Same seed + same version = same output** (bit-exact)
2. **Fast mode: Same seed + same version + same backend = same distribution** (not bit-exact)
3. **Cross-language consistency** in strict mode for specified distributions
4. **Parallel spawn produces independent streams**

### What We Do NOT Guarantee

1. **Cross-version reproducibility** - Algorithms may improve
2. **Cross-platform floating-point in fast mode** - Rounding may differ
3. **GPU execution order** - Use explicit counter ranges
4. **Bit-exact consistency across vendor library versions** in fast mode

### Recommendation

For strict reproducibility:
- Pin polyarray version
- Pin backend library versions
- Use explicit seeds
- Save random outputs for regression testing

---

## Sampling Algorithms

### Ziggurat (Normal, Exponential)

Gold standard for normal/exponential sampling:
- 98.9% acceptance rate
- ~15M samples/sec on modest hardware
- Two 256-entry lookup tables

### Alias Method (Categorical)

O(1) sampling after O(n) preprocessing:
- Essential for discrete distributions
- Precompute alias table once
- Fast sampling with one random integer

### Marsaglia-Tsang (Gamma)

Fast gamma sampling for shape >= 1:
- High acceptance rate
- Squeeze + rejection
- Special handling for shape < 1

### BTPE (Binomial)

Efficient for large n (>= 30):
- Breakthrough, Transformed, Patchwork, Exact
- Industry standard (NumPy uses this)

---

## Integration with Polyarray

### Spec-Driven Architecture

Distributions are defined in YAML specs:

```yaml
distributions:
  normal:
    category: continuous
    parameters:
      - name: mean
        type: float
        default: 0.0
      - name: std
        type: float
        default: 1.0
        constraint: positive
    algorithm:
      primary: ziggurat
      fallback: marsaglia_polar
    backends:
      - cpu_pcg64
      - gpu_philox
```

### Derivation Registry

Distribution metadata flows through the derivation system:
- Parameter validation rules
- Backend availability
- Test fixture generation
- Algorithm selection

### Template Rendering

Language-specific bindings generated from specs:
- Python: Generator class with methods
- Rust: Generator struct with trait implementations
- Go: Generator type with methods
- Zig: Generator struct with comptime dispatch

---

## What NumPy Gets Wrong (And We Fix)

| NumPy Problem | Our Solution |
|---------------|--------------|
| Global state (`np.random.seed`) | No global state, explicit generators |
| Reproducibility fragility | Clear versioning policy |
| Parallel pitfalls | `spawn()` method with proper mixing |
| API confusion (RandomState vs Generator) | Single modern API |
| No GPU support | cuRAND/rocRAND integration |
| No cross-language | Same semantics in all targets |

---

## Implementation Roadmap

### Phase 1: CPU Foundation
- [ ] PCG64 implementation (scalar + SIMD)
- [ ] Essential distributions (uniform, normal, integers)
- [ ] Generator object with spawn()
- [ ] Cross-platform seeding

### Phase 2: GPU Support
- [ ] cuRAND integration (NVIDIA)
- [ ] rocRAND integration (AMD)
- [ ] Philox implementation for Metal/WebGPU

### Phase 3: Extended Distributions
- [ ] Gamma, Beta, Binomial, Poisson
- [ ] Multivariate normal, Dirichlet
- [ ] Statistical validation tests

### Phase 4: Cross-Language
- [ ] Rust bindings
- [ ] Go bindings
- [ ] Zig bindings
- [ ] Cross-language consistency tests

---

## References

### Research Reports

- `reports/random-numpy-complaints-report.md` - NumPy pain points analysis
- `reports/random-rng-backends-report.md` - Algorithm comparison
- `reports/random-other-libraries-report.md` - JAX/PyTorch/TF analysis
- `reports/random-parallelism-report.md` - Parallel reproducibility
- `reports/random-hardware-report.md` - GPU/SIMD considerations
- `reports/random-distributions-report.md` - Distribution algorithms
- `reports/random-api-design-report.md` - API patterns

### External References

- NumPy NEP 19: RNG Policy
- JAX JEP 263: PRNG Design
- PCG: https://www.pcg-random.org/
- Random123 (Philox/ThreeFry): https://www.deshawresearch.com/resources_random123.html
- TestU01: Statistical testing suite

---

## Version History

- **v0.1** (2026-01-04): Initial specification based on comprehensive research
