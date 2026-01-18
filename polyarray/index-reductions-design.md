# Index Reductions Design Document

**Status:** Approved
**Author:** Claude + Q
**Date:** 2025-01-04

---

## Problem Statement

Neural networks need `argmax` to determine predicted class:

```python
output = model.forward(image)  # shape (10,) - probabilities per digit
predicted = output.argmax()     # → 7 (the digit with highest probability)
```

Polyarray currently has `abs_argmax` (BLAS `iamax`), which:
- Returns index of max **absolute value** (not max value)
- Works on whole array only (no axis parameter)
- Is a thin BLAS wrapper, not a general reduction

We need axis-aware `argmax`/`argmin` that:
- Returns index of max/min **value** (not absolute)
- Supports `axis` parameter like other reductions
- Integrates with existing reduction infrastructure

---

## Design Philosophy

### The Wrong Way

```python
# In derivations - FORBIDDEN
if operation.name == "argmax":
    return "i64"

# In templates - FORBIDDEN
{% if method.name == "argmax" %}
    {{ render_argmax_loop() }}
{% endif %}
```

This violates Polyarray's core principle: **derivations work from field values, never operation names**.

### The Right Way

The insight: `argmax` is not a special operation. It's a **reduction with different output semantics**.

| Operation | Comparison | Tracks | Returns |
|-----------|------------|--------|---------|
| `max` | `>` | best value | value |
| `argmax` | `>` | best value + its index | index |
| `min` | `<` | best value | value |
| `argmin` | `<` | best value + its index | index |

The **comparison logic is identical**. Only the accumulator structure and return value differ.

This means we can express index reductions as a **field value**, not a special case:

```yaml
# max - value reduction
max:
  reduction_spec:
    binary_op: maximum
    result_kind: value      # ← the primitive

# argmax - index reduction (same comparison!)
argmax:
  reduction_spec:
    binary_op: maximum
    result_kind: index      # ← same comparison, different output
```

Templates and derivations branch on `result_kind`, never on operation name.

---

## The Primitive

### Schema Addition

```yaml
# schema/types.yml

ReductionResultKind:
  description: "What a reduction operation returns"
  values:
    - value    # Return the accumulated value (sum, prod, max, min)
    - index    # Return the index of the extremum (argmax, argmin)
  default: value
```

This is the **single primitive** that distinguishes index reductions from value reductions.

### Why This Primitive?

1. **Minimal** - One field captures the entire semantic difference
2. **Orthogonal** - Independent of `binary_op` (can combine with `maximum` or `minimum`)
3. **Derivable** - All other differences (dtype, loop structure) derive from this
4. **Extensible** - Future index reductions (argmedian?) just set `result_kind: index`

---

## The Derivation Chain

From `result_kind` + `binary_op`, derive everything else:

### 1. `needs_index_tracking`

```python
@registry.register("needs_index_tracking", Scope.METHOD,
    inputs={"result_kind": "reduction_spec.result_kind"})
def derive_needs_index_tracking(result_kind: str | None) -> bool:
    """Whether the reduction loop must track element indices."""
    return result_kind == "index"
```

**Used by:** Templates to select loop pattern.

### 2. `reduction_comparator`

```python
@registry.register("reduction_comparator", Scope.METHOD,
    inputs={"binary_op": "reduction_spec.binary_op", "result_kind": "reduction_spec.result_kind"})
def derive_reduction_comparator(binary_op: str | None, result_kind: str | None) -> str | None:
    """Comparison operator for index reductions."""
    if result_kind != "index":
        return None

    # Derive comparator from binary_op
    comparators = {
        "maximum": ">",
        "minimum": "<",
    }
    return comparators.get(binary_op)
```

**Used by:** Templates to generate `if (data[i] > best_val)`.

### 3. `reduction_result_dtype`

```python
@registry.register("reduction_result_dtype", Scope.METHOD,
    inputs={"result_kind": "reduction_spec.result_kind", "dtype_from": "result.dtype_from"})
def derive_reduction_result_dtype(result_kind: str | None, dtype_from: str | None) -> str:
    """Result dtype for reduction operations."""
    if result_kind == "index":
        return "i64"  # Index reductions always return platform integer
    return dtype_from  # Value reductions preserve input dtype
```

**Used by:** Templates for result array allocation, return type.

### 4. `reduction_uses_identity`

```python
@registry.register("reduction_uses_identity", Scope.METHOD,
    inputs={"result_kind": "reduction_spec.result_kind"})
def derive_reduction_uses_identity(result_kind: str | None) -> bool:
    """Whether reduction starts from identity element."""
    # Index reductions start from first element, not identity
    # (can't have index of nothing)
    return result_kind != "index"
```

**Used by:** Templates to decide initialization strategy.

### Derivation DAG

```
reduction_spec.result_kind ─┬─► needs_index_tracking
                            ├─► reduction_result_dtype
                            ├─► reduction_uses_identity
                            │
reduction_spec.binary_op ───┴─► reduction_comparator
```

All derivations read field values. None read operation names.

---

## Loop Patterns

### Value Reduction Loop (existing)

For `sum`, `prod`, `max`, `min`:

```
accumulator = identity
for i in 0..n:
    accumulator = binary_op(accumulator, data[i])
return accumulator
```

Characteristics:
- Single accumulator (the value)
- Starts from identity element
- Returns the accumulator directly

### Index Reduction Loop (new)

For `argmax`, `argmin`:

```
best_value = data[0]
best_index = 0
for i in 1..n:
    if data[i] <comparator> best_value:
        best_value = data[i]
        best_index = i
return best_index
```

Characteristics:
- Dual accumulator (value for comparison, index to return)
- Starts from first element (index 0)
- Returns only the index

### Why O(n)?

Both loops are single-pass O(n). The index reduction:
- Visits each element exactly once
- Updates both accumulators in the same iteration
- No second pass needed

The naive workaround (`max()` then search) would be O(2n). This design avoids that.

---

## Template Implementation

### Shared Macro Structure

```jinja2
{# macros/reduction_loop.j2 #}

{% macro reduction_loop(method, data_expr, size_expr) %}
{% if method.needs_index_tracking %}
    {{ index_reduction_loop(method, data_expr, size_expr) }}
{% else %}
    {{ value_reduction_loop(method, data_expr, size_expr) }}
{% endif %}
{% endmacro %}
```

### Python Template

```jinja2
{# python/reduction.j2 #}

{% macro index_reduction_loop(method, data, size) %}
if {{ size }} == 0:
    raise ValueError("{{ method.name }} of empty array")

best_val = {{ data }}[0]
best_idx = 0
for i in range(1, {{ size }}):
    if {{ data }}[i] {{ method.reduction_comparator }} best_val:
        best_val = {{ data }}[i]
        best_idx = i
return best_idx
{% endmacro %}

{% macro value_reduction_loop(method, data, size) %}
acc = {{ method.reduction_identity_expr }}
for i in range({{ size }}):
    acc = {{ method.binary_op_expr }}(acc, {{ data }}[i])
return acc
{% endmacro %}
```

### Rust Template

```jinja2
{# rust/reduction.j2 #}

{% macro index_reduction_loop(method, data, size) %}
if {{ size }} == 0 {
    panic!("{{ method.name }} of empty array");
}

let mut best_val = {{ data }}[0];
let mut best_idx: i64 = 0;
for i in 1..{{ size }} {
    if {{ data }}[i] {{ method.reduction_comparator }} best_val {
        best_val = {{ data }}[i];
        best_idx = i as i64;
    }
}
best_idx
{% endmacro %}
```

### Go Template

```jinja2
{# go/reduction.j2 #}

{% macro index_reduction_loop(method, data, size) %}
if {{ size }} == 0 {
    panic("{{ method.name }} of empty array")
}

bestVal := {{ data }}[0]
bestIdx := int64(0)
for i := int64(1); i < {{ size }}; i++ {
    if {{ data }}[i] {{ method.reduction_comparator }} bestVal {
        bestVal = {{ data }}[i]
        bestIdx = i
    }
}
return bestIdx
{% endmacro %}
```

### Zig Template

```jinja2
{# zig/reduction.j2 #}

{% macro index_reduction_loop(method, data, size) %}
if ({{ size }} == 0) {
    @panic("{{ method.name }} of empty array");
}

var best_val = {{ data }}[0];
var best_idx: i64 = 0;
var i: i64 = 1;
while (i < {{ size }}) : (i += 1) {
    if ({{ data }}[@intCast(i)] {{ method.reduction_comparator }} best_val) {
        best_val = {{ data }}[@intCast(i)];
        best_idx = i;
    }
}
return best_idx;
{% endmacro %}
```

---

## Axis Support

Index reductions use the **same axis infrastructure** as value reductions.

### Single Axis (v1)

```python
arr = Array([[1, 5, 3],
             [4, 2, 6]])  # shape (2, 3)

arr.argmax(axis=0)  # → [1, 0, 1]  (index of max in each column)
arr.argmax(axis=1)  # → [1, 2]     (index of max in each row)
arr.argmax()        # → 5         (flat index of global max)
```

The axis logic is identical to `max`—only the inner loop differs. For `axis=None`,
the result is a 0-D `i64` array containing the flat index in row-major (C-order)
iteration order.

### Multi-Axis (Deferred)

```python
arr.argmax(axis=(0, 1))  # What does this return? Ambiguous.
```

Options:
1. Flat index into raveled sub-array
2. Tuple of indices
3. Error

**Decision:** Defer multi-axis to v2. Single axis covers neural network needs.
`axis=tuple` raises a `ValueError` in v1.

### Keepdims

```python
arr.argmax(axis=1, keepdims=True)  # shape (2, 1) instead of (2,)
```

Works identically to value reductions—shape logic is shared.

---

## Spec Updates Required

### 1. `schema/types.yml`

```yaml
# Add new enum
ReductionResultKind:
  description: "What a reduction operation returns"
  values:
    - value
    - index
  default: value

# Extend ReductionSpec (if structured type exists)
# Or document that reduction_spec can have result_kind field
```

### 2. `docs/metacompiler/reductions.md`

Add new section:

```markdown
## Index Reductions

Index reductions return the position of an extremum rather than its value.

### Primitive Field

`result_kind`: Determines what the reduction returns.

| Value | Meaning | Examples |
|-------|---------|----------|
| `value` | Return accumulated value | sum, prod, max, min |
| `index` | Return index of extremum | argmax, argmin |

### Derivations

From `result_kind: index`, derive:
- `needs_index_tracking: true`
- `reduction_result_dtype: i64`
- `reduction_uses_identity: false`
- `reduction_comparator`: from binary_op (maximum→>, minimum→<)

### Loop Pattern

[Include the loop pattern description from above]

### Axis Behavior

- `axis=None`: Returns a 0-D `i64` array containing the flat index (row-major)
- `axis=int`: Returns index along that axis
- `axis=tuple`: Not supported in v1 (raise `ValueError`)

### Empty Array Behavior

Index reductions on empty arrays raise `ValueError`.
(Unlike value reductions which may return identity.)
```

### 3. `spec/array.yml`

```yaml
# Add new methods

argmax:
  description: "Index of maximum value along axis"
  signature: "(self, axis=None, keepdims=False) -> Array"
  category: reduction
  array_method_pattern: "reduction"
  dtype_constraint: ordered  # No complex (can't compare)
  reduction_spec:
    binary_op: maximum
    result_kind: index
  preconditions:
    - axis_valid: [self, axis]
    - nonempty: self  # Can't get index of nothing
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
    kind: new_array
  notes: "Returns i64 array of indices. Raises ValueError on empty input."      

argmin:
  description: "Index of minimum value along axis"
  signature: "(self, axis=None, keepdims=False) -> Array"
  category: reduction
  array_method_pattern: "reduction"
  dtype_constraint: ordered
  reduction_spec:
    binary_op: minimum
    result_kind: index
  preconditions:
    - axis_valid: [self, axis]
    - nonempty: self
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
    kind: new_array
  notes: "Returns i64 array of indices. Raises ValueError on empty input."      
```

Note: Result dtype is derived from `result_kind` (`reduction_result_dtype`), so
`dtype_override` is not set in the spec.

### 4. `polyarray/derivations/method.py`

Add the four derivations described above:
- `needs_index_tracking`
- `reduction_comparator`
- `reduction_result_dtype`
- `reduction_uses_identity`

### 5. Language Templates

Update reduction templates for each language to handle `needs_index_tracking`.

---

## Edge Cases

### Empty Arrays

```python
Array([]).argmax()  # ValueError: argmax of empty array
```

Unlike `sum` (returns 0) or `prod` (returns 1), there's no sensible index for an empty array.

### Single Element

```python
Array([42]).argmax()  # → 0
```

Works correctly—the only element is at index 0.

### NaN Handling

```python
Array([1.0, float('nan'), 3.0]).argmax()  # → ?
```

Options:
1. Propagate NaN comparison semantics (NaN > x is always false)
2. Skip NaNs (find max of non-NaN values)
3. Return index of first NaN

**Decision:** Follow the loop semantics (and NumPy behavior): comparisons with
`NaN` are always false. The reduction initializes `best_val` from the first
element, so:
- If the first element is `NaN`, the result is index 0.
- If the first element is finite, later `NaN` values never replace it.
- If all values are `NaN`, the result is index 0.

### Ties

```python
Array([5, 5, 5]).argmax()  # → 0 (first occurrence)
```

Return index of **first** maximum, matching NumPy behavior.

---

## Testing Strategy

### Unit Tests

```python
# Basic functionality
assert Array([1, 3, 2]).argmax() == 1
assert Array([1, 3, 2]).argmin() == 0

# Axis support
arr = Array([[1, 5], [3, 2]])
assert arr.argmax(axis=0) == Array([1, 0])
assert arr.argmax(axis=1) == Array([1, 0])

# Keepdims
assert arr.argmax(axis=1, keepdims=True).shape == (2, 1)

# Edge cases
with pytest.raises(ValueError):
    Array([]).argmax()

# Dtype
assert Array([1.0, 2.0]).argmax().dtype == 'i64'
```

### Property Tests

```python
@given(arrays(dtype=float64, shape=...))
def test_argmax_is_max_index(arr):
    if arr.size > 0:
        idx = arr.argmax()
        assert arr.flat[idx] == arr.max()
```

---

## Implementation Order

1. **Schema** - Add `ReductionResultKind` enum
2. **Spec** - Add `argmax`/`argmin` to `array.yml`
3. **Derivations** - Add the four new derivations
4. **Templates** - Add index reduction loop macro to each language
5. **Tests** - Unit tests, property tests, golden tests
6. **Docs** - Update `reductions.md`

Estimated effort: 2-3 days.

---

## Summary

| Aspect | Design Choice | Rationale |
|--------|--------------|-----------|
| Primitive | `result_kind: index` | Minimal, orthogonal, derivable |
| No hardcoding | Branch on field values | Polyarray philosophy |
| O(n) | Single-pass dual-accumulator | Performance |
| Axis support | Reuse existing infrastructure | DRY |
| Multi-axis | Defer to v2 | Ambiguous semantics |
| Empty arrays | Raise error | No sensible index |
| Result dtype | Fixed `i64` | Indices are integers |

The design adds one primitive field and derives everything else. No operation-name conditionals anywhere. `argmin` comes free once `argmax` works.
