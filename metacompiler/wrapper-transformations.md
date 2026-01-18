# Wrapper Signature Transformations

**Status:** Normative
**Version:** 1.0
**Date:** 2026-01-08

This document specifies how the metacompiler derives high-level wrapper signatures from low-level FFI signatures. It addresses critical transformation patterns and specifies how derivations produce semantic forms that stencils render.

--- 

## 1. Complex Return Type Conversion

### The Problem

C99 `_Complex` return-by-value has **platform-dependent ABI**:
- MSVC uses hidden pointer parameter for struct returns
- GCC/Clang use register pairs (XMM0 on x64)
- ARM64 returns in NEON registers
- No universal portable ABI

**CBLAS solution:** Functions that would return complex scalars instead use `void` return type and an `output_scalar` pointer parameter:

```c
// Would be: complex64 result = cdotu(n, x, incx, y, incy);
// Actually:
void cblas_cdotu_sub(
    const blasint n,
    const void *x, const blasint incx,
    const void *y, const blasint incy,
    void *ret  // <-- Output parameter, not return value
);
```

**Why this matters for wrappers:**

Users expect natural value returns in high-level languages:
```rust
// User expectation (GOOD):
let result: Complex<f32> = x.dot(&y);

// Not this (BAD):
let mut result = Complex::new(0.0, 0.0);
x.dot_into(&y, &mut result);
```

The wrapper layer must **transform** pointer-out into value-return.

--- 

### Detection Rule

A variant requires complex return transformation if **all** of the following hold:

1. **Complex dtype:** `dtype in (c64, c128)`
2. **Has output_scalar parameter:** A parameter with `role: output_scalar` exists
3. **Valid return type:** `return_type` is `void`, a status code type (`int`, `blasint`, `lapack_int`, etc.), or an enum type

This is computed as the derived field `needs_output_scalar_wrapper`. The variant remains `supported = true`; the transformation is applied during wrapper generation.

**Implementation:** See `derive_needs_output_scalar_wrapper` in `polyarray/derivations/variant.py`.

**Canonical reference:** The `output_scalar` role documentation in `annotation-fields.md`.

--- 

### Transformation Specification

#### FFI Signature (Low-Level)

```yaml
# annotations/cblas_level1.yml
cdotu_sub:
  c_name: cblas_cdotu_sub
  dtype: c64
  return_type: void
  params:
    n: {type: blasint, role: dimension}
    x: {type: complex64*, role: input_array}
    incx: {type: blasint, role: stride}
    y: {type: complex64*, role: input_array}
    incy: {type: blasint, role: stride}
    ret: {type: complex64*, role: output_scalar}
```

#### Wrapper Signature (High-Level)

The derived `wrapper_signature` field **excludes** `output_scalar` parameters and **changes return type** to the scalar type:

- Hidden roles (`dimension`, `stride`, `leading_dim`, `layout`, `output_scalar`) are excluded from exposed params
- If an `output_scalar` param exists, the wrapper return type is mapped from dtype (e.g., `c64` → `complex64`)
- Otherwise, the FFI return type is used as-is

**Example result:**
```yaml
wrapper_signature:
  return_type: complex64  # Changed from void
  params:
    - {name: x, type: complex64[], role: input_array}
    - {name: y, type: complex64[], role: input_array}
  # n, incx, incy, ret are hidden from wrapper
```

**Implementation:** See `derive_wrapper_signature` in `polyarray/derivations/variant.py`.

--- 

## Semantic Form Realization

### Overview

All wrapper transformations are realized through semantic forms. Derivations produce form trees; stencils render them. This section specifies how each transformation pattern maps to semantic forms.

### Transformation-to-Form Mapping

| Transformation | Form(s) Produced | Key Derivation | Description |
|----------------|------------------|----------------|-------------|
| Complex return | `allocate_form` + `invoke_form` + `yield_form` | `derive_complex_return_body` | Allocate buffer, call FFI, construct complex |
| Status checking | `error_form` | `derive_error_handling_form` | Wrap FFI call in error handling |
| Layout policy | `guard_form` | `derive_layout_guard_form` | Conditional check with copy/error branch |
| Aliasing check | `guard_form` | `derive_aliasing_guard_form` | Pointer range overlap check |
| Partial availability | `guard_form` | `derive_dtype_check_form` | Runtime dtype validation |

### Complex Return Body Form

The `complex_return_body` derivation produces a form tree with the following steps:

1. **Allocate buffer:** `allocate_form` for a 2-element array of the real component type (c64→f32, c128→f64)
2. **FFI call:** `invoke_form` targeting the FFI function, with `output_scalar` param receiving pointer to buffer
3. **Error handling:** If `return_is_status` is true, wrap FFI call in `error_form`
4. **Construct result:** `yield_form` that constructs complex from buffer elements

**Implementation:** See `derive_complex_return_body` in `polyarray/derivations/variant.py`.

**Example Form Tree (Rust):**

```yaml
sequence_form:
  kind: sequence_form
  forms:
    - kind: allocate_form
      name: ret
      dtype: f32
      shape: { kind: literal_form, value: 2, value_type: usize }
      initializer: zeros

    - kind: error_form
      strategy: result
      try_form:
        kind: invoke_form
        target: { kind: ffi_call, c_name: cblas_cdotu_sub, safety: unsafe }
        arguments: [...] 
      error_type: BlasError

    - kind: yield_form
      value:
        kind: invoke_form
        target: { kind: builtin, name: construct_complex }
        arguments:
          - kind: access_form
            base: { kind: ref_form, name: ret }
            accessor: { kind: index, index: 0 }
          - kind: access_form
            base: { kind: ref_form, name: ret }
            accessor: { kind: index, index: 1 }
      wrapper: "Complex::new"
```

### Error Handling Form

The `error_handling_form` derivation maps substrate error style to a form strategy. If `return_is_status` is false, no error handling is needed.

**Implementation:** See `derive_error_handling_form` in `polyarray/derivations/variant.py` (if implemented) or `complex_return_body` which embeds this logic.

**Strategy Values:**

| Strategy | Algol Rendering | Lisp Rendering |
|----------|-----------------|----------------|
| `result` | `if status != 0 { return Err(...) }` | `(when (not= status 0) (throw ...))` |
| `panic` | `assert!(status == 0)` | `(assert (= status 0))` |
| `try_catch` | `try { ... } catch { ... }` | `(try ... (catch ...))` |
| `option` | `if status != 0 { return None }` | `(when (not= status 0) nil)` |

### Layout Guard Form

The `layout_guard_form` derivation produces `guard_form` nodes for layout checking:

- **Inputs:** `layout_requirement`, `layout_arrays`, `layout_policy`
- **Condition:** `array.is_{requirement}()` method call
- **Strict policy:** Else branch raises error
- **Copy-on-demand policy:** Else branch checks `allow_copy`, then either copies or raises error

**Implementation:** See `derive_layout_guard_form` in `polyarray/derivations/variant.py` (if implemented).

--- 

## Language-Specific Rendering

### Overview

Language-specific rendering is now handled by stencils that render pre-computed semantic forms. Stencils have NO logic - they only format the form tree produced by derivations.

### Rust

**Stencil:** `paradigms/algol/stencils/allocate.stencil.j2`

```jinja2
{# Pure formatting - dtype lookup happens via overlay #}
{{ ctx.doc.text("let mut ") }}{{ ctx.doc.text(form.name) }}{{ ctx.doc.text(": [") }}
{{- ctx.overlay(form_kind="allocate_form", key="dtype." ~ form.dtype) -}}
{{ ctx.doc.text("; ") }}{{ ctx.render(form.shape) }}{{ ctx.doc.text("] = ") }}
{{- ctx.overlay(form_kind="allocate_form", key="initializer." ~ form.initializer) -}}
{{ ctx.doc.text(";") }}
```

**Overlay:** `languages/rust/overlays/allocate_form.yml`

```yaml
dtype:
  f32: "f32"
  f64: "f64"
initializer:
  zeros: "[0.0; 2]"
  uninit: "std::mem::MaybeUninit::uninit()"
```

**Rendered Output:**

```rust
let mut ret: [f32; 2] = [0.0; 2];
```

### Python

**Stencil:** `paradigms/algol/stencils/allocate.stencil.j2` (same stencil, different overlay)

**Overlay:** `languages/python/bindings/ctypes/overlays/allocate_form.yml`

```yaml
dtype:
  f32: "c_float"
  f64: "c_double"
initializer:
  zeros: "({{ dtype }} * {{ size }})()"
```

**Rendered Output:**

```python
ret = (c_float * 2)()
```

### Go

**Overlay:** `languages/go/overlays/allocate_form.yml`

```yaml
dtype:
  f32: "C.float"
  f64: "C.double"
initializer:
  zeros: "[{{ size }}]{{ dtype }}{}"
```

**Rendered Output:**

```go
var ret [2]C.float
```

### TypeScript (WASM)

**Overlay:** `languages/typescript/bindings/wasm/overlays/allocate_form.yml`

```yaml
allocate_pattern: "wasmModule._malloc({{ size }} * {{ dtype_size }})"
free_pattern: "wasmModule._free({{ ptr }})"
dtype_size:
  f32: 4
  f64: 8
```

**Rendered Output:**

```typescript
const retPtr = wasmModule._malloc(8);
try {
    // ... use retPtr ...
} finally {
    wasmModule._free(retPtr);
}
```

--- 

### Validation

The enrichment stage validates:

1. **If `output_scalar` role exists, `return_type` must be `void` OR a status code type** (`int`, `blasint`, `lapack_int`, `status_t`, `error_code_t`, or enum types)

2. **`output_scalar` type must match `dtype`** (e.g., `output_scalar` for a `c64` variant must have type `c64*`)

These checks prevent annotation errors from propagating to generation.

**Implementation:** See `derive_supported` in `polyarray/derivations/variant.py`.

--- 

### Status Code Return Pattern
**Relaxed Constraint:** The transformation logic allows the native FFI function to return an `int` or `enum` error code **in addition** to using an `output_scalar` pointer for the complex result.

#### Two Supported Patterns
**Pattern 1: Void Return (CBLAS standard)**
```c
void cblas_cdotu_sub(
    const blasint n,
    const void *x, const blasint incx,
    const void *y, const blasint incy,
    void *ret  // Output parameter
);
```

**Pattern 2: Status Code Return (BLAS-like libraries)**
```c
// Returns 0 on success, error code on failure
int blas_cdotu_sub(
    const blasint n,
    const void *x, const blasint incx,
    const void *y, const blasint incy,
    void *ret,  // Output parameter
    int *status  // Optional: additional error info
);
```

#### Detection and Handling

The derived field `return_is_status` determines if the return value is a status code:

- If no `output_scalar` param exists: `False` (not applicable)
- If `return_type == "void"`: `False` (no status to check)
- If `return_type` is a status type (`int`, `blasint`, `lapack_int`, etc.): `True`

**Implementation:** See `derive_return_is_status` in `polyarray/derivations/variant.py`.

#### Form-Based Status Handling

Status handling is now expressed through `error_form`:

**Form structure:**

```yaml
error_form:
  kind: error_form
  strategy: result  # Determined by substrate
  try_form:
    kind: invoke_form
    target: { kind: ffi_call, c_name: cblas_cdotu_sub, safety: unsafe }
    arguments: [...] 
  error_type: BlasError
```

**Algol stencil:** `paradigms/algol/stencils/error.stencil.j2`

```jinja2
{%- if form.strategy == "result" -%}
{{ ctx.doc.text("let __status = ") }}{{ ctx.render(form.try_form) }}{{ ctx.doc.text(";") }}{{ ctx.doc.line() }}
{{ ctx.doc.text("if __status != 0 {") }}{{ ctx.doc.line() }}
{{ ctx.doc.text("    return Err(") }}{{ ctx.doc.text(form.error_type) }}{{ ctx.doc.text("::from_code(__status));") }}{{ ctx.doc.line() }}
{{ ctx.doc.text("}") }}
{%- elif form.strategy == "panic" -%}
{{ ctx.doc.text("let __status = ") }}{{ ctx.render(form.try_form) }}{{ ctx.doc.text(";") }}{{ ctx.doc.line() }}
{{ ctx.doc.text("assert!(__status == 0, \" ") }}{{ ctx.doc.text(form.error_type) }}{{ ctx.doc.text(": {}\", __status);") }}
{%- elif form.strategy == "try_catch" -%}
{{ ctx.doc.text("try {") }}{{ ctx.doc.line() }}
{{ ctx.doc.text("    ") }}{{ ctx.render(form.try_form) }}{{ ctx.doc.line() }}
{{ ctx.doc.text("} catch (e) {") }}{{ ctx.doc.line() }}
{%- if form.catch_form %}{{ ctx.doc.text("    ") }}{{ ctx.render(form.catch_form) }}{{ ctx.doc.line() }}{%- endif -%}
{{ ctx.doc.text("}") }}
{%- endif -%}
```

#### Wrapper Signature Update
The `derive_wrapper_signature` function remains unchanged:
- Wrapper signature still transforms `output_scalar` into a value return
- Status codes are handled internally by the wrapper, not exposed to user
- User sees natural value return (or `Result`/error in languages with explicit error handling)

**Signature examples:**

```yaml
# FFI with void return
ffi_signature:
  return_type: void
  params: [..., {name: ret, type: complex64*, role: output_scalar}]

wrapper_signature:
  return_type: complex64  # Transforms output_scalar -> value return
  params: [...]  # ret excluded

# FFI with status return
ffi_signature:
  return_type: int  # Status code
  params: [..., {name: ret, type: complex64*, role: output_scalar}]

wrapper_signature:
  return_type: complex64  # Still transforms to value return
  params: [...]  # ret excluded, status handled internally
```

--- 

## 2. Per-Call-Site Layout Policy
### The Problem

BLAS operations have **layout requirements**:

| Operation | Requirement | Why |
|-----------|-------------|-----|
| Level 1 (vector) | Any stride | `incx` parameter allows arbitrary spacing |
| Level 2/3 (matrix) | Contiguous rows/columns | `lda` (leading dimension) only supports single stride |
| LAPACK drivers | Fortran-contiguous | Legacy column-major assumption |

A user might create a non-contiguous view:
```python
A = Array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
A_sliced = A[::2, ::2]  # Non-contiguous: [[1, 3], [7, 9]]
result = gemm(A_sliced, B)  # What happens?
```

**Two philosophies clash:**

1. **Thin wrapper philosophy:** Fail fast on unsupported input (error on non-contiguous)
2. **NumPy compatibility:** Silently copy to contiguous temp, preserving "it just works" behavior

**The solution:** Make this a **per-call-site choice**.

--- 

### Current Spec State

The `layout_policy` concept is mentioned in `facts.md` but not fully specified:

```yaml
# Suggested in facts.md (incomplete)
layout_policy:
  default_on_violation: error  # or: copy
  allow_implicit_copy: false   # Safety flag
```

**What's missing:**
- How to express per-call-site override
- Interaction with global/variant-level policy
- Safety implications and documentation requirements
- API shape across languages

--- 

### Specification
#### Three Levels of Policy

```yaml
# 1. Global default (language/binding config)
# languages/python/config.yml
layout_policy:
  default: strict  # error on non-contiguous
  allow_override: true  # Enable per-call allow_copy argument

# 2. Variant-level override (annotation)
# annotations/cblas_level2.yml
gemm:
  layout:
    requirement: c_contiguous  # or: f_contiguous, dense, any
    policy: strict  # Overrides global default for this operation

# 3. Per-call-site override (user code)
# User's code
result = a.gemm(b, allow_copy=True)  # Explicit opt-in to copying
```

**Precedence:** Per-call-site > Variant > Global

--- 

### Layout Policy Values
| Policy | Behavior | Performance | Predictability |
|--------|----------|-------------|----------------|
| `strict` | Raise/panic if layout requirement not met | Fast fail | Explicit, no surprises |
| `copy_on_demand` | Allocate temp, copy in, call BLAS, copy out if needed | O(N) hidden cost | Convenient, but hidden perf hit |
| `auto` | Like `copy_on_demand` but warns on first copy per operation | Same as copy | Alerts user to copying |

**Default recommendation:** `strict` for new projects, `copy_on_demand` for NumPy compatibility layer.

--- 

### Per-Call-Site API
#### Python (Keyword Argument)

```python
# Generated method signature
class Array:
    def gemm(
        self,
        other: "Array",
        *,
        allow_copy: bool = False,  # Per-call override
    ) -> "Array":
        # Check layout requirement
        if not self.is_c_contiguous():
            if allow_copy:
                self = self.copy(order='C')  # Explicit copy
            else:
                raise ValueError(
                    f"gemm requires C-contiguous arrays; "
                    f"got strides={self.strides}. "
                    f"Pass allow_copy=True to copy implicitly, or call .copy() explicitly."
                )

        # ... BLAS call with contiguous data ...
```

#### Layout Check as Semantic Form
Layout checking is now expressed through `guard_form`:

**Form structure:**

```yaml
guard_form:
  kind: guard_form
  condition:
    kind: invoke_form
    target: { kind: method_call, receiver: { kind: ref_form, name: self }, method: is_c_contiguous }
    arguments: []
  then_form: null  # Proceed with BLAS call
  else_form:
    kind: guard_form
    condition: { kind: ref_form, name: allow_copy }
    then_form:
      kind: bind_form
      name: self
      value:
        kind: invoke_form
        target: { kind: method_call, receiver: { kind: ref_form, name: self }, method: copy }
        arguments: []
    else_form:
      kind: invoke_form
      target: { kind: builtin, name: raise }
      arguments:
        - kind: literal_form
          value: "gemm requires C-contiguous arrays; pass allow_copy=True or call .copy()"
          value_type: str
```

**Stencil:** `paradigms/algol/stencils/guard.stencil.j2`

```jinja2
{%- if form.condition -%}
{{ ctx.doc.text("if ") }}
{%- if form.then_form is none -%}
{{ ctx.doc.text("!") }}{{ ctx.render(form.condition) }}
{%- else -%}
{{ ctx.render(form.condition) }}
{%- endif -%}
{{ ctx.doc.text(" {") }}{{ ctx.doc.line() }}
{%- if form.then_form %}{{ ctx.doc.indent(4) }}{{ ctx.render(form.then_form) }}{{ ctx.doc.dedent() }}{%- endif -%}
{%- if form.else_form %}{{ ctx.doc.indent(4) }}{{ ctx.render(form.else_form) }}{{ ctx.doc.dedent() }}{%- endif -%}
{{ ctx.doc.text("}") }}
{%- endif -%}
```

#### Rust (Method Variant)
Rust doesn't have keyword arguments. Use **explicit method variants**:

```rust
impl<T: BlasFloat> Array<T> {
    /// Strict version: panics on non-contiguous input
    pub fn gemm(&self, other: &Self) -> Array<T> {
        assert!(self.is_c_contiguous(), "gemm requires C-contiguous arrays");
        self.gemm_unchecked(other)
    }

    /// Copying version: makes temporary copy if needed
    pub fn gemm_copy(&self, other: &Self) -> Array<T> {
        let a = if self.is_c_contiguous() {
            Cow::Borrowed(self)
        } else {
            Cow::Owned(self.to_contiguous())
        };
        let b = if other.is_c_contiguous() {
            Cow::Borrowed(other)
        } else {
            Cow::Owned(other.to_contiguous())
        };
        a.gemm_unchecked(&b)
    }

    /// Unsafe version: caller guarantees contiguity
    pub unsafe fn gemm_unchecked(&self, other: &Self) -> Array<T> {
        // Direct BLAS call, no checks
    }
}
```

**Why three variants:**
- `gemm()`: Safe default, explicit about requirements
- `gemm_copy()`: Convenience, clear that copying may occur
- `gemm_unchecked()`: Performance escape hatch when caller knows input is valid

#### Go (Options Pattern)
```go
type GemmOptions struct {
    AllowCopy bool
}

func (a *Array[T]) Gemm(b *Array[T], opts ...GemmOptions) *Array[T] {
    opt := GemmOptions{AllowCopy: false}
    if len(opts) > 0 {
        opt = opts[0]
    }

    if !a.IsCContiguous() {
        if opt.AllowCopy {
            a = a.Copy()
        } else {
            panic("gemm requires C-contiguous arrays; pass GemmOptions{AllowCopy: true})")
        }
    }

    // BLAS call
}

// Usage
result := a.Gemm(b)  // Strict
result := a.Gemm(b, GemmOptions{AllowCopy: true})  // Copy on demand
```

#### TypeScript (Options Object)
```typescript
interface GemmOptions {
    allowCopy?: boolean;
}

class Array {
    gemm(other: Array, options: GemmOptions = {}): Array {
        const { allowCopy = false } = options;

        if (!this.isCContiguous()) {
            if (allowCopy) {
                const temp = this.copy();
                return temp.gemm(other);
            }
            else {
                throw new Error(
                    "gemm requires C-contiguous arrays; " +
                    "pass {allowCopy: true} or call .copy() explicitly"
                );
            }
        }

        // WASM call
    }
}

// Usage
const result = a.gemm(b);  // Strict
const result = a.gemm(b, {allowCopy: true});  // Copy on demand
```

#### Java (Builder Pattern)
```java
class Array {
    public Array gemm(Array other) {
        return gemmBuilder().allowCopy(false).execute(this, other);
    }

    public GemmBuilder gemmBuilder() {
        return new GemmBuilder();
    }

    static class GemmBuilder {
        private boolean allowCopy = false;

        public GemmBuilder allowCopy(boolean allow) {
            this.allowCopy = allow;
            return this;
        }

        public Array execute(Array a, Array b) {
            if (!a.isCContiguous()) {
                if (allowCopy) {
                    a = a.copy();
                } else {
                    throw new IllegalArgumentException(
                        "gemm requires C-contiguous arrays; " +
                        "use allowCopy(true) or call .copy() explicitly"
                    );
                }
            }

            // FFM call
        }
    }
}

// Usage
Array result = a.gemm(b);  // Strict
Array result = a.gemmBuilder().allowCopy(true).execute(a, b);  // Copy on demand
```

--- 

### Derived Field Extensions

**Variant-scope derived fields for layout policy:**

| Field | Rule |
|-------|------|
| `layout_requirement` | "c_contiguous" (Level 2/3), "f_contiguous" (LAPACK), "any" (Level 1 vectors), or None |
| `layout_arrays` | List of array param names needing layout checks |
| `layout_policy` | "strict", "copy_on_demand", or "auto" (hierarchical: variant > binding > language) |
| `needs_copy_support` | True if `layout_requirement != 'any'` |

**Implementation:** See `derive_layout_requirement`, `derive_layout_arrays`, `derive_layout_policy`, and `derive_needs_copy_support` in `polyarray/derivations/variant.py`.

--- 

### Error Messages
**Good error message** (what we generate):
```
ValueError: gemm requires C-contiguous arrays; got strides=(2, 6).
  Options:
  1. Call .copy() explicitly before gemm: result = a.copy().gemm(b)
  2. Pass allow_copy=True to copy implicitly: result = a.gemm(b, allow_copy=True)
  3. Ensure input is contiguous from creation: a = Array(..., order='C')
```

**Bad error message** (what to avoid):
```
RuntimeError: Invalid stride
```

--- 

### Safety Implications
**Why `allow_copy` defaults to `False`:**

1. **Performance transparency:** Users should know when O(N) allocations occur
2. **Memory safety:** Implicit copies can OOM on large arrays
3. **Debugging:** Hidden copies make profiling harder

**When to enable globally:**

```yaml
# For NumPy compatibility layer
# languages/python-numpy-compat/config.yml
layout_policy:
  default: copy_on_demand  # Match NumPy behavior
  warn_on_copy: true       # Log warning to stderr
```

**Warning format:**
```
PolyarrayPerformanceWarning: gemm created temporary copy of 1024x1024 array (8.4 MB).
  Consider calling .copy() explicitly or ensuring input is C-contiguous.
  Suppress this warning with: warnings.filterwarnings('ignore', category=PolyarrayPerformanceWarning)
```

--- 

### Documentation Requirements
Every generated method with layout requirements MUST document:

1. **Layout requirement:** What layout is needed
2. **Default behavior:** Error on non-compliant input
3. **Override mechanism:** How to opt into copying
4. **Performance implication:** O(N) copy if triggered

--- 

### Testing Strategy
**Tests must cover:**

1. **Compliant input:** Contiguous arrays, no copy triggered
2. **Non-compliant, strict mode:** Error raised with helpful message
3. **Non-compliant, copy mode:** Temporary copy created, result correct
4. **Numerical correctness:** `gemm(A.copy()) == gemm(A, allow_copy=True)`
5. **Memory tracking:** Verify temp buffer deallocated after call

**Test fixture example:**

```python
def test_layout_policy_strict():
    a = Array([[1, 2, 3], [4, 5, 6]])
    a_strided = a[:, ::2]  # Non-contiguous: [[1, 3], [4, 6]]

    with pytest.raises(ValueError, match="requires C-contiguous"):
        a_strided.gemm(a)

def test_layout_policy_copy():
    a = Array([[1, 2, 3], [4, 5, 6]])
    a_strided = a[:, ::2]

    result = a_strided.gemm(a, allow_copy=True)
    expected = a[:, ::2].copy().gemm(a)  # Manual copy

    assert np.array_equal(result, expected)

def test_layout_policy_no_leak():
    """Ensure temporary buffers are freed."""
    import psutil
    process = psutil.Process()

    a = Array(np.random.randn(1000, 1000))
    a_strided = a[::2, ::2]

    mem_before = process.memory_info().rss

    for _ in range(100):
        result = a_strided.gemm(a, allow_copy=True)

    mem_after = process.memory_info().rss
    mem_leaked = mem_after - mem_before

    # Allow some growth, but not 100 copies worth
    assert mem_leaked < 10 * a.nbytes, "Temporary buffers leaked"
```

---

## Summary

### Complex Return Transformation

**Detection:** `dtype in (c64, c128)` + `return_type in (void, int, status types, enums)` + has `output_scalar` param

**Supported Patterns:**
1. Void return + output_scalar (CBLAS standard)
2. Status code return + output_scalar (BLAS-like libraries with error codes)

**Transformation:**
- FFI Pattern 1: `void func(..., complex64* ret)`
- FFI Pattern 2: `int func(..., complex64* ret)` (returns status code)
- Wrapper: `complex64 func(...)` or `Result<complex64, Error> func(...)`

**Form Realization:**
- `allocate_form` - Buffer allocation
- `invoke_form` with `ffi_call` target - FFI call
- `error_form` - Status checking (when applicable)
- `yield_form` - Complex reconstruction and return

**Derived field:** `return_is_status: bool` indicates whether FFI returns a status code that must be checked

### Per-Call-Site Layout Policy

**Three levels:** Global (config) > Variant (annotation) > Call-site (user argument)

**Policies:** `strict` (error on mismatch), `copy_on_demand` (implicit copy), `auto` (copy with warning)

**Form Realization:**
- `guard_form` - Layout condition check
- Nested `guard_form` - allow_copy check
- `bind_form` - Copy operation
- `invoke_form` with `builtin raise` - Error raising

**API patterns:**
- Python: `allow_copy=True` keyword argument
- Rust: `gemm()` / `gemm_copy()` / `gemm_unchecked()` method variants
- Go: `GemmOptions{AllowCopy: true}` options struct
- TypeScript: `{allowCopy: true}` options object
- Java: Builder pattern with `allowCopy(true)`

**Default:** `strict` (fail fast, no surprises)

**Documentation:** Every method with layout requirements must document requirement, default behavior, override mechanism, and performance implications

### Aliasing Detection
**Algorithm:** Bounding box (O(1) pointer range comparison)

**Requirement:** MUST use conservative pointer range overlap detection. False positives are acceptable (unnecessary copies), false negatives are NOT acceptable (correctness bugs).

**Key properties:**
- O(1) complexity via pointer comparison only
- Conservative check may detect overlap when strides avoid it
- Wrapper MUST reject or copy when overlap detected

### Partial Availability Runtime Behavior
**Requirement:** When user calls method with unavailable dtype, wrapper MUST raise runtime error. No implicit dtype casting permitted.

**Error message MUST include:**
1. Which dtype was requested
2. Which dtypes ARE available
3. Actionable suggestion (explicit conversion)

**Enforcement:**
- **Static languages (Rust, Go, Zig):** Compile-time via type constraints/traits
- **Dynamic languages (Python, TypeScript, Java):** Runtime dtype check before BLAS call

**Rationale:** Explicit is safer than implicit. Different dtypes have different semantics (complex conjugation), performance characteristics (hidden O(N) copy), and correctness implications.

### Multi-Return Handling

**Design Principle:** Multi-return is expressed via semantic forms, NOT via `return_type`.

**Why not `return_type = "tuple"`:**
- The `ReturnType` enum contains only C-level types: `void`, `float`, `double`, `blasint`, `complex64`, etc.
- "tuple" is not a C type - it's a language-specific construct (Python tuple, Rust struct, Go multiple return)
- Using "tuple" would violate the separation between semantic representation and language-specific rendering

**Correct approach:**

1. **wrapper_signature.returns**: A list of return values, each with:
   - `kind`: "scalar" or "array"
   - `type`: The C-level type of this return value
   - `conditional`: Whether this return depends on an option parameter
   - `name`: Name hint for tuple destructuring

2. **wrapper_signature.return_type**:
   - For 0 returns: `"void"`
   - For 1 non-conditional return: The actual C type (e.g., `"float"`, `"complex64"`)
   - For N returns or conditional returns: `null` (NOT "tuple")

3. **yield_form**: Templates consult the `returns` list and use `yield_form` with `wrapper` field:
   ```yaml
   yield_form:
     value: { ... }  # Form producing the return value(s)
     wrapper: "tuple"  # Language-specific: "tuple" for Python, struct name for Rust, etc.
   ```

**Example - LAPACK eigenvalue decomposition:**

```yaml
# wrapper_signature.returns for sgeev with compute_vectors=True
returns:
  - kind: array
    type: float*
    conditional: false
    name: eigenvalues
  - kind: array
    type: float*
    conditional: true
    conditional_on: compute_left_vectors
    name: left_vectors
  - kind: array
    type: float*
    conditional: true
    conditional_on: compute_right_vectors
    name: right_vectors

# wrapper_signature.return_type is null (NOT "tuple")
return_type: null
```

**Template rendering:**
```jinja
{# Python template renders based on returns list #}
{% if wrapper_signature.returns | length > 1 %}
return ({{ wrapper_signature.returns | map(attribute='name') | join(', ') }})
{% else %}
return {{ wrapper_signature.returns[0].name }}
{% endif %}
```

**Key invariant:** `return_type` is always a C-level type or null. Templates never see `return_type = "tuple"`.

---

## Cross-References

- **Pipeline:** See `pipeline.md` - Where form realization fits in the generation pipeline
- **Stencils:** See `stencils.md` - How semantic forms are rendered
- **Derivation Registry:** See `derivation-registry.md` - Form-producing derivations
- **Substrates:** See `substrates.md` - Language-specific overlays for forms
- **Complex FFI conventions:** See `substrates.md`
- **output_scalar role:** See `annotation-fields.md`
- **wrapper_signature derivation:** See `derivation-registry.md` and `polyarray/derivations/variant.py`
- **Layout precondition facts:** See `facts.md`
- **Memory model contiguity:** See `memory-model-core.md`

--- 

**Status:** This document is now the normative specification for wrapper signature transformations. Implementations MUST conform to the rules defined here.