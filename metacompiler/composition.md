# Layer Composition Model

**Status:** Normative
**Version:** 0.9-candidate

This document defines how the **generated code layers** compose to form a complete array library.

**Naming note:** This document describes the runtime code structure (FFI → Wrapper → Array layers). For source organization (Modules and Providers), see `module-composition.md`.

---

## The Three Layers

Every generated array library has three layers:

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER CODE                                │
│                   arr.dot(other)                                 │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                      ARRAY LAYER                                 │
│            High-level API with method chaining                   │
│            Implements memory model (5-tuple)                     │
│            Checks preconditions, handles dtypes                  │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    WRAPPER LAYER                                 │
│     Ergonomic functions with simplified signatures               │
│     sdot(x, y) instead of cblas_sdot(n, x, 1, y, 1)             │
│     May include generic dispatchers                              │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                      FFI LAYER                                   │
│              Raw bindings to C ABI functions                     │
│              cblas_sdot, cblas_ddot, LAPACKE_dgesv               │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    BACKEND LIBRARY                               │
│              OpenBLAS, MKL, BLIS, Accelerate                     │
│                     (not generated)                              │
└─────────────────────────────────────────────────────────────────┘
```

---

## Layer Responsibilities

### FFI Layer

**Purpose:** Expose C ABI functions to the language.

**Generates:**
- Function declarations/imports matching exact C signatures
- Type definitions (enums, structs)
- Library loading (for dynamic linking)

**Knows about:**
- C types (`float*`, `int`, `CBLAS_ORDER`)
- Calling conventions
- Symbol names

**Does NOT know about:**
- Arrays as objects
- Memory safety
- Ergonomics

**Example (Python/ctypes):**

```python
_lib = ctypes.CDLL("libopenblas.so")

# Raw BLAS signature
_lib.cblas_sdot.argtypes = [
    ctypes.c_int,           # n
    ctypes.POINTER(c_float), # x
    ctypes.c_int,           # incx
    ctypes.POINTER(c_float), # y
    ctypes.c_int            # incy
]
_lib.cblas_sdot.restype = ctypes.c_float
```

**Example (Rust):**

```rust
extern "C" {
    fn cblas_sdot(n: i32, x: *const f32, incx: i32, y: *const f32, incy: i32) -> f32;
    fn cblas_ddot(n: i32, x: *const f64, incx: i32, y: *const f64, incy: i32) -> f64;
}
```

---

### Wrapper Layer

**Purpose:** Provide ergonomic, type-safe functions.

**Generates:**
- Simplified signatures (hide strides, leading dims)
- Dtype dispatch (call correct variant based on input types)
- Optional: generic dispatchers

**Knows about:**
- Which BLAS function to call for which dtype
- How to extract length, stride from slices
- Safe/unsafe boundaries

**Does NOT know about:**
- Array objects
- Preconditions
- Method semantics

**Example (Python/ctypes) - wrapped style:**

```python
def sdot(x: "ctypes pointer", y: "ctypes pointer", n: int) -> float:
    """Wrapper with simplified signature."""
    return _lib.cblas_sdot(n, x, 1, y, 1)

def ddot(x: "ctypes pointer", y: "ctypes pointer", n: int) -> float:
    return _lib.cblas_ddot(n, x, 1, y, 1)
```

**Example (Rust) - generic_dispatch style:**

```rust
pub fn dot<T: BlasFloat>(x: &[T], y: &[T]) -> T {
    assert_eq!(x.len(), y.len());
    unsafe {
        match T::DTYPE {
            Dtype::F32 => cblas_sdot(x.len() as i32, x.as_ptr() as *const f32, 1,
                                      y.as_ptr() as *const f32, 1) as T,
            Dtype::F64 => cblas_ddot(x.len() as i32, x.as_ptr() as *const f64, 1,
                                      y.as_ptr() as *const f64, 1) as T,
        }
    }
}
```

---

### Array Layer

**Purpose:** Provide the user-facing API.

**Generates:**
- Array struct/class implementing memory model
- Methods with semantic preconditions
- Method chaining
- View operations

**Knows about:**
- Memory model (pointer, offset, shape, strides, dtype)
- Preconditions (lengths_equal, is_matrix, etc.)
- Method semantics
- Facts

**Does NOT know about:**
- BLAS function names
- C types
- FFI details

**Example (Python):**

```python
class Array:
    def __init__(self, data, dtype=None):
        self._storage = Storage(data)
        self._offset = 0
        self._shape = (len(data),)
        self._strides = (dtype_size(dtype),)
        self._dtype = dtype or infer_dtype(data)

    def dot(self, other: "Array") -> float:
        """Compute dot product."""
        # Preconditions (from facts)
        if len(self) != len(other):
            raise ValueError("Array lengths must match")
        if self.dtype != other.dtype:
            raise ValueError("Array dtypes must match")

        # Dispatch to wrapper layer
        if self.dtype == 'float32':
            return sdot(self._data_ptr(), other._data_ptr(), len(self))
        else:
            return ddot(self._data_ptr(), other._data_ptr(), len(self))
```

**Example (Rust):**

```rust
impl<T: BlasFloat> Array<T> {
    pub fn dot(&self, other: &Array<T>) -> T {
        // Preconditions (from facts)
        assert_eq!(self.len(), other.len(), "Array lengths must match");
        // dtype equality enforced by type system

        // Dispatch to wrapper layer (generic_dispatch style)
        blas::dot(self.data(), other.data())
    }
}
```

---

## Composition Patterns

### Pattern 1: Direct (Java/Panama)

Array layer calls FFI layer directly with dtype switch.

```
Array.dot()
    → if float32: CBlas.sdot(...)
    → if float64: CBlas.ddot(...)
```

No wrapper layer. Full BLAS signatures exposed at Array level.

**Pros:** No intermediate layer, direct control
**Cons:** Array layer is complex, BLAS details leak up

---

### Pattern 2: Wrapped (Python/ctypes, Go/cgo)

Array layer calls wrapper functions with simplified signatures.

```
Array.dot()
    → if float32: sdot(x, y, n)
    → if float64: ddot(x, y, n)
```

Wrapper layer hides strides, leading dims. Array layer still does dtype dispatch.

**Pros:** Cleaner Array layer, wrappers are reusable
**Cons:** Two dispatch points (Array chooses dtype, wrapper fills in defaults)

---

### Pattern 3: Generic Dispatch (Rust, PyO3)

Array layer calls generic function. Dispatcher handles dtype internally.

```
Array.dot()
    → blas::dot(x, y)  // dispatcher handles dtype
```

**Pros:** Clean Array layer, single dispatch point, type safety
**Cons:** Requires generics or trait system

---

## Layer Independence

The key insight: **layers are independent artifacts.**

```
FFI Layer     = f(annotations, backend, binding.mechanism)
Wrapper Layer = f(annotations, binding.call_style)
Array Layer   = f(array_spec, facts, binding.call_style)
```

You can:
- Generate just FFI bindings (useful on its own)
- Generate FFI + Wrappers (library without Array class)
- Generate all three (full array library)

You can also:
- Use different bindings with same Array layer design
- Swap backends without touching Array layer
- Add new operations without touching FFI layer

---

## Binding Determines Composition

The `binding.call_style` determines how layers connect:

| call_style | FFI Layer | Wrapper Layer | Array Layer calls |
|------------|-----------|---------------|-------------------|
| `direct` | Raw decls | None | FFI directly |
| `wrapped` | Raw decls | Simplified fns | Wrappers |
| `generic_dispatch` | Raw decls | Generic dispatcher | Dispatcher |

---

## What Each Target Generates

### Python + ctypes

```
generated/python/
├── polyarray_blas.py       # FFI + Wrapper layers
└── polyarray_blas_array.py # Array layer
```

### Python + PyO3

```
generated/python-pyo3/
├── src/
│   ├── lib.rs              # FFI + Wrapper (Rust)
│   └── array.rs            # Array layer (Rust, exposed to Python)
└── polyarray/
    └── __init__.py         # Python re-exports
```

### Rust

```
generated/rust/
└── src/
    ├── ffi.rs              # FFI layer
    ├── blas.rs             # Wrapper layer (generic dispatcher)
    └── array.rs            # Array layer
```

### Go

```
generated/go/
├── blas.go                 # FFI + Wrapper layers (cgo)
└── array.go                # Array layer
```

---

## Layer Templates

Each layer has its own template(s):

| Layer | Template Pattern | Driven By |
|-------|------------------|-----------|
| FFI | `ffi.*.j2`, `blas.*.j2` (declarations) | annotations, backend |
| Wrapper | `blas.*.j2` (wrappers), `dispatcher.*.j2` | annotations, call_style |
| Array | `array.*.j2`, `render_facts.j2` | array_spec, facts |

Some templates combine layers (Python's `blas.py.j2` has both FFI and wrapper).

---

## Incremental Generation

Because layers are independent, you can generate incrementally:

```bash
# Just FFI bindings
make python-ffi

# FFI + Wrappers
make python-blas

# Full library with Array
make python
```

This supports use cases like:
- "I just want BLAS bindings, I'll write my own Array class"
- "I want the wrappers but different memory management"

### CLI Interface

The generator CLI supports layer-specific generation via the `--layers` flag:

```bash
# Generate only FFI layer
polyarray generate rust --backend openblas --layers ffi

# Generate FFI + Wrapper layers
polyarray generate rust --backend openblas --layers ffi,wrapper

# Generate all layers (default)
polyarray generate rust --backend openblas --layers ffi,wrapper,array
polyarray generate rust --backend openblas  # equivalent
```

**Layer dependencies:** The Array layer depends on Wrapper, which depends on FFI. Requesting `--layers array` implicitly includes `ffi,wrapper`. The `--layers` flag specifies the *maximum* layer, not an exclusive selection.

| Flag | Generates |
|------|-----------|
| `--layers ffi` | FFI only |
| `--layers wrapper` | FFI + Wrapper |
| `--layers array` | FFI + Wrapper + Array |

**Stateless generation:** The generator does not track what has been previously generated. Each invocation generates the requested layers from scratch. Build systems (Make, Cargo, etc.) handle incremental builds via file timestamps.

---

## Package Architecture: Separate vs Monolithic

### Normative Status

The packaging strategies described in this section are **RECOMMENDED guidance**, not normative requirements. Implementations:

- MAY use alternative package structures that fit their ecosystem better
- MAY combine or split packages differently than shown
- MUST document their packaging strategy if it differs from these recommendations

The layer boundaries (FFI / Wrapper / Array) and their responsibilities are normative. The specific package names and distribution strategy are not.

### The Question

Should FFI/Wrapper layers be separate packages from the Array layer?

### Current State

All three layers generate as one package per language target.

### Future State: Multiple Backend Libraries

The Array layer will eventually compose multiple backend libraries:

```
┌─────────────────────────────────────────────────────────────────┐
│                        ARRAY LAYER                               │
│         arr.dot()   arr.sin()   arr.fft()   arr.solve()         │
├───────────────┬───────────────┬───────────────┬─────────────────┤
│  blas-core    │  sleef-core   │  fftw-core    │  flame-core     │
│  (BLAS/LAPACK)│  (vectorized  │  (FFT)        │  (advanced LA)  │
│               │   math fns)   │               │                 │
└───────────────┴───────────────┴───────────────┴─────────────────┘
```

**Backend libraries planned:**
- **BLAS/LAPACK** - Linear algebra primitives (current)
- **SLEEF** - SIMD vectorized transcendentals (sin, cos, exp, log, erf, ...)
- **FLAME** - Formal Linear Algebra Methods (Cholesky, QR, eigensolvers)
- **FFTW/pocketfft** - Fast Fourier transforms

### Why Separation Matters

If Array depends directly on all backends:
- Users who want `arr.dot()` pull in SLEEF, FFTW, etc.
- Combinatorial explosion of optional dependencies
- Can't use BLAS bindings without Array overhead

If backends are separate packages:
- `blas-core` - Standalone, stable, usable by other libraries
- `sleef-core` - Standalone, stable
- `polyarray` - Depends on enabled backends via features/extras
- Other projects can build on `blas-core` without polyarray

### Recommended Architecture

The following per-language packaging strategies are RECOMMENDED conventions:

| Language | FFI/Wrapper | Array | Reason |
|----------|-------------|-------|--------|
| Rust | `blas-sys` + `blas` crates | `polyarray` crate | Ecosystem norm |
| Python | `polyarray-blas` package | `polyarray` package | Optional deps via extras |
| Go | `blas/` subpackage | `array/` subpackage | Single module, internal packages |
| TypeScript | `@polyarray/blas` | `@polyarray/array` | npm scoped packages |
| C | `libblas_poly.h` | `libpolyarray.h` | Separate headers/libs |

**Example configuration in language config (illustrative, not required):**

```yaml
# languages/rust/config.yml
packaging:
  strategy: separate_crates
  ffi_package: polyarray-blas-sys
  wrapper_package: polyarray-blas
  array_package: polyarray

# languages/python/config.yml
packaging:
  strategy: extras
  base_package: polyarray
  extras:
    blas: [polyarray-blas]
    sleef: [polyarray-sleef]
    full: [polyarray-blas, polyarray-sleef, polyarray-fftw]
```

### Versioning Implications

| Layer | Change Frequency | Breaking Changes |
|-------|------------------|------------------|
| FFI | Almost never (ABI stable) | Rare |
| Wrapper | Rarely | Occasional |
| Array | Frequently | Common during development |

Separating packages allows Array to evolve rapidly while FFI/Wrapper remain stable anchors.

---

## Fallback Chains and Strict Mode

### The Fallback Problem

When composing multiple backend libraries, fallback chains determine what happens when a primary provider is unavailable:

```yaml
# In backend config
providers:
  sin:
    - sleef      # Primary: SIMD-optimized
    - libc       # Fallback: standard library
    - builtin    # Last resort: generated scalar loop
```

**The trap:** `sin(x)` in SLEEF is **not bit-identical** to `sin(x)` in libc. If polyarray runs on a machine without SLEEF and falls back to libc, the same code produces different numerical results.

For scientific computing, this is often a critical bug. Reproducibility requires identical numerical behavior across runs.

### Strict Mode

Add `strict_fallbacks` to the GenerationTarget:

```yaml
# In generation target
fallbacks:
  mode: strict          # or: permissive (default)
  log_fallback: true    # Emit warning when fallback used
```

| Mode | Behavior on Missing Primary |
|------|----------------------------|
| `permissive` | Silently use fallback |
| `strict` | Compilation/generation error |
| `warn` | Use fallback but emit runtime warning |
| `log` | Use fallback, log to file/telemetry |

**Strict mode guarantees:** If code compiles, it uses the primary provider. No silent numerical differences.

```python
# Generated availability check (strict mode)
def _check_providers():
    if not _has_sleef():
        raise ProviderUnavailableError(
            "SLEEF required for strict mode but not found. "
            "Install SLEEF or set fallbacks.mode=permissive"
        )
```

### Numerical Reproducibility Flag

For users who need reproducibility but accept some fallbacks:

```yaml
fallbacks:
  mode: permissive
  require_determinism: true  # Lock to single provider per function
```

With `require_determinism`, once a provider is selected (at startup or first use), it's locked for the process lifetime. No mid-session provider switching.

### Telemetry/Logging Mode

The `log` mode helps debug "why are my numbers different on the server?" scenarios:

```python
# Generated logging (log mode)
import logging
_fallback_log = logging.getLogger("polyarray.fallbacks")

def _select_sin_provider():
    if _has_sleef():
        return _sleef_sin
    else:
        _fallback_log.info(
            "sin: using libc fallback (SLEEF unavailable). "
            "Numerical results may differ from SLEEF builds."
        )
        return _libc_sin
```

Configure via environment or startup:

```python
# Enable fallback logging
import logging
logging.getLogger("polyarray.fallbacks").setLevel(logging.INFO)

# Or via environment
# POLYARRAY_LOG_FALLBACKS=1
```

This is less intrusive than `warn` (no stderr spam in production) but still provides visibility into provider selection.

---

## Cross-References

- **Entity model:** See `entities.md` for Method entity and reference vs containment
- **Fact types:** See `facts.md` for precondition types, result kinds, and rendering patterns
- **Derivation registry:** See `derivation-registry.md` for METHOD-scope derivations
- **Generation pipeline:** See `pipeline.md` for METHOD enrichment and reference resolution
- **Memory model:** See `reports/memory-model-spec.md`
