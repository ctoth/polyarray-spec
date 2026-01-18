# Element-wise Operations Specification

**Status:** Normative
**Version:** 0.1
**Date:** 2026-01-04

---

## Overview

Element-wise operations transform array elements independently, applying a scalar function to each element without changing the array's shape. This specification defines how the Polyarray metacompiler generates bindings for element-wise operations, with primary focus on SLEEF (SIMD Library for Evaluating Elementary Functions) as the backend for high-performance transcendental math functions.

### Key Characteristics

- **Shape-preserving:** Output shape equals input shape (or broadcast shape for binary ops)
- **Element-independent:** Operation on element `i` doesn't depend on element `j`
- **Vectorizable:** Can exploit SIMD parallelism for contiguous arrays
- **Broadcastable:** Binary operations support NumPy-style broadcasting

### Distinction from Other Operation Types

| Aspect | Element-wise | Reduction | BLAS Level 1 |
|--------|--------------|-----------|--------------|
| **Output shape** | Same as input | Lower-rank | Same as input |
| **Dependencies** | None between elements | Aggregates across elements | May have dependencies |
| **Axis parameter** | No | Yes | No |
| **Broadcasting** | Yes (binary ops) | No | No |
| **Backend** | SLEEF, loop | BLAS, loop | BLAS |
| **Example** | `arr.exp()` | `arr.sum()` | `arr.scale(2.0)` |

**Example:**
```python
arr = Array([[1, 2], [3, 4]])  # Shape: (2, 2)

# Element-wise: preserves shape
arr.exp()  # → [[e^1, e^2], [e^3, e^4]]  # Shape: (2, 2)

# Reduction: aggregates to lower rank
arr.sum()  # → 10  # Shape: ()

# BLAS Level 1: transforms in-place
arr.scale(2.0)  # → [[2, 4], [6, 8]]  # Shape: (2, 2)
```

---

## Operation Types

### Unary Element-wise

Apply scalar function to each element independently.

**Pattern:** `elementwise_unary`

**Signature:** `(Array) -> Array`

**Semantics:**
```python
def elementwise_unary(arr, func):
    result = Array.empty(arr.shape, arr.dtype)
    for idx in np.ndindex(arr.shape):
        result[idx] = func(arr[idx])
    return result
```

**Examples:**
- `exp(x)` - Exponential
- `tanh(x)` - Hyperbolic tangent
- `sqrt(x)` - Square root
- `log(x)` - Natural logarithm

### Binary Element-wise

Apply scalar function to corresponding elements from two arrays.

**Pattern:** `elementwise_binary`

**Signature:** `(Array, Array) -> Array`

**Broadcasting:** Inputs broadcast to common shape (see [broadcasting.md](broadcasting.md))

**Semantics:**
```python
def elementwise_binary(a, b, func):
    # Broadcast to common shape
    result_shape = broadcast_shapes(a.shape, b.shape)
    result = Array.empty(result_shape, a.dtype)

    # Iterate over broadcast result
    for idx in np.ndindex(result_shape):
        a_idx = broadcast_index(idx, a.shape)
        b_idx = broadcast_index(idx, b.shape)
        result[idx] = func(a[a_idx], b[b_idx])
    return result
```

**Examples:**
- `maximum(a, b)` - Element-wise max (ReLU: `maximum(x, 0)`)
- `minimum(a, b)` - Element-wise min
- `pow(a, b)` - Element-wise power
- `atan2(y, x)` - Two-argument arctangent

---

## SLEEF Backend

### What is SLEEF?

SLEEF (SIMD Library for Evaluating Elementary Functions) provides manually-vectorized implementations of C99 math functions. It offers significant performance advantages over standard libm implementations by exploiting SIMD instructions (SSE2, AVX2, AVX512, ARM NEON, etc.).

**Key features:**
- Multiple accuracy levels per function (ULP - Units in Last Place)
- Runtime CPU detection and optimal SIMD dispatch
- Thread-safe, portable across architectures
- f32/f64 support only (no complex numbers)
- Boost Software License (permissive, compatible with Polyarray)

### Accuracy Variants

SLEEF provides multiple implementations per function with different accuracy-performance tradeoffs:

| Accuracy | ULP | Description | Use Case |
|----------|-----|-------------|----------|
| `u05` | 0.5 | High precision | Critical calculations (sqrt, hypot) |
| `u10` | 1.0 | Standard (default) | General-purpose, balanced |
| `u35` | 3.5 | Fast | Neural networks, activation functions |

**ULP (Units in Last Place):** Maximum error in the last bit of the floating-point result.

**Selection strategy:**
- Default to `u10` for correctness and predictability
- Use `u35` for activation functions (exp, tanh) in neural networks
- Use `u05` for operations requiring high precision (sqrt, hypot)

**Accuracy is compile-time configured** in Phase 1. Each variant (e.g., `exp_f32_u10`, `exp_f32_u35`) is a separate C symbol. Runtime accuracy selection deferred to Phase 2.

### Supported Functions

#### Priority 1 (Neural Networks)
Implemented in Phase 1:

| Function | Variants | Purpose |
|----------|----------|---------|
| `exp` | u10, u35 | Softmax activation |
| `tanh` | u10, u35 | Tanh activation |
| `sqrt` | u05, u35 | Layer normalization |
| `log` | u10, u35 | Log-softmax |
| `maximum` | (exact) | ReLU via `maximum(x, 0)` |
| `minimum` | (exact) | Clipping |

#### Priority 2 (General Math)
Future expansion:

- **Trigonometric:** sin, cos, tan, asin, acos, atan, atan2
- **Exponential:** exp2, exp10, expm1, log2, log10, log1p
- **Power:** pow, cbrt, hypot
- **Hyperbolic:** sinh, cosh, asinh, acosh, atanh
- **Special:** erf, erfc, tgamma, lgamma

---

## DType Constraints

### Supported Dtypes

SLEEF **only supports real floating-point types:**
- `f32` (float)
- `f64` (double)

### Unsupported Dtypes

The following dtypes are **not available** for SLEEF elementwise operations:
- Complex: `c64`, `c128` (SLEEF doesn't provide complex transcendentals)
- Integer: `i8`, `i16`, `i32`, `i64`, `u8`, `u16`, `u32`, `u64`
- Boolean: `bool`

**Error handling:**
- Methods check dtype at runtime
- Raise `TypeError` for unsupported dtypes
- Error message: `"Operation 'exp' requires dtype f32 or f64, got c64"`

**Future work:**
- Complex transcendentals via libm fallback (Phase 2)
- Integer element-wise via loop-based codegen (separate spec)

---

## Broadcasting Integration

Binary element-wise operations (`maximum`, `minimum`) use the **existing broadcasting infrastructure** from [broadcasting.md](broadcasting.md).

### Broadcasting Semantics

NumPy-style broadcasting rules:
1. Align shapes from the right
2. Dimensions are compatible if they are equal or one is 1
3. Result shape is the maximum along each dimension

**Examples:**
```python
# Scalar broadcasting
arr = Array([[1, 2], [3, 4]])  # Shape: (2, 2)
arr.maximum(0)  # Broadcasts 0 to (2, 2) → [[1, 2], [3, 4]]

# Vector broadcasting
a = Array([[1, 2, 3]])  # Shape: (1, 3)
b = Array([[10], [20]])  # Shape: (2, 1)
a.maximum(b)  # Broadcasts to (2, 3) → [[10, 10, 10], [20, 20, 20]]
```

### Derived Fields

The following derived fields are computed by the broadcasting subsystem:

- `broadcast_pattern` → `"binary"` (two inputs)
- `iteration_strategy` → `"broadcast_binary"` (use NumPy-style broadcasting)
- `result_shape_facts` → computed from broadcast rules

**No new derivations needed.** Element-wise operations reuse existing broadcasting infrastructure.

---

## Implementation Strategies

### Backend Implementation (SLEEF)

When SLEEF backend is available and dtype is f32/f64:

**Method derivation:**
```python
@registry.register("elementwise_impl", Scope.METHOD,
    inputs={"operation": "operation", "pattern": "array_method_pattern"})
def derive_elementwise_impl(operation, pattern):
    if pattern != "elementwise":
        return None
    if operation and operation.startswith("elementwise."):
        return "backend"  # SLEEF provides implementation
    return None
```

**Wrapper strategy:**
1. Check array is f32 or f64 → error otherwise
2. Allocate result array with same shape and dtype
3. If contiguous → use vectorized dispatcher (fast path)
4. Otherwise → use strided iteration (slow path)
5. Return result array

**Generated Python wrapper (conceptual):**
```python
def exp(self):
    """Element-wise exponential: exp(x)"""
    if self.dtype not in (np.float32, np.float64):
        raise TypeError(f"exp() not supported for dtype {self.dtype}")

    result = Array.empty(self.shape, self.dtype)

    if self.is_contiguous():
        # Fast path: vectorized SLEEF dispatcher
        if self.dtype == np.float32:
            _sleef_expf_u10_vec(self.data, result.data, self.size)
        else:
            _sleef_exp_u10_vec(self.data, result.data, self.size)
    else:
        # Slow path: scalar iteration with strides
        _elementwise_unary_strided(
            _sleef_exp_u10,  # scalar function pointer
            self.data, self.strides, result.data, result.strides, self.shape
        )

    return result
```

### Loop-based Fallback

When SLEEF backend is NOT available (future enhancement):

**Method derivation:**
```python
def derive_elementwise_impl(operation, pattern):
    if pattern != "elementwise":
        return None
    if operation:
        return "backend"  # Backend provides it
    return "loop"  # Generate loop-based implementation
```

**Generated loop (future work):**
```python
def add(self, other):
    """Element-wise addition (loop-based)"""
    result_shape = broadcast_shapes(self.shape, other.shape)
    result = Array.empty(result_shape, self.dtype)

    for idx in np.ndindex(result_shape):
        self_idx = broadcast_index(idx, self.shape)
        other_idx = broadcast_index(idx, other.shape)
        result[idx] = self[self_idx] + other[other_idx]

    return result
```

**Deferred to Phase 2.** Focus on SLEEF backend for Phase 1.

---

## Derivations

### Operation-level Derivations

**Tier classification:**
```python
@registry.register("tier", Scope.OPERATION,
    inputs={"level": "level", "module": "module"})
def derive_tier(level, module):
    if level is None:
        if module == "elementwise":
            return "elementwise"
        elif module == "fft":
            return "fft"
        return "lapack"
    # ... existing BLAS logic
```

**Benchmark configuration:**
Pattern metadata provides:
- `bench_complexity` → "linear"
- `bench_dimensions` → ["n"]
- `bench_size_progression` → [64, 256, 1024, ...]
- `bench_flops_formula` → "n"

No operation-specific derivations needed. Pattern carries all metadata.

### Variant-level Derivations

**Vectorization support:**
```python
@registry.register("needs_vectorization", Scope.VARIANT,
    inputs={"pattern": "@parent.pattern"})
def derive_needs_vectorization(pattern):
    """Whether variant benefits from vectorized code path."""
    return pattern in ("elementwise_unary", "elementwise_binary")
```

**Template dispatch:**
```jinja2
{% if variant.needs_vectorization %}
  // Fast path: SLEEF dispatcher for contiguous arrays
  {{ render_vectorized_loop(variant) }}
{% else %}
  // Standard iteration
  {{ render_generic_loop(variant) }}
{% endif %}
```

### Method-level Derivations

**Implementation strategy:**
```python
@registry.register("elementwise_impl", Scope.METHOD,
    inputs={"operation": "operation", "pattern": "array_method_pattern"})
def derive_elementwise_impl(operation, pattern):
    if pattern != "elementwise":
        return None
    if operation:
        return "backend"  # SLEEF backend
    return None
```

**Broadcasting derivations (reused):**
- `broadcast_pattern` (already exists)
- `iteration_strategy` (already exists)
- `result_shape_facts` (already exists)

---

## Template Requirements

### Unary Element-wise Template

Templates must generate code for:

1. **Dtype check:** Verify dtype is f32 or f64
2. **Result allocation:** Create output array with same shape/dtype
3. **Contiguity check:** Dispatch to fast or slow path
4. **Fast path (contiguous):** Call vectorized SLEEF dispatcher
5. **Slow path (strided):** Iterate with strides, call scalar SLEEF function
6. **Return:** Return result array

**Template structure (Python ctypes example):**
```jinja2
def {{ method.name }}(self):
    """{{ method.description }}"""
    # 1. Dtype check
    if self.dtype not in (np.float32, np.float64):
        raise TypeError(f"{{ method.name }}() requires f32 or f64, got {self.dtype}")

    # 2. Allocate result
    result = Array.empty(self.shape, self.dtype)

    # 3. Dispatch based on contiguity
    {% if variant.needs_vectorization %}
    if self.is_contiguous():
        # 4. Fast path: vectorized
        if self.dtype == np.float32:
            {{ ffi_call(variant.f32_vec_symbol) }}(self.data, result.data, self.size)
        else:
            {{ ffi_call(variant.f64_vec_symbol) }}(self.data, result.data, self.size)
    else:
    {% endif %}
        # 5. Slow path: strided iteration
        {{ render_strided_loop(variant) }}

    # 6. Return
    return result
```

### Binary Element-wise Template

Additional requirements for broadcasting:

1. **Scalar promotion:** Handle `array_or_scalar` parameter
2. **Dtype compatibility:** Check dtypes match
3. **Broadcasting:** Compute result shape from broadcast rules
4. **Broadcast iteration:** Use broadcast indexing for each input

**Template structure:**
```jinja2
def {{ method.name }}(self, other):
    """{{ method.description }}"""
    # 1. Scalar promotion
    if isinstance(other, (int, float)):
        other = Array.full(self.shape, other, self.dtype)

    # 2. Dtype check
    if self.dtype != other.dtype:
        raise TypeError(f"dtype mismatch: {self.dtype} vs {other.dtype}")

    # 3. Broadcast shape
    result_shape = broadcast_shapes(self.shape, other.shape)
    result = Array.empty(result_shape, self.dtype)

    # 4. Broadcast iteration
    {{ render_broadcast_binary_loop(variant) }}

    return result
```

---

## Availability Computation

### Stage 3: Availability

Element-wise operations are available when:

1. **Backend provides elementwise module:**
   ```yaml
   backend:
     provides: [elementwise]
   ```

2. **Dtype is supported:**
   ```python
   if operation.module == "elementwise":
       if variant.dtype not in backend.types.supported_dtypes:
           return {"status": "unavailable", "reason": "dtype_unsupported"}
   ```

3. **Operation is available for dtype:**
   ```yaml
   libraries:
     elementwise:
       operations:
         exp: {f32: true, f64: true}
   ```

### Error Messages

When unavailable:

**Backend missing:**
```
Operation 'exp' requires 'elementwise' module but backend 'openblas' does not provide it.
Available backends for 'elementwise': sleef
```

**Dtype unsupported:**
```
Operation 'exp' does not support dtype 'c64'.
Supported dtypes: f32, f64
```

---

## Examples

### Neural Network Activation Functions

**Softmax (uses exp):**
```python
def softmax(arr):
    # Compute exp(x - max(x)) for numerical stability
    x_max = arr.max()
    exp_x = (arr - x_max).exp()  # Element-wise exp
    return exp_x / exp_x.sum()
```

**Tanh activation:**
```python
arr = Array([[-1.0, 0.0, 1.0], [2.0, -2.0, 0.5]])
activated = arr.tanh()  # Element-wise tanh
# Result: [[-0.76, 0.0, 0.76], [0.96, -0.96, 0.46]]
```

**ReLU (uses maximum):**
```python
arr = Array([[-1.0, 2.0], [3.0, -4.0]])
relu = arr.maximum(0)  # Element-wise max with scalar 0
# Result: [[0.0, 2.0], [3.0, 0.0]]
```

### Broadcasting

**Clipping to range:**
```python
arr = Array([[1, 5, 10], [15, 20, 25]])
clipped = arr.maximum(5).minimum(20)  # Clip to [5, 20]
# Result: [[5, 5, 10], [15, 20, 20]]
```

**Combining arrays:**
```python
a = Array([[1, 2, 3]])  # Shape: (1, 3)
b = Array([[10], [20], [30]])  # Shape: (3, 1)
result = a.maximum(b)  # Broadcasts to (3, 3)
# Result: [[10, 10, 10], [20, 20, 20], [30, 30, 30]]
```

---

## Performance Considerations

### Vectorization

**Contiguous arrays:** SLEEF's vectorized dispatcher can process 4-16 elements per instruction (depending on SIMD width).

**Strided arrays:** Fall back to scalar iteration. Performance degrades to ~1 element per instruction.

**Recommendation:** Ensure arrays are contiguous (C or Fortran order) for best performance.

### Accuracy vs Performance

| Accuracy | Relative Speed | Use Case |
|----------|----------------|----------|
| u05 | 1.0x (slowest) | Critical calculations |
| u10 | ~1.5x | General-purpose (default) |
| u35 | ~2.0x | Neural networks |

**Neural network recommendation:** Use u35 for activation functions (exp, tanh) where slight precision loss is acceptable for 2x speedup.

### Memory Layout

**Best case:** Contiguous C-order arrays
```python
arr = Array.from_numpy(np.arange(1000000))  # Contiguous
arr.exp()  # Fast vectorized path
```

**Worst case:** Strided or transposed arrays
```python
arr = Array.from_numpy(np.arange(1000000).reshape(1000, 1000).T)  # Transposed
arr.exp()  # Slow scalar path
```

**Mitigation:** Templates can generate copy-to-contiguous logic when performance is critical.

---

## Open Questions (Future Work)

### 1. Runtime Accuracy Selection

**Question:** Should users select accuracy at runtime?

**Current (Phase 1):** Compile-time selection via variant choice
```yaml
exp:
  accuracy: u10  # Fixed at generation time
```

**Future (Phase 2):** Runtime parameter
```python
arr.exp(accuracy='u35')  # Select at call time
```

**Tradeoff:** Compile-time is simpler, runtime is more flexible but adds dispatch overhead.

### 2. Complex Number Support

**Question:** How to handle complex transcendentals?

**Current:** Reject with error (`TypeError`)

**Options:**
1. Fallback to libm (cexpf, cexp)
2. Explicit unavailability (recommended for Phase 1)
3. Pure-Python implementation (too slow)

**Recommendation:** Explicit unavailability for Phase 1. Libm fallback in Phase 2.

### 3. Integer Element-wise

**Question:** What about integer operations like `arr.abs()` for i32?

**Current:** Out of scope (SLEEF is float-only)

**Future:** Separate spec for integer element-wise with loop-based codegen.

### 4. Fallback Strategy

**Question:** What happens when SLEEF is not available?

**Current:** Fail-fast with clear error message

**Future enhancement:** Fallback to libm (standard C math library)

**Tradeoff:** Libm is slower and non-vectorized, but universally available.

---

## References

### Internal Specs
- [pipeline.md](pipeline.md) - 5-stage pipeline
- [annotation-fields.md](annotation-fields.md) - Field catalog
- [derivation-registry.md](derivation-registry.md) - Derivation mechanism
- [reductions.md](reductions.md) - Reduction operations (similar pattern)
- [broadcasting.md](broadcasting.md) - Broadcasting infrastructure
- [module-composition.md](module-composition.md) - Multi-provider backends
- [type-system.md](type-system.md) - Type system and enums

### External Documentation
- [SLEEF Homepage](https://sleef.org/) - Official documentation
- [SLEEF Pure C Functions](https://sleef.org/purec.xhtml) - Function reference
- [SLEEF GitHub](https://github.com/shibatch/sleef) - Source repository

### Implementation Files
- `schema/types.yml` - OperationPattern enum with elementwise patterns
- `backends/sleef.yml` - SLEEF backend configuration
- `annotations/sleef_elementwise.yml` - Operation annotations
- `spec/array.yml` - Array method definitions
- `polyarray/derivations/operation.py` - Tier derivation
- `polyarray/derivations/variant.py` - Vectorization derivation
- `polyarray/derivations/method.py` - Implementation strategy derivation

---

**Version History:**
- v0.1 (2026-01-04): Initial specification for Phase 1 implementation
