# Type Promotion Specification

**Version:** 0.5
**Status:** Proposed
**Depends on:** memory-model-core.md, broadcasting.md

---

## Overview

Type promotion defines what happens when operations involve different dtypes. Polyarray uses **scalar-only promotion**: scalars cast to array dtype, arrays require exact dtype match.

This is simpler and more predictable than NumPy's rules, while remaining familiar for common cases.

---

## DType Reference

Dtypes are defined in:
- **Sizes/alignments:** [memory-model-core.md](../memory-model/memory-model-core.md) §Required Scalar Dtypes
- **Schema enum:** [schema/types.yml](../../schema/types.yml) `DType`

This spec extends with:
- **Boolean:** `'bool'` (1 byte, values 0 or 1) — defined in [memory-model-core.md](../memory-model/memory-model-core.md) §Required Scalar Dtypes. See §Boolean Dtype below for semantic rules.
- **User-facing representation:** Strings (see below)

### Core Types Reference

The type system has **three representations** of dtype, each with a distinct purpose:

| Representation | Where | Purpose |
|----------------|-------|---------|
| **Schema enum** (`DType`) | `schema/types.yml` | Machine-readable registry for codegen |
| **String literals** | User-facing APIs | Cross-language, human-readable |
| **Language-native types** | Generated code | Runtime type system (e.g., `numpy.float32`) |

**The relationship:**

```
Schema enum (f32, f64, c64, c128)
    ↓ templates read
String literals ('float32', 'float64', ...)
    ↓ templates generate
Language-native types (numpy.float32, Float.TYPE, f32, etc.)
```

**Canonical values:**
- Schema uses short names: `f32`, `f64`, `c64`, `c128`
- User-facing uses full names: `'float32'`, `'float64'`, `'complex64'`, `'complex128'`
- Aliases are defined in `schema/types.yml` and normalized at load time

### String Representation

User-facing APIs use **string literals** for dtypes:

```python
Array([1, 2], dtype='float32')
a.astype('float64')
```

**Why strings:**
1. Cross-language: Works in configs, JSON, DLPack interop
2. Familiar: Matches NumPy API
3. Simple: No codegen needed for enum types

Templates MAY generate language-native enums internally, but public API uses strings.

**Normalization points:**

| Stage | Format | Where |
|-------|--------|-------|
| Schema load | Short (`f32`, `c64`) | `schema/types.yml` DType enum |
| Annotation parse | Either (aliases resolved) | `loader.py` normalizes at load time |
| Template input | Short (`f32`) | Enriched IR uses schema format |
| Template output | User-facing (`'float32'`) | Templates emit full names |
| Runtime API | User-facing (`'float32'`) | Array constructor, astype() |

The loader resolves aliases (`float32` → `f32`) at parse time. Templates have access to both the short schema name (`f32`) and can derive the user-facing name via the `dtype_user_name` mapping in `schema/types.yml`.

---

## Core Principle

```
Arrays don't promote. Scalars do.
```

| Operation | Result |
|-----------|--------|
| `array + scalar` | Array dtype (scalar casts) |
| `array + array` | Must match (error if not) |

---

## Scalar-to-Array Promotion

When a scalar operates with an array, the scalar casts to the array's dtype.

### Rules

```python
a = Array([1.0, 2.0], dtype='float32')

a + 5       # int 5 → float32(5.0)
a + 5.0     # float 5.0 → float32(5.0)
a * 2.5     # float 2.5 → float32(2.5)
a + 1e-40   # float 1e-40 → float32 (subnormal, may lose precision)
```

### Rationale

1. **User intent is clear**: Writing `float32_array + 5` means "add 5 to each element as float32"
2. **No hidden allocations**: The array dtype is preserved
3. **Predictable**: Result dtype always equals input array dtype
4. **Matches BLAS constraints**: BLAS routines require uniform dtype

### Scalar Types

| Language | Scalar Types |
|----------|--------------|
| Python | `int`, `float`, `complex` |
| Java | `int`, `long`, `float`, `double` |
| Rust | `i32`, `i64`, `f32`, `f64` |
| Go | `int`, `int64`, `float32`, `float64` |

All numeric scalar types cast to the array's dtype using that language's standard conversion rules.

**Boolean scalars are NOT numeric scalars:**

In Python, `bool` is a subclass of `int`, so `isinstance(True, int)` returns `True`. Implementations MUST check for bool BEFORE int.

#### Boolean Scalar Detection Algorithm

Given a value `x` to classify as numeric scalar:

1. **If** `x` is a boolean type (language-specific check):
   - Return `false` (boolean is NOT a numeric scalar)
   - **Note:** This check MUST precede the integer check because in Python (and some other languages), `bool` is a subtype of `int`

2. **If** `x` is a numeric type (int, float, or complex):
   - Return `true`

3. **Otherwise:**
   - Return `false`

**Language-specific boolean detection:**

| Language | Boolean Check (MUST come first) | Numeric Check |
|----------|--------------------------------|---------------|
| Python | `isinstance(x, bool)` | `isinstance(x, (int, float, complex))` |
| Java | `x instanceof Boolean` | `x instanceof Number` |
| Rust | Pattern match on `bool` | Pattern match on numeric types |
| Go | Type assertion to `bool` | Type assertion to numeric types |

Attempting to use a boolean scalar in arithmetic is a `TypeError`:

```python
Array([1.0], dtype='float32') + True   # ERROR: unsupported operand type: bool
Array([1.0], dtype='float32') + int(True)  # OK: explicit cast to int
```

**Rationale:** Matching a boolean with arithmetic is almost always a bug. If you mean `1`, write `1`.

### Scalars vs 0-D Arrays

**Scalars** (language primitives like `int`, `float`) follow scalar promotion rules.

**0-D arrays** (rank-0 Array objects) are **arrays**, not scalars:

```python
a = Array([1.0], dtype='float32')
b = Array(5.0, dtype='float64')  # 0-d array, not scalar

a + 5.0  # OK: scalar promotes to float32
a + b    # ERROR: dtype mismatch (both are arrays, must match)
```

#### Operand Classification Algorithm

Given an operand `other` for a binary operation with array `self`:

1. **If** `other` is an Array instance:
   - Classification: **array**
   - **If** `self.dtype != other.dtype`:
     - MUST raise `TypeError` with message: `"cannot operate on arrays with different dtypes: {self.dtype} vs {other.dtype}"`
     - Message SHOULD include hint: `"use a.astype('{other.dtype}') + b"`
   - **Else**: Proceed with array-array operation

2. **If** `other` is a boolean type:
   - Classification: **unsupported**
   - MUST raise `TypeError`: boolean is not a numeric scalar
   - **Note:** This check MUST use the Boolean Scalar Detection Algorithm above

3. **If** `other` is a numeric type (int, float, or complex):
   - Classification: **scalar**
   - Cast `other` to `self.dtype` using language-standard conversion
   - Proceed with scalar-array operation

4. **Otherwise:**
   - Classification: **unsupported**
   - MUST raise `TypeError` with message: `"unsupported operand type: {type(other)}"`

**Key insight:** The test is `isinstance(x, Array)`, not "is this 0-d?". A 0-d array is still an array and follows array rules (step 1), not scalar rules (step 3).

### Implementation Path

Scalars are **conceptually** 0-d arrays for broadcasting purposes, but implementations SHOULD optimize:

```python
# Conceptual model:
scalar → 0-d array → broadcast to shape → element-wise op

# Actual implementation (optimized):
scalar → cast to dtype → use directly in loop (no allocation)
```

Templates generate the optimized path. The 0-d array model is for reasoning about semantics, not implementation.

**See also:** [broadcasting.md](broadcasting.md) §Scalar Promotion for how scalars broadcast to array shapes.

### Clarification: Two Separate Concepts

The term "0-d" appears in two contexts with **different meanings**:

| Context | Term | What It Means | Rules Applied |
|---------|------|---------------|---------------|
| **Type promotion** | 0-D Array | `Array` instance with `ndim=0` | Array rules (dtype must match) |
| **Broadcasting** | "conceptually 0-d" | Shape semantics for scalars | Scalar rules (cast to array dtype) |

**Key distinction:**

- Broadcasting asks: "What shape does this broadcast to?" — scalars are conceptually shape `()`.
- Type promotion asks: "Is this an `Array` instance?" — determines promotion rules.

A **language scalar** (`int`, `float`) is "conceptually 0-d" for broadcasting shape calculation, but follows **scalar promotion rules** for dtype.

A **0-D Array object** has shape `()` but follows **array rules** (no promotion, must match).

```python
# These are DIFFERENT:
5.0                          # Language scalar → scalar rules, conceptually 0-d for shape
Array(5.0, dtype='float64')  # 0-D Array → array rules, actually shape ()
```

---

## Array-to-Array: Exact Match Required

Binary operations between arrays require **identical dtypes**.

### Correct Usage

```python
a = Array([1.0], dtype='float32')
b = Array([2.0], dtype='float32')
a + b  # OK: both float32 → result is float32
```

### Error Case

```python
a = Array([1.0], dtype='float32')
b = Array([2.0], dtype='float64')
a + b  # ERROR: dtype mismatch
```

### Error Message

```
TypeError: cannot operate on arrays with different dtypes: float32 vs float64
  Hint: use a.astype('float64') + b or a + b.astype('float32')
```

### Rationale

1. **No hidden copies**: Widening requires allocation, should be explicit
2. **Predictable performance**: User knows exactly what's happening
3. **Matches BLAS**: BLAS has no mixed-precision operations
4. **Avoids NumPy surprises**: `int32 + float32 → float64` is confusing

---

## Explicit Casting: `astype()`

The only way to change array dtype is explicit casting.

### Signature

```python
def astype(
    self,
    dtype: str,
    *,
    nan: int | None = None,                      # Replace NaN with this value; None = error
    inf: int | Literal['saturate'] | None = None, # Replace inf; None = error
    overflow: Literal['saturate', 'wrap', 'error'] = 'saturate'
) -> Array:
    """Return copy of array cast to specified dtype."""
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `dtype` | `str` | required | Target dtype (e.g., `'float32'`) |
| `nan` | `int \| None` | `None` | Value to replace NaN; `None` = error on NaN |
| `inf` | `int \| 'saturate' \| None` | `None` | Value to replace inf; `'saturate'` = dtype max/min; `None` = error |
| `overflow` | `str` | `'saturate'` | Overflow behavior: `'saturate'`, `'wrap'`, or `'error'` |

### Semantics

- **Always copies**: No zero-copy dtype reinterpretation
- **Element-wise cast**: Each element converted individually
- **Lossy casts allowed**: User explicitly requested it
- **Special value handling**: NaN/inf checked before cast (unless parameters override)

### Examples

```python
a = Array([1.0, 2.0], dtype='float32')
b = a.astype('float64')       # Widen: float32 → float64
c = a.astype('int32')         # Truncate: 1.0 → 1, 2.0 → 2
d = a.astype('complex64')     # Extend: 1.0 → 1.0+0.0j
```

### Casting Table

| From | To | Behavior |
|------|-----|----------|
| float32 | float64 | Exact (widening) |
| float64 | float32 | Precision loss possible |
| float* | int* | Truncation toward zero (see NaN handling below) |
| int* | float* | Exact if representable |
| float* | complex* | Imaginary part = 0 |
| complex* | float* | ERROR (use `.real`) |
| complex64 | complex128 | Exact (widening) |

### NaN and Infinity Handling

When casting float → int, special values require explicit handling.

**Policy:** Error by default. Opt-in for specific behaviors.

```python
a = Array([1.0, float('nan'), float('inf')], dtype='float64')

# Default: error on special values
a.astype('int32')  # → ValueError: array contains NaN or infinity

# Opt-in: replace NaN/inf with specified values
a.astype('int32', nan=0, inf='saturate')  # → [1, 0, 2147483647]
```

| Value | Default | `nan=0, inf='saturate'` |
|-------|---------|-------------------------|
| `NaN` | ERROR | `0` |
| `+inf` | ERROR | `INT_MAX` |
| `-inf` | ERROR | `INT_MIN` |
| Normal float | Truncate | Truncate |

**Rationale:**

1. **NaN is almost always a bug**: Silent conversion hides upstream data problems
2. **Cross-language consistency**: Java, Rust, NumPy, Go all behave differently; error is the only portable choice
3. **Fail-fast**: Find the problem at cast time, not three hours later in results
4. **Opt-in escape**: When you genuinely expect NaN and know what you want

---

## Precision Loss Handling

When scalar-to-array cast loses precision, emit a warning.

### Floating-Point Precision Loss

This section covers **floating-point** scalar promotion. For **integer** overflow, see §Integer Scalar Overflow below.

| Category | Example | Behavior |
|----------|---------|----------|
| Exact | `float32_arr + 5` | Silent |
| Representable | `float32_arr + 0.5` | Silent |
| Overflow | `float32_arr + 1e40` | Warn, result is `inf` |
| Underflow | `float32_arr + 1e-50` | Warn, result may be `0` or subnormal |
| Precision | `float32_arr + 1.0000001` | Silent (precision loss expected) |

**Note:** Float overflow produces `inf` (a valid IEEE 754 value) and emits a warning. Integer overflow has no infinity equivalent and uses configurable modes (saturate/wrap/strict).

### Warning Format

```
UserWarning: scalar 1e+40 overflows float32 (result: inf)
```

### Suppressible

Warnings can be suppressed via language-appropriate mechanism:
- Python: `warnings.filterwarnings`
- Rust: Compile-time attribute
- Java: Logger level

### Integer Scalar Overflow

When a scalar exceeds the integer array's dtype range:

```python
a = Array([1], dtype='int8')  # int8 range: -128 to 127
a + 1000  # What happens?
```

**Policy:** Use the global overflow mode (default: `saturate`).

| Mode | Example | Result |
|------|---------|--------|
| `saturate` (default) | `int8_arr + 1000` | `127` (clamped to max) |
| `wrap` | `int8_arr + 1000` | `-24` (modular arithmetic) |
| `strict` | `int8_arr + 1000` | `OverflowError` |

**Why this differs from float overflow:**

- Float overflow produces `inf` (a valid float value), so we warn but proceed
- Integer overflow has no "infinity" equivalent—we must choose a behavior

**Recommendation:** Keep default `saturate`. Switch to `strict` for validation, `wrap` for NumPy compatibility or algorithms requiring modular arithmetic.

```python
# Examples with different overflow modes
a = Array([100], dtype='int8')

# Default: saturate
a + 50  # → [127]

# Explicit wrap
with overflow_mode('wrap'):
    a + 50  # → [-106]

# Explicit strict
with overflow_mode('strict'):
    a + 50  # → OverflowError: scalar 150 overflows int8 range [-128, 127]
```

---

## Dtype Lattice (Reference)

For explicit casting, this lattice defines valid conversions:

```
                    int8
                     ↓
        int16 ← ─ ─ ─ ─ ─ → uint8
          ↓                   ↓
        int32 ← ─ ─ ─ ─ ─ → uint16
          ↓                   ↓
        int64 ← ─ ─ ─ ─ ─ → uint32
          ↓                   ↓
       float32 ← ─ ─ ─ ─ ─  uint64
          ↓
       float64
          ↓
      complex64
          ↓
      complex128
```

Arrows indicate "safe" (lossless) direction. Casting against arrows may lose precision.

### Not a Promotion Hierarchy

This lattice is **only for `astype()` documentation**. It does NOT define automatic promotion. Arrays never auto-promote.

---

## Complex Number Handling

### Scalar Complex with Real Array

```python
a = Array([1.0, 2.0], dtype='float64')
a + (1 + 2j)  # ERROR: cannot cast complex to float64
```

Complex scalars cannot cast to real dtypes (would lose imaginary part).

### Real Scalar with Complex Array

```python
a = Array([1+0j, 2+0j], dtype='complex128')
a + 5.0  # OK: 5.0 → complex128(5.0 + 0.0j)
```

Real scalars can cast to complex (imaginary part = 0).

### Complex Array with Complex Array

```python
a = Array([1+0j], dtype='complex64')
b = Array([2+0j], dtype='complex128')
a + b  # ERROR: dtype mismatch (same rule as real arrays)
```

---

## Integer Considerations

### Integer Overflow

```python
a = Array([100], dtype='int8')  # int8 max = 127
a + 50  # Result: -106 (wraps) or 127 (saturates)?
```

**Policy:** Saturate by default. Configurable modes available.

| Mode | Behavior | Use Case |
|------|----------|----------|
| `saturate` (default) | Clamp to dtype min/max | Safe, preserves ordering |
| `wrap` | Two's complement modular | NumPy compat, crypto, checksums |
| `strict` | Error on overflow | Fail-fast validation |

```python
# Default: saturate
a = Array([100], dtype='int8')
a + 50  # → 127 (clamped to int8 max)

# Opt-in wrap for NumPy compatibility
with overflow_mode('wrap'):
    a + 50  # → -106 (two's complement)

# Opt-in strict for validation
with overflow_mode('strict'):
    a + 50  # → OverflowError
```

**Rationale:**

1. **Preserves monotonicity**: If `a > b` before, `saturate(a) >= saturate(b)` after
2. **Matches JAX**: Modern libraries moving away from silent wrapping
3. **Debuggability**: `255` is obviously clamped; `-1` from `uint8(256)` is mysterious
4. **Opt-in wrap**: Available when you genuinely need modular arithmetic

### Overflow Mode Scope

The `overflow_mode()` context manager controls overflow behavior.

**Scope:** Thread-local with global default.

```python
import polyarray

# Global default (process-wide)
polyarray.set_default_overflow('saturate')  # default

# Thread-local override via context manager
with polyarray.overflow_mode('wrap'):
    a + 50  # wrapping in this block only

# Back to default after context exits
a + 50  # saturating
```

**Affects:**
- Arithmetic operations (`+`, `-`, `*`)
- `astype()` conversions
- Scalar promotion

**Language implementations:**

| Language | Mechanism |
|----------|-----------|
| Python | Context manager, thread-local |
| Rust | Thread-local or parameter |
| Java | `ThreadLocal<OverflowMode>` |
| Go | Context parameter or global |

For languages without easy thread-locals (Go, C), pass overflow mode as explicit parameter or use process-global default.

**Thread safety clarification:**

The overflow mode is **looked up at operation call time**, not captured in the array. This means:

1. **Arrays are pure data** - no overflow state embedded (per memory-model-core.md)
2. **Mode is thread-local** - each thread has its own mode
3. **Passing arrays between threads** - the receiving thread's mode applies

```python
# Thread A: wrap mode
with overflow_mode('wrap'):
    a = Array([100], dtype='int8')
    send_to_queue(a)  # Just sending the array

# Thread B: saturate mode (default)
a = receive_from_queue()
a + 50  # Uses Thread B's saturate mode, not Thread A's wrap
```

This is correct because overflow mode affects the *operation*, not the *data*.

### Unsigned/Signed Conversion

```python
a = Array([-1], dtype='int64')
a.astype('uint64')  # → 0 (saturated) or 18446744073709551615 (wrapped)?
```

**Policy:** Saturate by default (same as overflow).

```python
# Default: saturate
Array([-1], dtype='int64').astype('uint64')  # → 0

# Opt-in wrap
Array([-1], dtype='int64').astype('uint64', overflow='wrap')  # → 18446744073709551615
```

### Integer Division

**SPECIAL CASE:** Division is an exception to the normal scalar promotion rules.

```python
a = Array([5], dtype='int32')
a / 2   # → float64(2.5) or int32(2)?
a // 2  # → int32(2)
```

**Policy:** `/` always returns float. `//` returns int (floor division).

**Why this is a special case:**

Normal scalar promotion says: "scalar casts to array's dtype, result is array's dtype."

But for `/` with integer arrays:
- Input: `int32_array / int_scalar`
- Expected by normal rules: result is `int32`
- Actual: result is `float64`

This is intentional. Integer division returning integers is a notorious source of bugs (e.g., `5 / 2 = 2` in C). We match NumPy/Python 3 semantics where `/` always yields floats.

| Operands | `/` Result | `//` Result |
|----------|------------|-------------|
| int / int | `float64` | same int dtype |
| int / float | `float64` | `float64` (floor) |
| float / any | same float dtype | same float dtype (floor) |

```python
Array([5], dtype='int32') / 2      # → Array([2.5], dtype='float64')
Array([5], dtype='int32') // 2     # → Array([2], dtype='int32')
Array([5.0], dtype='float32') / 2  # → Array([2.5], dtype='float32')
```

**Rationale:** Matches NumPy. Users expect `arr / 2` to give floats. The C behavior (`5 / 2 = 2`) is a footgun.

### Division Result Dtype (Primitive Field)

Division result dtype is specified via `dtype_override` primitive field in the method annotation:

```yaml
# spec/array.yml
div:
  description: "True division (always returns float)"
  result:
    kind: array
    dtype_override: float64  # Forces float64 for integer inputs
  # ... params

floordiv:
  description: "Floor division (preserves dtype)"
  result:
    kind: array
    dtype_from: self  # Uses input array's dtype
  # ... params
```

**Why a primitive, not a derivation:**

Per CLAUDE.md: "Derivations work from field values, never operation names." A derivation that checks `if operation == 'div'` violates this principle.

Instead, each division-like operation states its result dtype policy as a primitive field. Templates read `dtype_override` (if set) or fall back to `dtype_from`. No operation-name matching needed.

---

## Comparison Operations

Comparisons follow the **same type rules as arithmetic**:

| Operands | Behavior |
|----------|----------|
| `array <op> scalar` | Scalar casts to array's dtype, then compare |
| `array <op> array` | Dtypes must match exactly, or error |

```python
a = Array([1.0], dtype='float32')
b = Array([1.0], dtype='float64')

a == b      # ERROR: dtype mismatch (arrays must match)
a == 1.0    # OK: 1.0 cast to float32, then compare
a < 2       # OK: 2 cast to float32, then compare
```

**Result dtype:** Always `bool` (or language equivalent), regardless of input dtype.

**Mixed-dtype comparison is NOT allowed:**

```python
int32_array < float64_array  # ERROR: dtype mismatch
```

This differs from Python's semantics (`5 < 5.0` works), but matches our "arrays don't promote" principle. If you need to compare arrays of different dtypes, cast explicitly:

```python
int32_array.astype('float64') < float64_array  # OK
```

---

## Boolean Dtype

Boolean is a first-class dtype, but **non-numeric** and **quarantined** from arithmetic.

### Supported Operations

| Category | Operations | Allowed |
|----------|-----------|---------|
| Logical | `&`, `\|`, `^`, `~` | Yes |
| Comparison | `==`, `!=` | Yes |
| Reduction | `any()`, `all()`, `count_nonzero()` | Yes |
| Structural | `transpose`, `reshape`, `broadcast_to` | Yes |
| Arithmetic | `+`, `-`, `*`, `/` | **No** |
| Numeric reduction | `sum()`, `mean()`, `prod()` | **No** |

### No Implicit Promotion

Boolean does NOT promote to integer. This prevents the NumPy footgun:

```python
# NumPy (confusing)
np.array([True, True]) + np.array([1, 2])  # → [2, 3]

# Polyarray (explicit)
Array([True, True]) + Array([1, 2])  # ERROR: cannot mix bool and int
Array([True, True]).astype('int32') + Array([1, 2])  # → [2, 3]
```

### Counting Trues

Use explicit conversion or dedicated methods:

```python
a = Array([True, False, True])

# Wrong (errors)
a.sum()  # ERROR: sum() not defined for bool

# Right
a.count_nonzero()  # → 2
a.astype('int32').sum()  # → 2
```

### Cross-Language Representation

| Language | Bool Type | Storage |
|----------|-----------|---------|
| Python | `bool` | 1 byte (via numpy.bool_) |
| Java | `boolean` | 1 byte |
| Rust | `bool` | 1 byte |
| C | `uint8_t` | 1 byte, values 0 or 1 |
| Go | `bool` | 1 byte |

All implementations use 1-byte storage with values `0` (false) or `1` (true).

### Rationale

1. **Bool answers yes/no, not quantities**: `True + True = 2` is a category error
2. **Prevents silent bugs**: Accidental arithmetic on masks produces garbage
3. **Matches Array API Standard**: Bool is separate from numeric types
4. **Explicit is better**: `astype('int32')` makes intent clear

---

## Reduction Operations

Reductions (sum, prod, mean) may need wider accumulator:

```python
a = Array([1e30, 1e30, 1e30], dtype='float32')
a.sum()  # Accumulate in float32? float64?
```

**Policy:**
- Accumulator dtype = input dtype (by default)
- Optional `dtype` parameter for wider accumulator

```python
a.sum()                    # float32 accumulator
a.sum(dtype='float64')     # float64 accumulator, result cast back to float32
a.sum(dtype='float64', keepdtype=False)  # float64 result
```

This is a future extension—not required for initial implementation.

---

## Integration with Spec

### Schema Fields

```yaml
# In schema/types.yml (see DTypeConstraint enum)
dtype_constraint:
  type: enum
  values:
    - same        # Must match exactly
    - promotable  # Scalar promotion allowed
```

### Method Annotation

```yaml
# In spec/array.yml
add:
  params:
    - name: other
      kind: array_or_scalar  # Accepts Array or numeric scalar
      dtype_constraint: promotable
```

### `array_or_scalar` Kind

This is a **template concern**, not a runtime type. The schema declares intent; templates generate the dispatch:

```python
# Python template generates:
def add(self, other):
    if isinstance(other, (int, float, complex)):
        # scalar path
    elif isinstance(other, Array):
        # array path
    else:
        raise TypeError(f"unsupported operand type: {type(other)}")
```

```rust
// Rust template generates:
impl Array {
    fn add_scalar(&self, other: f64) -> Array { ... }
    fn add_array(&self, other: &Array) -> Array { ... }
}
// Or with enum:
enum ArrayOrScalar { Scalar(f64), Array(Array) }
```

The `kind: array_or_scalar` tells codegen to emit both paths. Runtime dispatch is language-specific.

### Derivations

| Field | Scope | Inputs | Output |
|-------|-------|--------|--------|
| `accepts_scalar` | PARAM | `kind` | `bool` |
| `needs_dtype_check` | METHOD | `params` | `bool` |
| `scalar_cast_expr` | METHOD | `params`, target | code string |

---

## Template Generation

### Python Example

```python
def add(self, other):
    if isinstance(other, (int, float, complex)):
        # Scalar promotion
        other_val = self._dtype.type(other)  # Cast to array dtype
        # ... loop with scalar
    elif isinstance(other, Array):
        if self._dtype != other._dtype:
            raise TypeError(
                f"cannot operate on arrays with different dtypes: "
                f"{self._dtype} vs {other._dtype}\n"
                f"  Hint: use a.astype('{other._dtype}') + b"
            )
        # ... loop with array
    else:
        raise TypeError(f"unsupported operand type: {type(other)}")
```

### Java Example

```java
public Array add(Array other) {
    if (this.dtype != other.dtype) {
        throw new IllegalArgumentException(
            "dtype mismatch: " + this.dtype + " vs " + other.dtype
        );
    }
    // ...
}

public Array add(double scalar) {
    // Scalar always casts to array dtype
    float val = (float) scalar;  // if this.dtype == float32
    // ...
}
```

---

## Comparison with Other Libraries

| Library | Scalar + Array | Array + Array |
|---------|---------------|---------------|
| **NumPy** | Scalar may widen array | Promotes to common type |
| **JAX** | Scalar casts to array | Error on mismatch |
| **PyTorch** | Scalar casts to array | Promotes to common type |
| **Polyarray** | Scalar casts to array | Error on mismatch |

Polyarray follows JAX's model: explicit, predictable, no surprises.

---

## Migration from NumPy

For users expecting NumPy behavior:

### NumPy Code

```python
a = np.array([1.0], dtype=np.float32)
b = np.array([2.0], dtype=np.float64)
c = a + b  # Silently promotes to float64
```

### Polyarray Equivalent

```python
a = Array([1.0], dtype='float32')
b = Array([2.0], dtype='float64')
c = a.astype('float64') + b  # Explicit promotion
# or
c = a + b.astype('float32')  # Explicit narrowing
```

### Documentation Note

Recommend adding to user-facing docs:
> Unlike NumPy, Polyarray requires explicit dtype conversion between arrays.
> This prevents hidden allocations and makes performance predictable.
> Use `.astype()` to convert when needed.

---

## Test Requirements

### Unit Tests

- Scalar promotion for each dtype
- Dtype mismatch error with helpful message
- `astype()` for all valid conversions
- Complex-to-real rejection
- Overflow/underflow warnings

### Property Tests

- `(a + s).dtype == a.dtype` for any scalar `s`
- `a.astype(d1).astype(d2).astype(d1)` element equality (round-trip lossy)
- Scalar cast matches language's native cast behavior

---

## Implementation Order

1. **Spec**: Add `array_or_scalar` kind to schema
2. **Derivations**: `accepts_scalar`, `needs_dtype_check`
3. **Templates**: Dtype check generation, scalar cast expressions
4. **`astype()`**: Implement for all dtype pairs
5. **Warnings**: Overflow/underflow detection
6. **Tests**: Full coverage
7. **Docs**: User-facing migration guide

---

## Error Handling

Use **language built-in exceptions** for type promotion errors. See [error-model.md](error-model.md) §Language-Specific Exception Types for the full mapping.

**Rationale:** Users catch built-in exceptions. Custom hierarchies add complexity without benefit for simple type/shape errors.

### Error Messages

Error messages SHOULD include:
1. What failed
2. Actual vs expected values
3. Hint for resolution

```python
# Good
TypeError: cannot operate on arrays with different dtypes: float32 vs float64
  Hint: use a.astype('float64') + b

# Bad
TypeError: dtype mismatch
```

---

## Resolved Decisions

The following questions have been researched and resolved. See `reports/` for detailed analysis.

| Question | Decision | Rationale |
|----------|----------|-----------|
| NaN → int | Error by default | Cross-language consistency; fail-fast |
| Overflow | Saturate by default | Preserves ordering; matches JAX |
| Boolean | Non-numeric dtype | Prevents `True + True = 2` footgun |
| Strings | Out of scope | BLAS has no string ops; use PyArrow |
| Endianness | Little-endian only | Zero users on big-endian; DLPack assumes LE |

---

## Explicitly Out of Scope

### String Dtypes

String arrays are **not supported**. Polyarray is a BLAS/LAPACK wrapper; BLAS has zero string operations.

**Memory model incompatibility:** Strings are variable-length. The fixed-stride model (`addr = base + i * stride`) assumes fixed element size. Supporting strings would require a complete memory model redesign.

**Recommendation:** Use PyArrow, Polars, or Pandas for string-heavy workloads. These can interop with Polyarray for numeric operations.

### Big-Endian

Polyarray assumes **little-endian** byte order. Big-endian is not supported.

**Rationale:**
- Zero credible use cases for array computing on big-endian in 2025
- DLPack (our interop format) assumes little-endian
- Supporting both would double testing burden for no users
- If you have big-endian data, byte-swap before passing to Polyarray

**If you're on IBM Z:** Convert to little-endian at the boundary. NumPy can do this: `arr.byteswap().view(arr.dtype.newbyteorder('<'))`

---

## References

### External
- [NumPy Type Promotion](https://numpy.org/doc/stable/reference/ufuncs.html#type-casting-rules) - What we're simplifying
- [JAX Type Promotion](https://jax.readthedocs.io/en/latest/type_promotion.html) - Our model
- [Array API Standard](https://data-apis.org/array-api/latest/) - Bool/numeric separation

### Internal Specs
- [memory-model-core.md](../memory-model/memory-model-core.md) - Supported dtypes
- [broadcasting.md](broadcasting.md) - Where promotion applies

### Research Reports
- [nan-to-int-conversion.md](../../reports/nan-to-int-conversion.md) - NaN handling research
- [unsigned-integer-casting.md](../../reports/unsigned-integer-casting.md) - Overflow policy research
- [boolean-dtype.md](../../reports/boolean-dtype.md) - Boolean semantics research
- [string-dtype.md](../../reports/string-dtype.md) - Why strings are out of scope
- [endianness.md](../../reports/endianness.md) - Why little-endian only
