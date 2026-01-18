# Reductions Specification

**Version:** 1.0
**Status:** Approved
**Depends on:** array.yml, annotation-fields.md, broadcasting.md, facts.md, types.yml

---

## Overview

Reductions are axis-aware operations that aggregate array elements to produce lower-dimensional results. Unlike element-wise operations (broadcasting) or BLAS operations (FFI wrappers), reductions are **Array Methods generating iteration code**.

This provides NumPy-compatible reduction semantics across all target languages while maintaining the metacompiler's declarative architecture.

---

## Reduction Implementation Types

**Derived field:** `reduction_impl` determines how a reduction is implemented.

| `reduction_impl` | Examples | Implementation |
|------------------|----------|----------------|
| `blas` | `dot`, `nrm2`, `abs_sum`, `abs_max` | FFI calls to BLAS backend |
| `loop` | `sum`, `mean`, `max`, `min`, `std`, `var`, `any`, `all` | Generated iteration code |

**Derivation rule:**
- If method has `operation` field → `reduction_impl: blas`
- If method has `reduction_spec` field (no `operation`) → `reduction_impl: loop`
- Otherwise → `null` (not a reduction)

BLAS reductions remain unchanged as Operations with Variants. Array reductions are Methods with `category: reduction` and a `reduction_spec`.

**Why separate?** BLAS reductions are heavily optimized for specific patterns (inner products, norms). Axis-aware reductions require runtime shape computation and flexible dimension handling that BLAS doesn't provide.

### Naming: BLAS vs Array Methods

BLAS wrappers use `abs_*` prefix to indicate absolute-value semantics. Array methods use intuitive names.

| Array Method | BLAS Wrapper | Difference |
|--------------|--------------|------------|
| `max` | `abs_max` | Array: max value. BLAS: max \|x\| |
| `min` | `abs_min` | Array: min value. BLAS: min \|x\| |
| `sum` | `abs_sum` | Array: sum of values. BLAS: sum of \|x\| |
| `argmax` | `abs_argmax` | Array: index of max value. BLAS: index of max \|x\| |
| `argmin` | (none) | Array: index of min value. No BLAS wrapper |

**Resolution:** No collision. BLAS wrappers are explicitly named with `abs_` prefix in `spec/array.yml`.

---

## Reduction Operations

### Core Reductions

| Operation | Binary Op | Identity | Notes |
|-----------|-----------|----------|-------|
| `sum` | `add` | `0` | Element-wise sum |
| `prod` | `multiply` | `1` | Element-wise product |
| `max` | `maximum` | `-inf` (dtype-dependent) | Maximum element |
| `min` | `minimum` | `+inf` (dtype-dependent) | Minimum element |
| `any` | `logical_or` | `false` | Logical OR (boolean arrays only) |
| `all` | `logical_and` | `true` | Logical AND (boolean arrays only) |

### Derived Reductions

| Operation | Formula | Passes | Notes |
|-----------|---------|--------|-------|
| `mean` | `sum / count` | 1 | Average value |
| `var` | `mean((x - mean)²)` | 2 | Variance (population) |
| `std` | `sqrt(var)` | 2 | Standard deviation |

**Identity values by dtype:**

| DType | `max` identity | `min` identity | `sum` | `prod` | `any` | `all` |
|-------|----------------|----------------|-------|--------|-------|-------|
| `bool` | TypeError | TypeError | TypeError | TypeError | `false` | `true` |
| `i8` | -128 | 127 | 0 | 1 | N/A | N/A |
| `i16` | -32768 | 32767 | 0 | 1 | N/A | N/A |
| `i32` | INT32_MIN (-2147483648) | INT32_MAX (2147483647) | 0 | 1 | N/A | N/A |
| `i64` | INT64_MIN | INT64_MAX | 0 | 1 | N/A | N/A |
| `u8` | 0 | 255 | 0 | 1 | N/A | N/A |
| `u16` | 0 | 65535 | 0 | 1 | N/A | N/A |
| `u32` | 0 | UINT32_MAX (4294967295) | 0 | 1 | N/A | N/A |
| `u64` | 0 | UINT64_MAX | 0 | 1 | N/A | N/A |
| `f32` | `-inf` | `+inf` | 0.0 | 1.0 | N/A | N/A |
| `f64` | `-inf` | `+inf` | 0.0 | 1.0 | N/A | N/A |
| `c64` | TypeError | TypeError | 0+0j | 1+0j | N/A | N/A |
| `c128` | TypeError | TypeError | 0+0j | 1+0j | N/A | N/A |

**Note on max/min identity:**
- For `max`, identity is the dtype's minimum representable value (most negative)
- For `min`, identity is the dtype's maximum representable value (most positive)
- Unsigned integers: `max` identity is 0, `min` identity is MAX
- Complex dtypes have no total ordering → `max`/`min` raise TypeError

**Rationale:** Integer dtypes use platform limits. Floating-point uses IEEE 754 infinity. Complex dtypes cannot be ordered; max/min on complex arrays is a type error.

### DType Constraints

- `any` and `all` accept **only** `bool`.
- `max` and `min` accept **ordered numeric** dtypes (integers, floats; no complex or bool).
- `sum`, `prod`, `mean` accept numeric dtypes **excluding** `bool` (integers, floats, complex).
- `var`, `std` accept real numeric dtypes **excluding** `bool` (integers, floats).
- `sum` and `prod` on `bool` are **TypeError** (bool is not numeric).

---

## Axis Parameter Semantics

The `axis` parameter determines which dimensions are reduced.

### Axis Values

```python
axis=None      # Reduce all axes → 0-D result (scalar array)
axis=int       # Reduce single axis → result rank = input rank - 1
axis=tuple     # Reduce multiple axes → result rank = input rank - len(axes)
axis=()        # Empty tuple → no reduction, returns copy
```

**Result rank formula:** `result_rank = input_rank - len(axes)` (unless `keepdims=True`)

### Negative Axes

Negative indices count from the end, following NumPy convention:

```python
arr.shape = (2, 3, 4)
axis=-1  # Same as axis=2 (rightmost dimension)
axis=-2  # Same as axis=1 (middle dimension)
```

**Normalization:** Runtime helpers convert negative indices to non-negative. Templates emit calls to these helpers (see Runtime Helpers section).

### Edge Cases

| Case | Behavior | Rationale |
|------|----------|-----------|
| `axis=()` | Returns a **copy** (new array, new storage, same data) | Maintains invariant: reductions always return newly allocated arrays |
| Duplicate axes `(0, 0)` | **ValueError** | Silent deduplication hides user errors |
| Out of bounds axis | **IndexError** with helpful message | Standard behavior |

**Why axis=() returns copy, not view:** Reduction methods should always allocate new storage. If `axis=()` returned `self` or a view, users could inadvertently mutate the original array through the "result". Returning a copy maintains consistent semantics.

---

## Result Shape Algorithm

The result shape depends on `axis` and `keepdims`.

### Algorithm

```python
def reduction_result_shape(input_shape, axis, keepdims):
    """Compute shape of reduction result.

    Args:
        input_shape: tuple of ints (input array shape)
        axis: None | int | tuple of ints
        keepdims: bool

    Returns:
        tuple of ints (result shape)
    """
    if axis is None:
        # Reduce all dimensions
        return () if not keepdims else (1,) * len(input_shape)

    # Normalize axis to non-negative indices
    axes = normalize_axes(axis, len(input_shape))

    result = []
    for i, dim in enumerate(input_shape):
        if i in axes:
            # This dimension is reduced
            if keepdims:
                result.append(1)
            # else: skip (dimension removed)
        else:
            # Preserve this dimension
            result.append(dim)

    return tuple(result)


def normalize_axes(axis, ndim):
    """Normalize axis parameter to set of non-negative indices.

    Args:
        axis: int | tuple of ints (may be negative)
        ndim: int (number of dimensions)

    Returns:
        frozenset of ints (all non-negative)

    Raises:
        IndexError: if axis out of bounds
    """
    if isinstance(axis, int):
        axes = [axis]
    else:
        axes = list(axis)

    normalized = []
    for ax in axes:
        if ax < 0:
            ax = ndim + ax
        if ax < 0 or ax >= ndim:
            raise IndexError(f"axis {ax} out of bounds for {ndim}D array")
        normalized.append(ax)

    return frozenset(normalized)
```

### Examples

| Input Shape | Axis | keepdims | Result Shape | Notes |
|-------------|------|----------|--------------|-------|
| `(3, 4)` | `None` | `False` | `()` | Scalar (all reduced) |
| `(3, 4)` | `None` | `True` | `(1, 1)` | Scalar with dims kept |
| `(3, 4)` | `0` | `False` | `(4,)` | Column reduction |
| `(3, 4)` | `0` | `True` | `(1, 4)` | Column reduction, dim kept |
| `(3, 4)` | `1` | `False` | `(3,)` | Row reduction |
| `(2, 3, 4)` | `(0, 2)` | `False` | `(3,)` | Reduce dims 0 and 2 |
| `(2, 3, 4)` | `-1` | `False` | `(2, 3)` | Reduce last dim |

---

## keepdims Behavior

The `keepdims` parameter controls whether reduced axes remain in the output with size 1.

**Default:** `False` (reduced axes removed)

### With `keepdims=False`

```python
arr = Array([[1, 2, 3],
             [4, 5, 6]])  # shape (2, 3)

arr.sum(axis=0)  # shape (3,)  - rows reduced
arr.sum(axis=1)  # shape (2,)  - columns reduced
arr.sum()        # shape ()    - scalar
```

### With `keepdims=True`

```python
arr = Array([[1, 2, 3],
             [4, 5, 6]])  # shape (2, 3)

arr.sum(axis=0, keepdims=True)  # shape (1, 3)
arr.sum(axis=1, keepdims=True)  # shape (2, 1)
arr.sum(keepdims=True)          # shape (1, 1)
```

**Use case:** Broadcasting the result back to the original shape.

```python
# Normalize by column sums
col_sums = arr.sum(axis=0, keepdims=True)  # shape (1, 3)
normalized = arr / col_sums  # broadcasts to (2, 3)
```

---

## Empty Reduction Behavior

Empty array reduction behavior depends on the operation.

### Operations with Identity (return identity)

```python
empty = Array([], dtype='float32')  # shape (0,)

empty.sum()   # Returns 0.0  (identity for addition)
empty.prod()  # Returns 1.0  (identity for multiplication)
empty.any()   # Returns False (identity for OR)
empty.all()   # Returns True  (identity for AND)
```

**Rationale:** Identity ensures mathematical correctness. An empty sum is additive identity (0), empty product is multiplicative identity (1).

### Operations without Safe Identity (raise error)

```python
empty = Array([], dtype='float32')

empty.max()   # ValueError: zero-size array has no maximum
empty.min()   # ValueError: zero-size array has no minimum
```

**Rationale:** NumPy-compatible. Returning `-inf`/`+inf` would be mathematically valid but surprising. Users who want identity behavior can use `initial=` parameter (v2).

### Statistical Operations (error on empty)

```python
empty = Array([], dtype='float32')

empty.mean()  # ValueError: mean of empty array
empty.var()   # ValueError: variance of empty array
empty.std()   # ValueError: standard deviation of empty array
```

**Rationale:** Division by zero has no meaningful result. Fail-fast avoids silent data poisoning.

### Multi-dimensional Empty

```python
arr = Array(shape=(0, 3), dtype='float32')  # Empty: 0 rows, 3 cols

arr.sum(axis=0)  # shape (3,), each element is 0.0 (no rows to sum)
arr.sum(axis=1)  # shape (0,), empty result (row sums, but no rows)
arr.sum()        # 0-D array containing 0.0 (sum of all elements)
```

When reducing along an axis with non-zero size, the result contains identity values for each position. When reducing along an axis with zero size, the result has zero size along the reduced dimension.

---

## Integration with Array Spec

### Return Type: Always Array

**Decision:** Reductions always return an Array. For scalar results (axis=None, keepdims=False), return a 0-D array.

This eliminates union types and works uniformly across all languages. Matches JAX, PyTorch, and Array API standard. NumPy returning Python scalars is the outlier.

### Method Definition in `spec/array.yml`

```yaml
sum:
  description: "Sum of array elements over given axes"
  signature: "(self, axis=None, keepdims=False) -> Array"
  category: reduction
  array_method_pattern: "reduction"
  reduction_spec:
    binary_op: add
    identity: "0"
  preconditions:
    - axis_valid: [self, axis]
  params:
    - name: axis
      kind: axis_spec
      optional: true
      default: null
    - name: keepdims
      kind: flag
      optional: true
      default: false
  result:
    kind: new_array    # Always Array, even 0-D
    dtype_from: self
  notes: "Returns 0-D array when axis=None"
```

**Key fields:**
- `kind: axis_spec` - None | int | tuple[int]
- `kind: new_array` - Always returns new array (not scalar, not view)
- `reduction_spec` - Binary op and identity for loop generation
- `axis_valid` precondition - Validates axis parameter

### Extracting Scalar Values

Users who need actual scalars use extraction methods:

| Language | Method | Example |
|----------|--------|---------|
| **Python** | `__float__`, `__int__`, `__bool__` | `float(arr.sum())`, `if arr.any(): ...` |
| **Python** | `.item()` | `arr.sum().item()` |
| **Rust** | `.scalar()` | `arr.sum(None, false).scalar()` (panics if not 0-D) |
| **Go** | `.Float64()` | `arr.Sum().Float64()` (panics if not 0-D) |

**Python implementation:**

```python
class Array:
    def __float__(self):
        if self.ndim != 0:
            raise TypeError("only 0-D arrays can be converted to scalar")
        return float(self._data[0])

    def __int__(self):
        if self.ndim != 0:
            raise TypeError("only 0-D arrays can be converted to scalar")
        return int(self._data[0])

    def __bool__(self):
        if self.ndim != 0:
            raise ValueError("truth value of multi-element array is ambiguous")
        return bool(self._data[0])

    def item(self):
        if self.size != 1:
            raise ValueError("can only convert array with one element")
        return self._data.flat[0]
```

**Rationale:** 0-D arrays are first-class values. Users opt into scalar extraction explicitly. No union types, no runtime type checks on return values.

### Schema Additions (in `schema/types.yml`)

```yaml
# Parameter kind for axis parameter
ParamKind:
  values:
    # ... existing ...
    - axis_spec         # None | int | tuple[int] - axis selector for reductions

# Precondition type for axis validation
PreconditionType:
  values:
    # ... existing ...
    - axis_valid        # Axis parameter in bounds and no duplicates

# Reduction implementation strategy
ReductionImpl:
  description: "How a reduction is implemented"
  values:
    - blas              # FFI call to BLAS backend (e.g., dot, nrm2, abs_sum)
    - loop              # Generated iteration code with axis support
  nullable: true        # Null for non-reduction methods

# Binary operation for loop-based reductions
ReductionBinaryOp:
  values:
    - add               # sum
    - multiply          # prod
    - maximum           # max
    - minimum           # min
    - logical_or        # any
    - logical_and       # all

# Identity element specification
ReductionIdentity:
  description: "Identity element for reduction (may be dtype-dependent)"
  values:
    - "0"               # Additive identity (sum)
    - "1"               # Multiplicative identity (prod)
    - dtype_min         # Minimum value for dtype (max reduction)
    - dtype_max         # Maximum value for dtype (min reduction)
    - "false"           # Logical false (any)
    - "true"            # Logical true (all)
  note: "dtype_min/dtype_max resolved at codegen time per dtype"
```

**Note:** `array_or_scalar` result kind is NOT added. Reductions always return `new_array`.

---

## Derivations

### Required Derivations

| Field | Scope | Inputs | Output | Phase |
|-------|-------|--------|--------|-------|
| `reduction_impl` | METHOD | `operation`, `reduction_spec` | `"blas"` \| `"loop"` \| `null` | Stage 2 |
| `reduction_iteration_strategy` | METHOD | `params`, `reduction_impl` | Iteration pattern enum | Stage 2 |
| `reduction_identity_expr` | METHOD | `reduction_spec` | Identity expression for codegen | Stage 2 |

**Note:** `reduction_is_scalar` is NOT defined. With 0-D array returns, there is no type-level distinction. Result shape is always computed at runtime.

### Derivation Rules

**reduction_impl (key dispatch derivation):**

```python
@registry.register("reduction_impl", Scope.METHOD,
    inputs={"operation": "operation", "reduction_spec": "reduction_spec"},
    doc="Determine reduction implementation strategy")
def derive_reduction_impl(operation: str | None, reduction_spec: dict | None) -> str | None:
    """Determine how a reduction is implemented.

    Returns:
        - "blas": Has operation field, use FFI call
        - "loop": Has reduction_spec (no operation), generate iteration
        - None: Not a reduction
    """
    if operation is not None:
        return "blas"
    if reduction_spec is not None:
        return "loop"
    return None
```

**reduction_iteration_strategy:**

```python
@registry.register("reduction_iteration_strategy", Scope.METHOD,
    inputs={
        "params": "params",
        "reduction_impl": "reduction_impl"
    },
    doc="Determine iteration strategy for loop-based reduction")
def derive_reduction_iteration_strategy(params: list, reduction_impl: str | None) -> str | None:
    """Select optimal iteration pattern for reduction.

    Returns:
        - "reduce_all": axis=None, flatten and reduce (single loop)
        - "reduce_axis": Single axis, nested loops with inner reduction
        - "reduce_multi": Multiple axes, complex iteration order
        - "reduce_dispatch": Runtime dispatch based on axis value
        - None: Not a loop-based reduction
    """
    if reduction_impl != "loop":
        return None

    axis_param = next((p for p in params if p["name"] == "axis"), None)

    if not axis_param:
        # No axis parameter - always reduce all
        return "reduce_all"

    # Has axis parameter - strategy determined at runtime
    # Template generates dispatch based on axis value
    return "reduce_dispatch"
```

**Iteration strategies:**

| Strategy | When | Loop Pattern |
|----------|------|--------------|
| `reduce_all` | `axis=None` | Single linear scan over all elements |
| `reduce_axis` | `axis=int` | Outer loop over non-reduced dims, inner loop over reduced dim |
| `reduce_multi` | `axis=tuple` | Nested loops, reduced dims innermost for cache efficiency |
| `reduce_dispatch` | Runtime `axis` | Template generates all three patterns with runtime branch |

**reduction_identity_expr:**

```python
@registry.register("reduction_identity_expr", Scope.METHOD,
    inputs={
        "reduction_spec": "reduction_spec",
        "dtype_from": "result.dtype_from"
    },
    doc="Identity value per dtype")
def derive_reduction_identity_expr(reduction_spec: dict | None, dtype_from: str) -> str | None:
    """Compute identity expression for codegen."""
    if not reduction_spec:
        return None

    identity = reduction_spec.get("identity")

    # Identity can be a literal ("0", "1", "true", "false")
    # or a dtype-dependent token ("dtype_min", "dtype_max") resolved in codegen.
    return identity
```

---

## Runtime Helpers

**Key principle:** Templates emit calls to runtime helpers. Templates do NOT contain algorithms inline.

### Required Helpers (per language)

| Helper | Purpose | Signature |
|--------|---------|-----------|
| `_normalize_axes` | Validate and normalize axis parameter | `(axis, ndim) -> tuple[int]` |
| `_reduction_shape` | Compute result shape | `(shape, axes, keepdims) -> tuple[int]` |
| `_validate_axis` | Check bounds, no duplicates | `(axis, ndim) -> None or raise` |

### Python Implementation

```python
def _normalize_axes(axis, ndim):
    """Normalize axis parameter to tuple of non-negative indices.

    Raises:
        IndexError: if axis out of bounds
        ValueError: if duplicate axes
    """
    if axis is None:
        return tuple(range(ndim))

    if isinstance(axis, int):
        axes = [axis]
    else:
        axes = list(axis)

    normalized = []
    for ax in axes:
        if ax < 0:
            ax = ndim + ax
        if ax < 0 or ax >= ndim:
            raise IndexError(f"axis {ax} out of bounds for {ndim}D array")
        if ax in normalized:
            raise ValueError(f"duplicate axis {ax}")
        normalized.append(ax)

    return tuple(normalized)


def _reduction_shape(input_shape, axes, keepdims):
    """Compute shape of reduction result."""
    axes_set = set(axes)
    result = []
    for i, dim in enumerate(input_shape):
        if i in axes_set:
            if keepdims:
                result.append(1)
        else:
            result.append(dim)
    return tuple(result)
```

### Template Usage

Templates emit CALLS to helpers, not the helpers themselves:

```jinja2
{# Template outputs this code: #}
def sum(self, axis=None, keepdims=False):
    axes = _normalize_axes(axis, self.ndim)
    result_shape = _reduction_shape(self.shape, axes, keepdims)
    result = Array.empty(result_shape, self.dtype)
    # ... iteration code ...
    return result
```

**Rationale:** Templates render precomputed facts. Runtime logic belongs in runtime code. This keeps templates simple and testable.

---

## Template Requirements

### Substrate-Specific Templates

Templates MUST generate per-language:
- Result allocation (0-D array for scalar results)
- Iteration loops (nested for each axis)
- Accumulation pattern
- Identity value lookup
- Calls to runtime helpers

### Template Structure

```jinja2
{# python/reduction.j2 - substrate-specific #}
{% macro generate_reduction(method) %}
def {{ method.name }}(self, axis=None, keepdims=False):
    axes = _normalize_axes(axis, self.ndim)
    result_shape = _reduction_shape(self.shape, axes, keepdims)
    result = Array.empty(result_shape, self.dtype)

    {% if method.reduction_iteration_strategy == "reduce_dispatch" %}
    # Runtime dispatch based on axis value
    if len(axes) == self.ndim:
        {{ generate_reduce_all_loop(method) }}
    else:
        {{ generate_axis_loop(method, 'axes') }}
    {% endif %}

    return result
{% endmacro %}
```

---

## Performance Considerations

### Fast Paths

Templates SHOULD generate fast paths for common cases:

1. **Contiguous reduction:** Single linear scan when reducing all dimensions
2. **Innermost dimension:** Optimize for cache locality when reducing last axis
3. **Single axis:** Avoid nested loops for rank-1 reductions

### Iteration Strategy

| Strategy | When | Code Pattern |
|----------|------|--------------|
| Flat loop | axis=None, contiguous | Single `for i in range(size)` |
| Strided loop | axis=None, not contiguous | Nested loops with stride computation |
| Axis loop | axis=int, contiguous along axis | Outer loop over other dims, inner flat loop |
| General | axis=tuple | N-dimensional iteration with stride calc |

### BLAS Integration (Future)

**Caution:** Naive BLAS delegation is often unsound.

| Pattern | BLAS | Sound? | Issue |
|---------|------|--------|-------|
| `arr.sum()` | `asum` | **NO** | `asum` sums absolute values |
| `sum(a * b)` | `dot(a, b)` | YES | Mathematically equivalent |
| `sqrt(sum(a * a))` | `nrm2(a)` | YES | Definition of Euclidean norm |

BLAS delegation requires precondition analysis. Not in v1 scope.

---

## Two-Pass Reductions

Operations like `var` and `std` require multiple passes over the data.

### Variance Algorithm

```python
def var(arr, axis=None, keepdims=False, ddof=0):
    """Compute variance.

    Args:
        axis: Axes to reduce over
        keepdims: Keep reduced dimensions
        ddof: Delta degrees of freedom (divisor is N - ddof)
              ddof=0: population variance (default)
              ddof=1: sample variance (Bessel's correction)
    """
    # Pass 1: Compute mean
    mean_val = arr.mean(axis=axis, keepdims=True)

    # Pass 2: Compute squared deviations
    deviations = arr - mean_val  # broadcasts
    squared_devs = deviations * deviations

    # Sum of squared deviations divided by (N - ddof)
    n = arr.size if axis is None else product(arr.shape[i] for i in axes)
    variance = squared_devs.sum(axis=axis, keepdims=keepdims) / (n - ddof)

    return variance
```

**Why keepdims=True in pass 1?** Ensures broadcasting works correctly when computing deviations.

**Edge case:** When `n <= ddof`, raises `ValueError` (division by zero or negative).

### Standard Deviation

```python
def std(arr, axis=None, keepdims=False, ddof=0):
    variance = arr.var(axis=axis, keepdims=keepdims, ddof=ddof)
    return sqrt(variance)
```

**Template impact:** Two-pass reductions compose existing operations. Templates generate method chaining, not fused loops (v1). Fusion is deferred to v2+.

---

## Boolean Reductions

`any` and `all` are reduction operations on boolean arrays.

### Semantics

```python
any([True, False, False])   # True  (at least one True)
all([True, False, True])    # False (not all True)
any([False, False, False])  # False (none True)
all([True, True, True])     # True  (all True)
```

### Empty Arrays

```python
any([])  # False (identity for OR)
all([])  # True  (identity for AND)
```

### Invalid Operations

```python
Array([True, False]).sum()   # TypeError: sum not supported for bool
Array([True, False]).prod()  # TypeError: prod not supported for bool
```

### Short-Circuit Behavior

Templates MAY short-circuit:

```python
# any: stop at first True
# all: stop at first False
```

This is an optimization, not required for correctness.

---

## Deferred Features

### `initial=` Parameter

**Status:** Deferred to v2

**Semantics when implemented:**

```python
arr.sum(initial=10)  # sum(arr) + 10
arr.prod(initial=2)  # prod(arr) * 2
```

Starting value for the accumulator. If array is empty, returns `initial` (not identity).

**Rationale for deferral:** Adds template complexity (two accumulation modes). Primary use case is empty-array handling, which identity already covers. Rare in practice.

### `out=` Parameter

**Status:** Deferred to v2

**Semantics when implemented:**

```python
result = Array.empty(shape, dtype)
arr.sum(axis=0, out=result)  # Write result into existing array
```

**Requirements:**
- `out.shape` must equal result shape (error otherwise)
- `out.dtype` must equal result dtype (no implicit cast)
- Aliasing: if `out is arr`, behavior is undefined (may tighten in v3)

**Rationale for deferral:** Pre-allocation optimization. Requires specifying aliasing rules. Uncommon in high-level code.

### `where=` Parameter (Masked Reductions)

**Status:** Out of scope

**Why:** Masking is orthogonal to reductions. If needed, design as cross-cutting feature:
- Boolean indexing: `arr[mask].sum()`
- Masked views: `arr.where(mask).sum()`

Per-operation `where` parameters duplicate logic across all operations. Better to solve once at the view level.

### ~~`ddof=` Parameter (Degrees of Freedom)~~

**Status:** Included in v1

The `ddof` parameter is now part of v1 for `var` and `std`:

```python
arr.var(ddof=0)  # Population variance: sum((x - mean)²) / n (default)
arr.var(ddof=1)  # Sample variance: sum((x - mean)²) / (n - 1)
```

**Edge case:** Raises `ValueError` when `n <= ddof` (would result in division by zero or negative).

### Axis-Aware Index Reductions (argmax, argmin)
**Status:** Included in v1

Index reductions return positions instead of values. They share axis/shape logic
with value reductions but use a different loop structure.

**Primitive field:** `reduction_spec.result_kind`
- `value` (default): return accumulated value
- `index`: return index of extremum

**Derived fields (for `result_kind: index`):**
- `needs_index_tracking: true`
- `reduction_result_dtype: i64`
- `reduction_uses_identity: false`
- `reduction_comparator`: from `binary_op` (`maximum` -> `>`, `minimum` -> `<`)

**Axis behavior:**
- `axis=None`: 0-D `i64` array containing the flat index (row-major order)
- `axis=int`: index along that axis
- `axis=tuple`: not supported (raise `ValueError`)

**Empty arrays:** `ValueError` (no sensible index)

**NaN/ties:** First occurrence wins; NaN comparisons are false, so NaNs never
replace the current best (if the first element is NaN, the result is 0).

### Numerical Stability

**Status:** v1 uses naive summation; v2 may add stable algorithms

Naive `sum` and `mean` accumulate floating-point errors for large arrays. Mitigations:
- **Kahan summation:** Tracks error term, O(1) extra space
- **Pairwise summation:** Divide-and-conquer, O(log n) error growth

v1 uses naive loops. Templates MAY be updated in v2 to use stable algorithms without spec changes (implementation detail, not semantic).

---

## Error Messages

Reduction errors MUST be clear:

```
# Bad
ValueError: invalid axis

# Good
IndexError: axis 3 out of bounds for 2D array (valid: -2 to 1)
```

```
# Bad
TypeError: wrong dtype

# Good
TypeError: max/min not supported for complex dtypes (c64, c128).
Use abs() to get magnitude before reducing.
```

---

## Test Requirements

### Unit Tests

- Shape computation for all axis/keepdims combinations
- Negative axis normalization
- Empty array reductions (identity values)
- Dtype-specific identity values (integer limits, infinity)
- Error messages for out-of-bounds axes
- Type errors for invalid dtypes (e.g., sum/prod on bool, max/min on complex)

### Integration Tests

- All reduction operations with various shapes
- Two-pass reductions (var, std)
- Boolean reductions (any, all)
- Reduction composition (mean → sum / count)

### Property Tests

- `arr.sum(axis=k).shape == expected_shape(arr.shape, k, False)`
- `arr.sum() == sum(arr.flat)` (axis=None equivalence)
- `arr.sum(keepdims=True).ndim == arr.ndim` (keepdims preserves rank)
- `empty.sum() == 0` (identity for empty arrays)

---

## Implementation Order

1. **sum** - Baseline; exercises full pipeline (identity=0, simple binary op)
2. **prod** - Similar to sum, different op (identity=1, tests binary op abstraction)
3. **max/min** - Exposes dtype-dependent identity problem (infinity for floats, limits for ints)
4. **mean** - Compound operation (sum/count), tests composition
5. **any/all** - Boolean dtype, logical ops (tests dtype dispatch)
6. **var/std** - Two-pass, most complex (tests multi-pass template patterns)

**Milestone 1 (MVP):** sum, prod, max, min
**Milestone 2 (Complete):** mean, any, all, var, std

---

## Resolved Decisions

| # | Question | Decision | Rationale |
|---|----------|----------|-----------|
| 1 | BLAS naming collision | Rename BLAS to `abs_*` (`abs_max`, `abs_min`, etc.) | Users expect `max` to return max value, not max absolute value |
| 2 | Reduction dispatch | `reduction_impl` derivation (blas vs loop) | Single dispatch key based on field presence |
| 3 | Return type | Always Array (0-D for scalars) | No union types; matches JAX, PyTorch, Array API |
| 4 | Integer dtypes | Add full set (i8-i64, u8-u64) | Needed for identities; audio/image use cases |
| 5 | Templates compute | Move to runtime helpers | Templates render facts; runtime logic in runtime code |
| 6 | Empty max/min | Error (ValueError) | NumPy-compatible; surprising vs explicit |
| 7 | Empty mean/var/std | Error (ValueError) | Explicit failure avoids silent NaNs |
| 8 | Duplicate axes | Error (ValueError) | Silent deduplication hides user errors |
| 9 | axis=() | Returns copy (new array) | Maintains invariant: reductions always allocate |
| 10 | Complex max/min | TypeError | Complex numbers have no total ordering |
| 11 | Complex var/std | Disallow in v1 | Multiple valid definitions; niche use case |
| 12 | Bool sum/prod | Disallow in v1 | Bool is not numeric; avoid ambiguous semantics |
| 13 | ddof= parameter | Included in v1 | Population and sample variance both needed |
| 14 | initial= parameter | Deferred to v2 | Rare use case; identity handles empty arrays |
| 15 | out= parameter | Deferred to v2 | Optimization, not essential for v1 |
| 16 | argmax/argmin with axis | Included in v1 (axis=int); axis=tuple deferred | Multi-axis index return is ambiguous |
| 17 | Two-pass fusion | Deferred to v2 | Composition works; fusion is optimization |
| 18 | Numerical stability | Naive for v1 | Kahan/pairwise summation is v2 optimization |

---

## Examples

### Basic Reductions

```python
arr = Array([[1, 2, 3],
             [4, 5, 6]])  # shape (2, 3)

# Reduce all - returns 0-D array
result = arr.sum()          # 0-D array containing 21
float(result)               # 21.0 (extract scalar)
result.item()               # 21 (native Python int/float)

arr.mean()                  # 0-D array containing 3.5
arr.max()                   # 0-D array containing 6

# Reduce along axis 0 (down columns)
arr.sum(axis=0)             # 1-D array: [5, 7, 9], shape (3,)

# Reduce along axis 1 (across rows)
arr.sum(axis=1)             # 1-D array: [6, 15], shape (2,)

# Keep dimensions
arr.sum(axis=0, keepdims=True)   # 2-D array: [[5, 7, 9]], shape (1, 3)
```

### Multi-Axis Reduction

```python
arr = Array(shape=(2, 3, 4))

arr.sum(axis=(0, 2))        # Reduce dims 0 and 2, keep dim 1
                            # Result shape: (3,)

arr.sum(axis=(0, 1, 2))     # Reduce all dims
                            # Same as arr.sum() - 0-D array

arr.sum(axis=())            # No reduction - returns copy
                            # Same shape as arr
```

### Empty Arrays

```python
empty = Array([], dtype='float32')

empty.sum()   # 0-D array containing 0.0 (identity)
empty.prod()  # 0-D array containing 1.0 (identity)
empty.any()   # 0-D array containing False (identity)
empty.all()   # 0-D array containing True (identity)

empty.max()   # ValueError: zero-size array has no maximum
empty.min()   # ValueError: zero-size array has no minimum
empty.mean()  # ValueError: mean of empty array
empty.var()   # ValueError: variance of empty array
empty.std()   # ValueError: standard deviation of empty array
```

### Boolean Reductions

```python
mask = Array([True, False, True, False])

mask.any()  # 0-D array containing True
mask.all()  # 0-D array containing False

# Use __bool__ for conditionals
if mask.any():              # Works - __bool__ on 0-D array
    print("At least one True")

Array([]).any()             # 0-D array containing False (identity)
Array([]).all()             # 0-D array containing True (identity)
```

### Two-Pass Operations

```python
data = Array([1.0, 2.0, 3.0, 4.0, 5.0])

data.mean()  # 3.0
data.var()   # 2.0 (population variance)
data.std()   # 1.414... (sqrt(var))
```

---

## References

### External
- [NumPy Reduction Functions](https://numpy.org/doc/stable/reference/routines.statistics.html)
- [Array API Standard: Statistical Functions](https://data-apis.org/array-api/latest/API_specification/statistical_functions.html)

### Internal Specs
- [broadcasting.md](broadcasting.md) - Shape computation and iteration patterns
- [annotation-fields.md](annotation-fields.md) - Field catalog and derivation rules
- [facts.md](facts.md) - Precondition and result fact types
- [index-reductions-design.md](index-reductions-design.md) - Index reduction design (argmax, argmin)
- [array.yml](../../spec/array.yml) - Array method definitions

### Research Reports
None yet. Future work may include:
- Reduction optimization and fusion strategies
- SIMD vectorization for reductions
- GPU kernel generation for reductions
