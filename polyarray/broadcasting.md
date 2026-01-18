# Broadcasting Specification

**Version:** 0.5
**Status:** Proposed
**Depends on:** memory-model-core.md, array.yml, type-promotion.md

---

## Overview

Broadcasting enables element-wise operations between arrays of different but compatible shapes, matching NumPy semantics. This provides familiar behavior for users coming from NumPy regardless of target language.

Broadcasting is **not** a library—it's a combination of:
1. Shape compatibility rules (pure logic, language-agnostic)
2. View creation via stride manipulation (already in memory model)
3. Element-wise iteration (substrate-specific)

---

## Shape Compatibility Rules

Two shapes are **broadcast-compatible** if, aligning from the right:
- Dimensions are equal, OR
- One dimension is 1 (stretched to match), OR
- One shape has fewer dimensions (implicitly prepended with 1s)

### Algorithm

```
broadcast_shapes(*shapes) -> result_shape:
    max_rank = max(len(s) for s in shapes)
    result = []

    for axis in range(max_rank):
        dims = []
        for shape in shapes:
            # Right-align: axis 0 is rightmost
            idx = len(shape) - max_rank + axis
            dims.append(shape[idx] if idx >= 0 else 1)

        non_one = [d for d in dims if d != 1]
        if len(set(non_one)) > 1:
            raise ValueError(f"cannot broadcast shapes {shapes}")

        result.append(max(dims))

    return tuple(result)
```

### Examples

| Shape A | Shape B | Result | Notes |
|---------|---------|--------|-------|
| `(3,)` | `(3,)` | `(3,)` | Same shape |
| `(3,)` | `(1,)` | `(3,)` | Scalar-like broadcast |
| `(3, 4)` | `(4,)` | `(3, 4)` | Row broadcast |
| `(3, 1)` | `(1, 4)` | `(3, 4)` | Cross broadcast |
| `(2, 3, 4)` | `(3, 4)` | `(2, 3, 4)` | Rank extension |
| `(3,)` | `(4,)` | ERROR | Incompatible |
| `(2, 3)` | `(3, 2)` | ERROR | Incompatible |

### Edge Cases

**Empty dimensions (0):** Treated as concrete size, not broadcastable.

```python
broadcast_shapes((0,), (3,))     # ERROR: 0 != 3, neither is 1
broadcast_shapes((0, 3), (1, 3)) # → (0, 3): 1 broadcasts to 0
broadcast_shapes((0,), (0,))     # → (0,): same size, OK
```

**No shapes:** `broadcast_shapes()` returns `()` (scalar shape).

**Single shape:** `broadcast_shapes((3, 4))` returns `(3, 4)` unchanged.

**Rationale:** 0 means "no elements along this axis," not "broadcast me." This matches NumPy.

---

## Memory Model Mapping

Broadcasting uses the stride mechanism defined in [memory-model-core.md](../memory-model/memory-model-core.md):

- **Stride semantics:** See [Zero Stride Semantics](../memory-model/memory-model-core.md#zero-stride-semantics) (line 290)
- **Write prohibition:** Broadcast views are read-only per [Broadcast Semantics](../memory-model/memory-model-core.md#broadcast-semantics) (line 349)

```
stride[k] = 0  →  dimension k is broadcast (read-only)
```

### Broadcast View Creation

Given array `A` with shape `src_shape`, broadcast to `target_shape`:

```
broadcast_view(A, target_shape) -> View:
    precondition: shapes are broadcast-compatible
    precondition: len(target_shape) >= len(src_shape)

    rank_diff = len(target_shape) - len(src_shape)
    new_strides = [0] * len(target_shape)

    for i in range(len(target_shape)):
        src_idx = i - rank_diff
        if src_idx < 0:
            # Prepended dimension: stride = 0
            new_strides[i] = 0
        elif src_shape[src_idx] == target_shape[i]:
            # Same size: preserve stride
            new_strides[i] = A.strides[src_idx]
        elif src_shape[src_idx] == 1:
            # Broadcast dimension: stride = 0
            new_strides[i] = 0
        else:
            raise ValueError("incompatible shapes for broadcast")

    return View(
        storage=A.storage,
        offset=A.offset,
        shape=target_shape,
        strides=new_strides,
        writeable=False  # Broadcast views are read-only
    )
```

---

## Element-wise Operations

Broadcasting enables binary (and n-ary) element-wise operations.

### Operation Categories

| Category | Examples | Broadcasting |
|----------|----------|--------------|
| Arithmetic | `+`, `-`, `*`, `/` | Yes |
| Comparison | `==`, `<`, `>`, `<=`, `>=`, `!=` | Yes |
| Logical | `&`, `|`, `^`, `~` | Yes |
| Math functions | `maximum`, `minimum` | Yes |
| Unary | `abs`, `neg`, `sqrt` | N/A (single input) |

### Binary Operation Pattern

All broadcasting binary operations follow this pattern:

```
binary_op(A, B, op) -> C:
    # Validate dtype match (arrays require exact match per type-promotion.md)
    if A.dtype != B.dtype:
        raise TypeError(f"dtype mismatch: {A.dtype} vs {B.dtype}")

    result_shape = broadcast_shapes(A.shape, B.shape)
    A_view = broadcast_view(A, result_shape)
    B_view = broadcast_view(B, result_shape)
    C = allocate(result_shape, A.dtype)  # Result has same dtype as inputs

    for idx in ndindex(result_shape):
        C[idx] = op(A_view[idx], B_view[idx])

    return C
```

**Note:** There is no `result_dtype()` computation function. Arrays require exact dtype match; the result inherits the common dtype. For scalar operands, see [type-promotion.md](type-promotion.md) §Scalar-to-Array Promotion.

**Exception for comparisons:** Comparison operations (`==`, `<`, etc.) always return dtype `bool`, not the input dtype. This is specified via `dtype_override: 'bool'` (a DType enum value, not the Python type) in the method's result. See type-promotion.md §Comparison Operations and annotation-fields.md §dtype_override.

---

## Integration with Array Spec

### New Fields in `spec/array.yml`

```yaml
# Method-level field
broadcast: bool  # default: false
  # When true, this operation broadcasts inputs to common shape

# Example method
add:
  description: "Element-wise addition with broadcasting"
  category: elementwise
  signature: "(self, other) -> Array"
  broadcast: true
  params:
    - name: other
      kind: array
      dtype_constraint: same
  result:
    kind: new_array
    dtype_from: self
```

### New Category

```yaml
# In array.yml, methods can have category: elementwise
# These are NOT BLAS/LAPACK operations - they're generated loops
```

**See also:** [array.yml](../../spec/array.yml) for the full method definitions.

---

## Derivations

### Required Derivations

| Field | Scope | Inputs | Output |
|-------|-------|--------|--------|
| `is_broadcast_op` | METHOD | `broadcast` | `bool` |
| `broadcast_pattern` | METHOD | `params`, `broadcast` | enum: `binary`, `nary`, `none` |
| `iteration_strategy` | METHOD | `broadcast_pattern`, target | enum: see below |

### Derivation Rules

**is_broadcast_op:**
```
is_broadcast_op = broadcast == true
```

**broadcast_pattern:**
```
if not broadcast:
    return "none"

array_params = [p for p in params if p.kind in ("array", "array_or_scalar")]
count = len(array_params)

if count == 0:
    return "none"
elif count == 1:
    return "none"      # unary ops don't broadcast
elif count == 2:
    return "binary"
else:
    return "nary"
```

**iteration_strategy:**
```
if broadcast_pattern == "none":
    if all params are scalars:
        return "scalar"
    else:
        return "same_shape"
elif broadcast_pattern == "binary":
    return "broadcast_binary"
else:  # nary
    return "broadcast_nary"
```

### Iteration Strategies

Templates select iteration strategy based on:

| Strategy | When | Generated Code |
|----------|------|----------------|
| `scalar` | No arrays involved | Direct operation |
| `same_shape` | All inputs same shape, no broadcast | Single flat loop |
| `broadcast_binary` | Two inputs, broadcast needed | Nested loops with stride calc |
| `broadcast_nary` | N inputs, broadcast needed | General iterator |

---

## Template Requirements

### Shared Logic (Language-Agnostic)

Templates MAY use shared macros for:
- Shape compatibility check
- Broadcast shape computation
- Stride computation for broadcast views

### Substrate-Specific

Templates MUST generate per-language:
- Memory allocation
- Loop iteration
- Element access with stride calculation
- Type dispatch

### Example Template Structure

```jinja2
{# macros/broadcast.j2 - shared #}
{% macro broadcast_shape_check(a, b) %}
{# Language-agnostic validation logic #}
{% endmacro %}

{# python/elementwise.j2 - substrate-specific #}
{% macro generate_binary_broadcast(method) %}
def {{ method.name }}(self, other):
    result_shape = _broadcast_shapes(self.shape, other.shape)
    a_view = self._broadcast_to(result_shape)
    b_view = other._broadcast_to(result_shape)
    result = Array.empty(result_shape, self.dtype)

    {{ generate_iteration_loop(method, 'result_shape') }}

    return result
{% endmacro %}
```

---

## Performance Considerations

### Fast Paths

Templates SHOULD generate fast paths for common cases:

1. **Same shape, contiguous**: Single `memcpy`-style loop
2. **Scalar broadcast**: `a + scalar` avoids view creation
3. **Row/column broadcast**: Optimized 2D patterns
4. **Contiguous output**: Write sequentially regardless of input layout

### BLAS Delegation

Some broadcast operations can delegate to BLAS:

| Operation | BLAS Equivalent | Condition |
|-----------|-----------------|-----------|
| `a + alpha * b` | `axpy` | Same shape |
| `a * scalar` | `scal` | Any shape |
| `a.copy()` | `copy` | Same shape |

Templates SHOULD prefer BLAS when applicable.

### Stride Optimization

For broadcast iteration, computing addresses via:
```
addr = offset + sum(idx[k] * stride[k])
```

Can be optimized when strides have patterns:
- `stride[k] = 0`: Skip multiply, always same address
- Contiguous inner dimension: Increment pointer instead of recompute

---

## Operator Overloading

### Python

```python
class Array:
    def __add__(self, other): return self.add(other)
    def __radd__(self, other): return self.add(other)  # scalar + array
    def __sub__(self, other): return self.sub(other)
    # etc.
```

### Java

```java
// No operator overloading - use methods
Array c = a.add(b);
```

### Rust

```rust
impl Add<Array> for Array {
    type Output = Array;
    fn add(self, other: Array) -> Array { ... }
}
```

---

## Scalar Promotion

When one operand is a scalar:

```python
a + 5  # 5 cast to array's dtype, used directly
```

### Rules

1. Scalar cast to array's dtype (see [type-promotion.md](type-promotion.md))
2. Conceptually a 0-d array that broadcasts to any shape
3. Implementations optimize: no actual 0-d array allocation

**Clarification - "conceptually 0-d" applies ONLY to shape:**

| Term | Shape behavior | Dtype behavior |
|------|----------------|----------------|
| Language scalar (`int`, `float`) | Broadcasts like shape `()` | Casts to array's dtype (scalar promotion) |
| 0-d Array object (`Array(5.0)`) | Has shape `()` | Must match exactly (array rules) |

The phrase "conceptually 0-d" describes **shape broadcasting only**. For dtype rules, language scalars and 0-d Arrays are completely different:
- `arr + 5` → scalar promotes, 5 casts to arr's dtype
- `arr + Array(5.0, dtype='float64')` → dtype mismatch error if arr is float32

See type-promotion.md §Clarification: Two Separate Concepts for the full decision tree.

---

## In-Place Operations

### With Broadcasting

In-place broadcast operations (`a += b` where `b` broadcasts) are valid IFF:
- `a.shape` equals broadcast result shape
- `a` is writeable (not a read-only view)
- `a` is not itself a broadcast view (no stride=0 dimensions with shape>1)

**Required preconditions** (from facts.md):

```yaml
preconditions:
  - type: writeable
    array: self        # Array permits writes
  - type: no_broadcast_writes
    array: self        # Array is not a broadcast view
  - type: broadcast_compatible
    arrays: [self, other]  # Shapes can broadcast
```

```python
a = Array([1, 2, 3])
b = Array([1])
a += b  # Valid: result shape (3,) == a.shape
```

**Clarification on write prohibition:** The memory model prohibits writing to broadcast *views* (stride=0). In `a += b`:
- `b` is broadcast to a read-only view with stride=0
- The write goes to `a`, which has normal strides
- This is valid because we read from the broadcast view, write to the destination

The prohibition applies to `broadcast_view[i] = value`, not to reading from broadcast views during in-place operations.

### Invalid Cases

```python
a = Array([1])
b = Array([1, 2, 3])
a += b  # ERROR: result shape (3,) != a.shape (1,)
```

```python
b_view = b.broadcast_to((3, 3))
b_view[0, 0] = 5  # ERROR: cannot write to broadcast view (stride=0)
```

---

## Error Messages

Broadcasting errors MUST be clear:

```
# Bad
ValueError: incompatible shapes

# Good
ValueError: cannot broadcast shapes (3, 4) and (5,):
  dimension 0: 4 vs 5 (neither is 1)
```

---

## Test Requirements

### Unit Tests

- Shape computation for all example cases
- Stride computation for broadcast views
- Write rejection on broadcast views
- Error messages for incompatible shapes

### Integration Tests

- Binary ops with various shape combinations
- Scalar promotion
- In-place operations
- BLAS delegation when applicable

### Property Tests

- `broadcast_shapes(a, b) == broadcast_shapes(b, a)` (commutativity)
- `broadcast_shapes(a, broadcast_shapes(b, c)) == broadcast_shapes(broadcast_shapes(a, b), c)` (associativity)
- Result shape dimensions >= all input dimensions

---

## Implementation Order

1. **Schema**: Add `broadcast` field to `schema/types.yml`
2. **Spec**: Add element-wise methods to `spec/array.yml`
3. **Derivations**: Add `is_broadcast_op`, `broadcast_pattern`, `iteration_strategy`
4. **Templates**: Implement per-substrate iteration
5. **Tests**: Unit, integration, property tests
6. **Operators**: Language-specific operator overloading

**See also:** [pipeline.md](pipeline.md) for how these stages fit into the generation pipeline.

---

## Resolved Decisions

The following questions have been researched and resolved. See `reports/` for detailed analysis.

| Question | Decision | Rationale |
|----------|----------|-----------|
| Type promotion | See [type-promotion.md](type-promotion.md) | Scalar-only promotion; arrays require exact match |
| Lazy vs eager | Stay lazy (stride=0) | Already correct; industry standard |
| Reduction optimization | Pattern recognition (future) | v1: naive; v2: detect patterns like `sum(a*b)` → `dot` |
| SIMD | OpenMP SIMD pragmas | Auto-vectorize by default; explicit Highway for C++ |
| GPU | v2+ future work | cuBLAS doesn't broadcast; requires kernel generation |

---

## Lazy Broadcast Views

Broadcasting uses stride=0 views (already implemented). This is **lazy by default**—no data is copied.

```python
a = Array([1, 2, 3])              # shape (3,), strides (8,)
b = a.broadcast_to((1000, 3))     # shape (1000, 3), strides (0, 8)
# b uses same storage as a, no allocation
```

### When to Materialize

Broadcast views are materialized (copied) only when:

1. **BLAS requires contiguous**: Some operations need dense memory
2. **User explicitly requests**: `b.copy()` or `b.canonical()`
3. **In-place modification**: Broadcast views are read-only

**Do NOT materialize** speculatively. Let the user or BLAS layer decide.

---

## SIMD Vectorization

Templates SHOULD emit code that auto-vectorizes.

### Default: OpenMP SIMD Pragmas

```c
#pragma omp simd
for (int i = 0; i < n; i++) {
    out[i] = a[i] + b[i];
}
```

### Broadcast-Aware Patterns

For scalar broadcast (`a + scalar`), hoist the scalar:

```c
float s = scalar;  // hoisted
#pragma omp simd
for (int i = 0; i < n; i++) {
    out[i] = a[i] + s;  // no memory load for scalar
}
```

For stride=0 broadcast, compilers recognize invariant loads:

```c
// b has stride 0 on axis 0
#pragma omp simd
for (int i = 0; i < n; i++) {
    out[i] = a[i] + b[0];  // compiler hoists b[0]
}
```

### Explicit SIMD (Future)

For C++ hot paths, consider Google Highway for explicit vectorization. This is optional and substrate-specific.

---

## Reduction Optimization (Future)

### The Opportunity

```python
sum(a * b)  # where a and b broadcast
```

Naive: Materialize `a * b` (potentially huge), then reduce.
Optimized: Fuse multiply and accumulate, never materialize.

### Pattern Recognition

Detect common patterns and dispatch to optimized code:

| Pattern | Optimization |
|---------|--------------|
| `sum(a * b)` same shape | → `dot(a, b)` |
| `sum(row * col)` | → outer product reduction |
| `sum(a * scalar)` | → `scalar * sum(a)` |

### Implementation Tier

**v1:** Naive implementation (materialize, then reduce)
**v2:** Pattern recognition for common cases
**v3:** Expression templates / lazy fusion

This is explicitly deferred to avoid over-engineering v1.

---

## GPU Broadcasting (Future)

GPU support is v2+ scope. Key findings from research:

1. **cuBLAS doesn't broadcast**: BLAS operations require exact shape match
2. **Requires kernel generation**: Element-wise ops need custom CUDA/HIP kernels
3. **Memory model ready**: `device_kind` and `device_id` already in spec

### Path Forward

1. CPU broadcasting works now (stride=0 views)
2. GPU BLAS operations work now (cuBLAS, etc.)
3. GPU element-wise broadcasting requires kernel infrastructure (v2)

---

## References

### External
- [NumPy Broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html)
- [opt_einsum](https://optimized-einsum.readthedocs.io/) - Reduction optimization
- [Google Highway](https://github.com/google/highway) - SIMD library

### Internal Specs
- [memory-model-core.md](../memory-model/memory-model-core.md) - Stride semantics
- [type-promotion.md](type-promotion.md) - Dtype rules for broadcasting ops
- [array.yml](../../spec/array.yml) - Array method definitions

### Research Reports
- [lazy-vs-eager-broadcast.md](../../reports/lazy-vs-eager-broadcast.md) - Materialization policy
- [broadcast-reduction-optimization.md](../../reports/broadcast-reduction-optimization.md) - Fusion opportunities
- [simd-vectorization.md](../../reports/simd-vectorization.md) - Vectorization strategy
- [gpu-broadcasting.md](../../reports/gpu-broadcasting.md) - Device array roadmap
