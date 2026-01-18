# Language Substrates

**Status:** Normative
**Version:** 0.9-candidate

This document defines what "idiomatic" means for each target language and how the substrate system captures language-specific conventions. This is the **single authoritative source** for language-specific patterns including type mappings, error handling, memory/ownership, naming conventions, and protocol rendering.

---

## What Is a Substrate?

A **Substrate** is the set of conventions, type mappings, and idioms that make generated code feel native to its language.

The same semantic operation renders differently across substrates:

| Semantic | Rust Substrate | Python Substrate | Go Substrate |
|----------|----------------|------------------|--------------|
| "Return error" | `Result<T, E>` | `raise Exception` | `return ..., err` |
| "Float array" | `&[f64]` | `np.ndarray` | `[]float64` |
| "Mutable self" | `&mut self` | `self` (implicit) | `*Array` |
| "Generic over dtype" | `<T: BlasFloat>` | runtime dispatch | `[T float64 \| float32]` |

---

## Substrate Components

### 1. Type Mappings

How abstract types become concrete language types.

```yaml
# Example: Rust substrate
dtypes:
  float32:
    ffi_type: f32
    array_type: "[f32]"
    scalar_type: f32
    ctype: c_float
  float64:
    ffi_type: f64
    array_type: "[f64]"
    scalar_type: f64
    ctype: c_double
  complex64:
    ffi_type: "[f32; 2]"
    array_type: "[Complex32]"
    scalar_type: Complex32
    ctype: "struct { float re, im; }"
```

### Complex Type FFI Conventions

Complex dtypes (`c64`, `c128`) require special FFI handling due to platform ABI variations.

**Memory Layout:** All substrates use interleaved `[real, imag]` representation for C ABI compatibility.

**Passing Modes:**

| Substrate | By-Value Safe | By-Pointer | Notes |
|-----------|---------------|------------|-------|
| Rust | No | Required | `num_complex` is memory-compatible but not ABI-compatible |
| Python | No (pre-3.14) | Required | ctypes lacks C99 complex until Python 3.14 |
| Go | Discouraged | Preferred | Alignment differences between Go and C complex |
| C | Platform-dependent | Always safe | MSVC uses struct, GCC/Clang use `_Complex` |
| Zig | No | Required | No native complex FFI support yet |
| TypeScript | N/A | Via TypedArray | WASM has no complex primitive |
| Java | N/A | Via MemorySegment | FFM uses structured access |

**CBLAS Convention:** Complex dot products (`cdotu`, `zdotu`, etc.) return results via `output_scalar` pointer parameter, not return value. This is portable across all platforms. See the `output_scalar` role in annotation-fields.md.

### BLAS Integer Type (`blasint`) Mappings

BLAS libraries use an integer type for array dimensions, strides, and leading dimensions. This type varies between LP64 (32-bit) and ILP64 (64-bit) builds. **Incorrect integer width causes silent data corruption** - this is a critical FFI correctness issue.

**The `integer_model` determines `blasint` mapping:**

```yaml
# LP64 builds (default, 32-bit blasint)
blasint:
  c: int
  rust: c_int
  python: c_int
  go: C.int
  java: ValueLayout.JAVA_INT
  typescript: number  # WASM is 32-bit
  zig: c_int

# ILP64 builds (64-bit blasint)
blasint:
  c: long long
  rust: c_longlong
  python: c_longlong
  go: C.longlong
  java: ValueLayout.JAVA_LONG
  typescript: bigint  # Only if binding supports ILP64 (rare for WASM)
  zig: c_longlong
```

**Runtime index type:** Runtime algorithms operate on `int` (int64). Arrays store shape, strides, and offsets in this runtime index type, and conversions to native indexing sizes or `blasint` happen only at hard boundaries (allocation, indexing, BLAS calls) via checked helpers.

**Substrate configuration pattern:**

Each substrate's type mappings MUST include `blasint` with a conditional based on `@target.backend.integer_model`:

```yaml
# In languages/{lang}/config.yml
dtypes:
  # ... float types ...

  # blasint depends on backend integer model
  blasint:
    lp64: { ffi: c_int, scalar: i32 }
    ilp64: { ffi: c_longlong, scalar: i64 }
```

**Template usage:**

```jinja2
{# Get correct blasint type for this target #}
{% set blasint_ffi = config.dtypes.blasint[target.backend.integer_model].ffi %}

fn cblas_sdot(n: {{ blasint_ffi }}, x: *const f32, incx: {{ blasint_ffi }}, ...) -> f32;
```

**Validation requirements:**

1. **Mandatory field:** Every backend MUST declare `integer_model`. Missing = generation error.
2. **Platform compatibility:** WASM platform with `ilp64` backend = generation error (32-bit pointers cannot address ILP64-sized arrays).
3. **Consistent propagation:** All parameters with `type: blasint` in annotations MUST use the resolved type, never hardcoded `int`.

See `entities.md` (Backend entity, Integer Model section) for detection mechanisms and backend configuration.

### 2. Naming Conventions

How identifiers are formatted.

| Convention | Example | Languages |
|------------|---------|-----------|
| `snake_case` | `compute_dot_product` | Rust, Python, C |
| `camelCase` | `computeDotProduct` | Java, TypeScript, Go (local) |
| `PascalCase` | `ComputeDotProduct` | Go (exported), C# |
| `SCREAMING_CASE` | `COMPUTE_DOT_PRODUCT` | Constants everywhere |

```yaml
# Example: Go substrate
naming:
  functions: PascalCase      # Exported
  methods: PascalCase        # Exported
  local_vars: camelCase
  constants: PascalCase
  types: PascalCase
```

### 3. Error Handling

How errors are reported.

| Pattern | Languages | Generated Code |
|---------|-----------|----------------|
| Exceptions | Python, Java, TypeScript | `raise ValueError(...)` |
| Result types | Rust | `Result<T, BlasError>` |
| Error returns | Go, C | `return nil, err` |
| Panics | Rust (for invariants) | `panic!("...")` |

**Semantic-to-rendering mapping (must be provided by each substrate):**

| Error category | Required substrate template keys |
|----------------|----------------------------------|
| Precondition | `errors.precondition` / `errors.precondition_failed` |
| Creation | `errors.creation_failed` |
| Execution | `errors.execution_failed`, plus mappings for LAPACK `info_meanings` kinds |
| Destruction | `errors.destruction_failed` (even if it swallows errors) |

```yaml
# Example: Python substrate
errors:
  precondition_failed: "raise ValueError({message})"
  bounds_error: "raise IndexError({message})"
  type_error: "raise TypeError({message})"
  runtime_error: "raise RuntimeError({message})"
```

### 4. Memory Patterns

How memory is managed.

| Pattern | Languages | Implications |
|---------|-----------|--------------|
| Ownership | Rust | Move semantics, borrowing |
| GC | Python, Go, Java, TypeScript | Reference counting or tracing |
| Manual | C | Explicit alloc/free |
| Arena | Java (Panama) | Scoped lifetime |

```yaml
# Example: Rust substrate
memory:
  pattern: ownership
  array_storage: "Vec<T>"
  shared_storage: "Arc<Vec<T>>"
  view_lifetime: "'a"
  borrow_mut: "&mut"
```

### 5. Generics Strategy

How dtype polymorphism is achieved.

| Strategy | Languages | How |
|----------|-----------|-----|
| Monomorphization | Rust | `<T: BlasFloat>` compiles to separate functions |
| Type erasure | Java | Generics erased at runtime |
| Runtime dispatch | Python, Go (pre-1.18) | `if dtype == float32` |
| Go generics | Go 1.18+ | `[T float64 \| float32]` with runtime dispatch |

```yaml
# Example: Rust substrate
generics:
  strategy: monomorphization
  type_param: "T"
  constraint: "BlasFloat"
  dtype_enum: "Dtype"
  match_dtype: "match T::DTYPE { ... }"
```

### 6. Partial Availability in Generic Languages

When a method has `availability.status: partial` (some variants available, others not), statically-typed generic languages face a fundamental conflict: **traits must be fully implemented for all adopting types**.

Consider a BLAS `dot` method:
- Backend provides: `sdot` (f32), `ddot` (f64)
- Backend missing: `cdot` (c64), `zdot` (c128)
- Method availability: `partial` (2 of 4 variants available)

**The Problem:**

```rust
// This trait definition is invalid if backend lacks complex variants
trait Blas {
    fn dot(&self, other: &Self) -> Self;
}

// ERROR: Cannot implement for Complex64 if backend lacks cdot
impl Blas for Complex64 {
    fn dot(&self, other: &Self) -> Self {
        // No symbol to call!
    }
}
```

**Substrate Declaration:**

Each substrate MUST declare its `partial_availability_strategy` to specify how templates handle partial availability:

```yaml
# Example: Rust substrate
generics:
  strategy: monomorphization
  partial_availability_strategy: trait_splitting  # or conditional_compilation or runtime_guard
```

**Strategy 1: Trait Splitting**

Separate traits per dtype group. Only implement traits for available types.

```rust
// Generated traits (only for available variants)
pub trait BlasF32 {
    fn dot(&self, other: &Self) -> f32;
}

pub trait BlasF64 {
    fn dot(&self, other: &Self) -> f64;
}

// No BlasC64 or BlasC128 traits generated - backend lacks symbols

impl BlasF32 for ArrayF32 { /* uses sdot */ }
impl BlasF64 for ArrayF64 { /* uses ddot */ }
```

**Pros:** Type-safe, compile-time errors prevent calling unavailable methods
**Cons:** Breaks unified generic code expecting single `Blas` trait
**Use when:** Partial availability is common, users expect per-dtype APIs

**Strategy 2: Conditional Compilation**

Use `#[cfg]` to exclude unavailable implementations from compilation.

```rust
pub trait Blas {
    fn dot(&self, other: &Self) -> Self;
}

impl Blas for f32 { /* uses sdot */ }
impl Blas for f64 { /* uses ddot */ }

#[cfg(feature = "complex")]  // Only if backend provides complex variants
impl Blas for Complex64 { /* uses cdot */ }

#[cfg(feature = "complex")]
impl Blas for Complex128 { /* uses zdot */ }
```

**Pros:** Single trait, compile-time exclusion, no runtime cost
**Cons:** Requires feature flags, users must know which features enable which dtypes
**Use when:** Partial availability is rare, controlled by explicit opt-in

**Strategy 3: Runtime Guard**

Implement all methods but panic/error at runtime for unavailable variants.

```rust
pub trait Blas {
    fn dot(&self, other: &Self) -> Self;
}

impl Blas for Complex64 {
    fn dot(&self, other: &Self) -> Self {
        unimplemented!("Complex64::dot not available (backend lacks cdot symbol)")
    }
}
```

**Pros:** Unified trait, simple codegen
**Cons:** Runtime errors instead of compile-time safety, violates Rust idioms
**Use when:** Compatibility with dynamic languages required, or availability is truly unknowable at compile time

**Language-Specific Defaults:**

| Language | Default Strategy | Rationale |
|----------|------------------|-----------|
| Rust | `trait_splitting` | Compile-time safety is idiomatic |
| Java | `runtime_guard` | Type erasure prevents compile-time exclusion |
| Go | `runtime_guard` | Generics still require runtime dispatch |
| Python | `runtime_guard` | Dynamic typing expects runtime errors |
| TypeScript | `runtime_guard` | Generics are compile-time only |
| C | N/A | No generics, separate functions per dtype |

**Template Contract:**

Templates rendering generic methods MUST:
1. Check `method.availability.status`
2. If `partial`, consult `substrate.generics.partial_availability_strategy`
3. Render according to the chosen strategy:
   - `trait_splitting`: Only generate traits/impls for `method.availability.available_variants`
   - `conditional_compilation`: Generate all traits/impls, wrap unavailable ones in `#[cfg(...)]`
   - `runtime_guard`: Generate all traits/impls, insert `unimplemented!()` or equivalent for unavailable variants

**Example Template Logic:**

```jinja2
{% if method.availability.status == "partial" %}
  {% set strategy = config.generics.partial_availability_strategy %}

  {% if strategy == "trait_splitting" %}
    {# Only generate traits for available variants #}
    {% for variant in method.availability.available_variants %}
      {{ render_trait_for_variant(variant) }}
    {% endfor %}

  {% elif strategy == "conditional_compilation" %}
    {# Generate all, but wrap unavailable in #[cfg] #}
    {{ render_trait(method) }}
    {% for variant in method.variants %}
      {% if variant in method.availability.available_variants %}
        {{ render_impl(variant) }}
      {% else %}
        #[cfg(feature = "{{ variant.dtype }}")]
        {{ render_impl(variant) }}
      {% endif %}
    {% endfor %}

  {% elif strategy == "runtime_guard" %}
    {# Generate all, insert guards for unavailable #}
    {{ render_trait(method) }}
    {% for variant in method.variants %}
      {% if variant in method.availability.available_variants %}
        {{ render_impl(variant) }}
      {% else %}
        {{ render_guard_impl(variant, "not available in this backend") }}
      {% endif %}
    {% endfor %}
  {% endif %}
{% endif %}
```

**Validation:**

The pipeline MUST validate that:
1. Every substrate with `generics.strategy` set declares `partial_availability_strategy`
2. The declared strategy is one of: `trait_splitting`, `conditional_compilation`, `runtime_guard`
3. Templates for that substrate implement the declared strategy correctly

---

## Paradigm Relationship

Substrates exist within the paradigm layer. Each language belongs to exactly one paradigm; each substrate implements that paradigm's conventions for a specific binding.

### Language-to-Paradigm Mapping

| Language | Paradigm | Substrates |
|----------|----------|------------|
| Python | algol | ctypes, cffi, pyo3 |
| Rust | algol | unsafe_ffi |
| Go | algol | cgo |
| C | algol | (native) |
| Java | algol | panama |
| TypeScript | algol | wasm |
| Clojure | lisp | cffi |
| Scheme | lisp | cffi |
| Zig | algol | c_ffi |

### Data Flow Through Paradigm Layer

1. **Derivations** query substrate properties via `@target.config.*` (substrate config is loaded into target.config) and produce paradigm-neutral semantic forms
2. **Form Lowering** (Stage 4.5) transforms generic forms to paradigm-specific forms based on `@target.paradigm`
3. **Stencils** render forms using paradigm templates with substrate overlays for language-specific values

### Paradigm vs Substrate Responsibilities

| Aspect | Paradigm Provides | Substrate Provides |
|--------|-------------------|-------------------|
| Syntactic structure | Statement vs expression, block delimiters | Specific keywords (`let`, `:=`, etc.) |
| Return semantics | Whether `return` keyword exists | How to format return statement |
| Binding syntax | Whether bindings use statements or `let` | Specific binding keyword/separator |
| Error handling pattern | Exception vs Result vs error return | Specific type names, throwing syntax |
| FFI conventions | N/A | Type mappings, calling conventions |

### Example: Same Semantic Form, Different Renderings

A `bind_form` with `name: "n"` and `value: invoke_form(len, x)` renders as:

| Language | Paradigm | Substrate Overlay | Output |
|----------|----------|-------------------|--------|
| Python | algol | `keyword: ""`, `separator: " = "` | `n = len(x)` |
| Rust | algol | `keyword: "let"`, `separator: " = "` | `let n = len(x);` |
| Go | algol | `keyword: ""`, `separator: " := "` | `n := len(x)` |
| Clojure | lisp | (via `let_form` lowering) | `[n (count x)]` |

**Key insight:** Both Python/ctypes and Python/pyo3 use the same `algol` paradigm stencils but have different substrate overlays providing different FFI types and error handling patterns.

### Substrate Configuration for Paradigms

Language configuration MUST declare its paradigm:

```yaml
# languages/python/config.yml
language: python
paradigm: algol  # Required - determines which stencils are used

# ... rest of substrate config ...
```

```yaml
# languages/clojure/config.yml
language: clojure
paradigm: lisp  # Required - determines which stencils are used

# ... rest of substrate config ...
```

**Validation:** During loading, if a language config lacks a `paradigm` field, generation MUST fail with:
```
Language 'X' missing required 'paradigm' field.
Valid paradigms: algol, lisp, stack
```

**Cross-reference:** See `stencils.md` for paradigm definitions and stencil rendering. See `pipeline.md` for Form Lowering stage.

---

## Substrate Definitions

### Rust Substrate

```yaml
name: rust
family: systems

dtypes:
  float32: { ffi: f32, array: "[f32]", scalar: f32 }
  float64: { ffi: f64, array: "[f64]", scalar: f64 }
  complex64: { ffi: "[f32; 2]", array: "[Complex32]", scalar: Complex32 }
  complex128: { ffi: "[f64; 2]", array: "[Complex64]", scalar: Complex64 }
  int32: { ffi: i32, array: "[i32]", scalar: i32 }
  size_t: { ffi: usize, array: "[usize]", scalar: usize }

naming:
  functions: snake_case
  methods: snake_case
  types: PascalCase
  constants: SCREAMING_CASE
  modules: snake_case

errors:
  style: result_type
  precondition: 'assert!({condition}, "{message}")'
  error_type: BlasError
  result_type: "Result<{T}, BlasError>"

memory:
  pattern: ownership
  storage: "Vec<T>"
  view: "&[T]"
  mutable_view: "&mut [T]"

generics:
  strategy: monomorphization
  trait_bound: "T: BlasFloat"
  partial_availability_strategy: trait_splitting

idioms:
  self_ref: "&self"
  self_mut: "&mut self"
  return_self: "&mut Self"
  method_chain: true
  unsafe_block: "unsafe { ... }"
```

#### Rust Protocol Rendering

**Ownership enforces lifecycle** - Rust's ownership system is the state machine. No runtime tracking needed.

| Protocol Phase | Rust Rendering |
|----------------|----------------|
| `Create` | Constructor returning `Result<Self, Error>` |
| `Use` | `&self` method |
| `Configure` | `&mut self` method (borrow checker enforces no concurrent reads) |
| `Consume` | `Drop` trait implementation |

**Key patterns:**

- **Drop trait** for `Consume` phases - cleanup runs exactly once when value goes out of scope
- **Result<T, E>** for fallible `Create` phases - caller must handle or propagate
- **Configure → `&mut self`**: The borrow checker ensures no concurrent reads while mutating handle state
- **PhantomData** usage:
  - Rare: only when different methods per state (typestate pattern)
  - Needed as `PhantomData<&'a T>` when wrapper is a view over data with lifetime tied to another object
- **thread_safety → Send/Sync**: Handle's `thread_safety` annotation maps to trait implementations:
  - `creation: single_threaded` → `!Send + !Sync` or single-threaded construction requirement
  - `usage: safe` → may allow `Send` while still `!Sync` if backend isn't reentrant

**Example: RAII wrapper**

```rust
pub struct FftPlan {
    handle: fftw_plan,
}

impl FftPlan {
    pub fn new(n: usize) -> Result<Self, Error> {
        let h = unsafe { fftw_plan_dft_1d(n, ...) };
        if h.is_null() { return Err(Error::CreationFailed); }
        Ok(Self { handle: h })
    }

    pub fn execute(&self, input: &[Complex], output: &mut [Complex]) {
        unsafe { fftw_execute_dft(self.handle, input.as_ptr(), output.as_mut_ptr()) }
    }
}

impl Drop for FftPlan {
    fn drop(&mut self) {
        unsafe { fftw_destroy_plan(self.handle); }
    }
}
```

#### Rust Error Handling

| Error Category | Rust Pattern |
|----------------|--------------|
| Precondition | `panic!` or `debug_assert!` - programmer error |
| Creation | `Result<T, CreationError>` - caller handles |
| Execution | `Result<T, ExecutionError>` - caller handles |
| Destruction | Drop cannot return Result; log and continue |

**Destruction error handling:** Since `Drop` cannot return `Result`, fallible destroy requires both:
- `Drop` implementation that swallows errors (logs warning)
- Explicit `destroy_checked(&mut self) -> Result<(), Error>` for callers who need shutdown error handling

**Generated error types:**

```rust
#[derive(Debug, thiserror::Error)]
pub enum PolyError {
    #[error("Precondition failed: {0}")]
    Precondition(String),

    #[error("Creation failed: {0}")]
    Creation(#[from] CreationError),

    #[error("Operation failed: {0}")]
    Operation(#[from] OperationError),
}

#[derive(Debug, thiserror::Error)]
pub enum OperationError {
    #[error("Matrix is singular at row {row}")]
    SingularMatrix { row: i32 },

    #[error("Invalid argument {arg}")]
    InvalidArgument { arg: i32 },
}
```

### Python Substrate

```yaml
name: python
family: dynamic

dtypes:
  float32: { ffi: "c_float", array: "np.float32", scalar: float }
  float64: { ffi: "c_double", array: "np.float64", scalar: float }
  complex64: { ffi: "c_float * 2", array: "np.complex64", scalar: complex }
  complex128: { ffi: "c_double * 2", array: "np.complex128", scalar: complex }
  int32: { ffi: "c_int", array: "np.int32", scalar: int }
  size_t: { ffi: "c_size_t", array: "np.uintp", scalar: int }

naming:
  functions: snake_case
  methods: snake_case
  classes: PascalCase
  constants: SCREAMING_CASE
  modules: snake_case

errors:
  style: exceptions
  precondition: 'raise ValueError("{message}")'
  bounds: 'raise IndexError("{message}")'
  type: 'raise TypeError("{message}")'

memory:
  pattern: gc
  storage: "numpy.ndarray"
  view: "memoryview or buffer"

generics:
  strategy: runtime_dispatch
  dispatch_pattern: "if self.dtype == ..."
  partial_availability_strategy: runtime_guard

idioms:
  self_ref: "self"
  self_mut: "self"
  return_self: "self"
  method_chain: true
  docstring: '"""..."""'
  type_hints: true
```

#### Type Stubs (.pyi)

For extension modules (PyO3/C), generate `.pyi` stub files alongside the compiled extension:

```
polyarray/
├── _core.cpython-311-x86_64-linux-gnu.so  # Compiled extension
├── _core.pyi                               # Type stubs for IDE
└── __init__.py                            # Re-exports
```

Stub files provide:
- IDE autocompletion and intellisense
- Static type checking with mypy/pyright
- Better accessibility (screen readers can parse signatures)

For pure Python (`ctypes` binding), inline type hints are sufficient.

#### Buffer Protocol (PEP 3118)

Generated Array types SHOULD implement `__buffer__` (PEP 3118) for zero-copy interop:

```python
class Array:
    def __buffer__(self, flags: int) -> memoryview:
        """Export array data via buffer protocol."""
        return memoryview(self._data)
```

This enables:
- Zero-copy to NumPy: `np.asarray(arr)`
- Zero-copy to PyTorch: `torch.as_tensor(arr)`
- Standard library compatibility: `struct.unpack_from(fmt, arr)`

Without buffer protocol, users must copy data, negating BLAS performance benefits.

**CRITICAL: Buffer Ownership**

If `Array` exports a buffer via `__buffer__`, NumPy/PyTorch creates a view. If the Python GC collects the `Array` object while the view exists, the underlying memory is freed → **segfault**.

The `Py_buffer.obj` field MUST hold a reference to the exporting object:

```python
# In C extension or PyO3
def __buffer__(self, view: Py_buffer, flags: int) -> int:
    # ... fill in view fields ...
    view.obj = self  # CRITICAL: prevents GC while view exists
    Py_INCREF(self)  # Keep self alive
    return 0
```

For ctypes-based bindings, use `ctypes.pythonapi.PyBuffer_FillInfo` which handles this correctly.

For PyO3, the `#[pyo3(get)]` on buffer-backed fields handles this automatically via `PyBuffer<T>`.

**Test for this:** Create array, export buffer, delete original array, access buffer. Must not segfault.

**Views of views:** If `Array` is itself a view (slice) of another `Array`, the buffer export must keep the *root owner* alive, not just the immediate view:

```python
# Dangerous pattern
root = Array([1, 2, 3, 4])
view = root[::2]           # view references root's memory
buffer = np.asarray(view)  # buffer.base should keep root alive
del root                   # If only view is kept alive, root's memory freed
del view                   # Now buffer is dangling
buffer[0]                  # SEGFAULT
```

**Solution:** Views must store a reference to their root owner, and `__buffer__` must export that root:

```python
class Array:
    def __init__(self, data, _root_owner=None):
        self._data = data
        self._root_owner = _root_owner or self  # Track root

    def __getitem__(self, key):
        # Create view that references same root
        return Array(self._data[key], _root_owner=self._root_owner)

    def __buffer__(self, view: Py_buffer, flags: int) -> int:
        view.obj = self._root_owner  # Keep ROOT alive, not self
        # ...
```

For PyO3, use `PyBuffer::new_with_owner(py, data, root_owner)` to specify the owner explicitly.

#### Python Protocol Rendering

**GC doesn't guarantee Drop timing** - Python needs explicit lifecycle tracking.

| Protocol Phase | Python Rendering |
|----------------|------------------|
| `Create` | `__init__` raising exception on failure |
| `Use` | Method checking `_destroyed` flag |
| `Configure` | Method checking `_destroyed` flag |
| `Consume` | Explicit `destroy()` method + `__del__` fallback |

**Key patterns:**

- **`_destroyed` flag** - tracks whether handle has been consumed
- **`weakref.finalize`** (preferred) for cleanup - more robust than `__del__`:
  - Survives reference cycles
  - Handles interpreter shutdown edge cases
  - Should be the generator default
- **`__del__`** acceptable for simple cases but less robust
- **Context manager** (`__enter__`/`__exit__`) for scoped usage
- **RuntimeError** on use-after-destroy

**Thread safety note:** The `_destroyed` flag is not thread-safe by default. If thread-safe destruction is required, use `threading.Lock` around the flag check. This is caller responsibility, not generated default.

**Example: RAII-style wrapper**

```python
import weakref

class FftPlan:
    def __init__(self, n):
        self._handle = fftw_plan_dft_1d(n, ...)
        if self._handle is None:
            raise RuntimeError("Plan creation failed")
        self._destroyed = False
        # Register destructor with weakref.finalize (preferred)
        self._destructor = weakref.finalize(self, _destroy_plan, self._handle)

    def execute(self, input, output):
        if self._destroyed:
            raise RuntimeError("Plan already destroyed")
        fftw_execute_dft(self._handle, input, output)

    def destroy(self):
        if not self._destroyed:
            fftw_destroy_plan(self._handle)
            self._destroyed = True
            self._destructor.detach()  # Prevent double-free

    def __del__(self):
        # Fallback if destroy() not called; weakref.finalize preferred
        self.destroy()

    def __enter__(self):
        return self

    def __exit__(self, *args):
        self.destroy()

def _destroy_plan(handle):
    """Free-standing destructor for weakref.finalize."""
    fftw_destroy_plan(handle)
```

#### Python Error Handling

| Error Category | Python Pattern |
|----------------|----------------|
| Precondition | `ValueError` / `TypeError` - standard exceptions |
| Creation | `RuntimeError` with message |
| Execution | `LinAlgError` or domain-specific exception |
| Destruction | Log warning, don't raise (in `__del__`) |

**Exception hierarchy:**

```python
class PolyArrayError(Exception):
    """Base class for all polyarray errors."""
    pass

class PreconditionError(PolyArrayError, ValueError):
    """Contract violation by caller."""
    pass

class LinAlgError(PolyArrayError):
    """Linear algebra operation failed."""
    def __init__(self, message, info=None, operation=None):
        super().__init__(message)
        self.info = info
        self.operation = operation

class SingularMatrixError(LinAlgError):
    """Matrix is singular."""
    pass

class ConvergenceError(LinAlgError):
    """Iterative method failed to converge."""
    pass
```

### Go Substrate

```yaml
name: go
family: systems

dtypes:
  float32: { ffi: "C.float", array: "[]float32", scalar: float32 }
  float64: { ffi: "C.double", array: "[]float64", scalar: float64 }
  complex64: { ffi: "C.complexfloat", array: "[]complex64", scalar: complex64 }
  complex128: { ffi: "C.complexdouble", array: "[]complex128", scalar: complex128 }
  int32: { ffi: "C.int", array: "[]int32", scalar: int32 }
  size_t: { ffi: "C.size_t", array: "[]uint", scalar: uint }

naming:
  functions: PascalCase  # exported
  methods: PascalCase
  local_vars: camelCase
  types: PascalCase
  constants: PascalCase

errors:
  style: error_return
  pattern: "return {zero}, fmt.Errorf(\"{message}\")"
  nil_error: "return {value}, nil"

memory:
  pattern: gc
  storage: "[]T"
  view: "[]T with offset"

generics:
  strategy: go_generics  # Go 1.18+
  type_param: "T"
  constraint: "float64 | float32"
  partial_availability_strategy: runtime_guard
  # Still needs runtime dispatch inside generic functions

idioms:
  receiver: "(a *Array[T])"
  return_error: "(..., error)"
  panic_invariant: 'panic("...")'
```

#### Go Protocol Rendering

**defer for cleanup** - Go's deferred execution handles resource cleanup.

| Protocol Phase | Go Rendering |
|----------------|--------------|
| `Create` | Constructor returning `(*T, error)` |
| `Use` | Method on pointer receiver, may panic if closed |
| `Configure` | Method on pointer receiver |
| `Consume` | Explicit `Close()` method (Go convention) |

**Key patterns:**

- **`defer`** for cleanup - idiomatic scoped resource management
- **Explicit `Close()` method** - Go convention for closeable resources
- **`closed` flag** for safety - tracks whether handle has been consumed
- **Use-after-close panics** - programmer error (violating protocol), not recoverable condition

**Thread safety note:** The `closed` flag is not thread-safe by default. If thread-safe destruction is required, use `sync.Mutex` or `atomic.Bool` around the flag check. This is caller responsibility, not generated default.

**Example: RAII-style wrapper**

```go
type FftPlan struct {
    handle C.fftw_plan
    closed bool
}

func NewFftPlan(n int) (*FftPlan, error) {
    h := C.fftw_plan_dft_1d(C.int(n), ...)
    if h == nil {
        return nil, errors.New("plan creation failed")
    }
    return &FftPlan{handle: h}, nil
}

func (p *FftPlan) Execute(input, output []complex128) {
    if p.closed {
        panic("use of closed FftPlan")
    }
    C.fftw_execute_dft(p.handle, ...)
}

func (p *FftPlan) Close() {
    if !p.closed {
        C.fftw_destroy_plan(p.handle)
        p.closed = true
    }
}
```

**Usage with defer:**

```go
plan, err := NewFftPlan(1024)
if err != nil {
    return err
}
defer plan.Close()

plan.Execute(input, output)
```

#### Go Error Handling

| Error Category | Go Pattern |
|----------------|------------|
| Precondition | `panic` - programmer error, not recoverable |
| Creation | `return nil, err` - idiomatic error return |
| Execution | `return ..., err` - idiomatic error return |
| Destruction | `Close()` logs warning, doesn't return error (can't bubble cleanly from `defer`) |

**Generated error types:**

```go
type PolyError struct {
    Category string
    Kind     string
    Message  string
    Info     int
}

func (e *PolyError) Error() string {
    return fmt.Sprintf("%s: %s", e.Category, e.Message)
}

var (
    ErrSingularMatrix = &PolyError{Category: "operation", Kind: "singular"}
    ErrInvalidArg     = &PolyError{Category: "precondition", Kind: "invalid_arg"}
)
```

### Java Substrate

```yaml
name: java
family: managed

dtypes:
  float32: { ffi: "ValueLayout.JAVA_FLOAT", array: "float[]", scalar: float }
  float64: { ffi: "ValueLayout.JAVA_DOUBLE", array: "double[]", scalar: double }
  int32: { ffi: "ValueLayout.JAVA_INT", array: "int[]", scalar: int }
  # Complex types require special handling

naming:
  functions: camelCase
  methods: camelCase
  classes: PascalCase
  constants: SCREAMING_CASE
  packages: lowercase

errors:
  style: exceptions
  precondition: 'throw new IllegalArgumentException("{message}")'
  bounds: 'throw new IndexOutOfBoundsException("{message}")'

memory:
  pattern: arena
  ffi_api: "Foreign Function & Memory API"
  segment: "MemorySegment"
  arena: "Arena"

generics:
  strategy: type_erasure
  partial_availability_strategy: runtime_guard
  # No primitive generics - must use separate float/double arrays

idioms:
  this_ref: "this"
  builder_pattern: true
  fluent_api: true
```

#### Java Protocol Rendering

**Arena-scoped memory** - Java's FFM API uses Arenas for lifetime management.

| Protocol Phase | Java Rendering |
|----------------|----------------|
| `Create` | Constructor or factory method, throws on failure |
| `Use` | Method, may use try-with-resources for Arena |
| `Configure` | Method, mutates internal state |
| `Consume` | `close()` method (implements `AutoCloseable`) |

**Key patterns:**

- **`AutoCloseable`** interface for resource cleanup
- **try-with-resources** for scoped usage
- **`Arena`** for FFI memory lifetime management
- **Checked exceptions** for recoverable errors, unchecked for programming errors

**Example: RAII-style wrapper**

```java
public class FftPlan implements AutoCloseable {
    private final MemorySegment handle;
    private final Arena arena;
    private boolean closed = false;

    public FftPlan(int n) {
        this.arena = Arena.ofConfined();
        this.handle = fftw_plan_dft_1d(n, arena);
        if (handle.equals(MemorySegment.NULL)) {
            arena.close();
            throw new RuntimeException("Plan creation failed");
        }
    }

    public void execute(double[] input, double[] output) {
        if (closed) {
            throw new IllegalStateException("Plan already closed");
        }
        fftw_execute_dft(handle, input, output);
    }

    @Override
    public void close() {
        if (!closed) {
            fftw_destroy_plan(handle);
            arena.close();
            closed = true;
        }
    }
}
```

**Usage with try-with-resources:**

```java
try (FftPlan plan = new FftPlan(1024)) {
    plan.execute(input, output);
}
```

#### Java Error Handling

| Error Category | Java Pattern |
|----------------|--------------|
| Precondition | `IllegalArgumentException` (unchecked) |
| Creation | `RuntimeException` or checked exception |
| Execution | `LinAlgException` (checked or unchecked) |
| Destruction | Log warning in `close()`, don't throw |

### TypeScript Substrate

```yaml
name: typescript
family: dynamic

dtypes:
  float32: { ffi: "Float32Array", array: "Float32Array", scalar: number }
  float64: { ffi: "Float64Array", array: "Float64Array", scalar: number }
  int32: { ffi: "Int32Array", array: "Int32Array", scalar: number }

naming:
  functions: camelCase
  methods: camelCase
  classes: PascalCase
  constants: SCREAMING_CASE
  interfaces: PascalCase  # often with I prefix

errors:
  style: exceptions
  precondition: 'throw new RangeError("{message}")'
  type: 'throw new TypeError("{message}")'

memory:
  pattern: gc
  storage: "ArrayBuffer"
  view: "TypedArray"
  wasm_memory: "WebAssembly.Memory"

generics:
  strategy: runtime_dispatch
  partial_availability_strategy: runtime_guard
  # TypeScript generics are compile-time only

idioms:
  this_ref: "this"
  async: "Promise<T>"
  optional: "?"
```

#### TypeScript Protocol Rendering

**No destructor** - Caller must explicitly dispose; use `Symbol.dispose` for `using` declaration.

| Protocol Phase | TypeScript Rendering |
|----------------|----------------------|
| `Create` | Constructor throwing on failure |
| `Use` | Method checking `disposed` flag |
| `Configure` | Method checking `disposed` flag |
| `Consume` | Explicit `dispose()` method + `Symbol.dispose` |

**Key patterns:**

- **`disposed` flag** - tracks whether handle has been consumed
- **`Symbol.dispose`** for TC39 Explicit Resource Management (`using` declaration)
- **Error on use-after-dispose** - throw `Error` on method calls
- **No automatic cleanup** - caller must explicitly dispose

**Example: Disposable wrapper**

```typescript
class FftPlan {
    private handle: number;
    private disposed = false;

    constructor(n: number) {
        this.handle = fftw_plan_dft_1d(n, ...);
        if (this.handle === 0) {
            throw new Error("Plan creation failed");
        }
    }

    execute(input: Float64Array, output: Float64Array): void {
        if (this.disposed) {
            throw new Error("Plan already disposed");
        }
        fftw_execute_dft(this.handle, input, output);
    }

    dispose(): void {
        if (!this.disposed) {
            fftw_destroy_plan(this.handle);
            this.disposed = true;
        }
    }

    // TC39 Explicit Resource Management (ES2024+)
    [Symbol.dispose](): void {
        this.dispose();
    }
}
```

**Usage with `using` (ES2024+):**

```typescript
{
    using plan = new FftPlan(1024);
    plan.execute(input, output);
} // plan.dispose() called automatically
```

**Usage without `using` (manual):**

```typescript
const plan = new FftPlan(1024);
try {
    plan.execute(input, output);
} finally {
    plan.dispose();
}
```

#### TypeScript Error Handling

| Error Category | TypeScript Pattern |
|----------------|-------------------|
| Precondition | `RangeError` / `TypeError` |
| Creation | `Error` thrown from constructor |
| Execution | `Error` or domain-specific error |
| Destruction | Log warning, don't throw (in `dispose`) |

**Note:** TypeScript has no checked exceptions. All errors are unchecked. Use discriminated unions (`Result<T, E>`) for explicit error handling when needed.

---

## Binding Modifiers and Error Models

Bindings may constrain how substrates render:
- **Complex FFI**: If a binding cannot return complex scalars by value, it must declare `supports_output_params: true`; otherwise variants with `output_scalar` become `binding_limited`.
- **Info/return codes**: If a binding cannot surface pointer outputs or integer return codes, it must set capability flags; variants that require them are `binding_limited`. Error rendering still pulls from `info_meanings`.

All such modifiers live in binding config and are consumed during availability and rendering—never via template name switches.

### C Substrate

```yaml
name: c
family: systems

dtypes:
  float32: { type: float, ptr: "float*" }
  float64: { type: double, ptr: "double*" }
  complex64: { type: "float complex", ptr: "float complex*" }
  int32: { type: int, ptr: "int*" }
  size_t: { type: size_t, ptr: "size_t*" }

naming:
  functions: snake_case
  macros: SCREAMING_CASE
  types: snake_case_t
  structs: snake_case

errors:
  style: error_codes
  success: 0
  failure: -1
  errno: true

memory:
  pattern: manual
  alloc: malloc
  free: free
  restrict: "__restrict"

generics:
  strategy: none
  # Separate functions per type: array_f32_dot, array_f64_dot
  # Or macros for "generic" code

idioms:
  output_param: "T* out"
  size_param: "size_t n"
  const_input: "const T*"
```

#### C Protocol Rendering

**Manual memory management** - Caller is responsible for alloc/free.

| Protocol Phase | C Rendering |
|----------------|-------------|
| `Create` | `type_create()` returning handle pointer, NULL on failure |
| `Use` | Function taking handle pointer as first argument |
| `Configure` | Function taking handle pointer, modifies in place |
| `Consume` | `type_destroy(handle*)` function |

**Key patterns:**

- **NULL check** for creation failure
- **Opaque handle pointer** - caller doesn't see internal struct
- **Explicit destroy function** - caller must call to free resources
- **Error codes** returned, not exceptions

**Example: Handle-based API**

```c
typedef struct fft_plan_s* fft_plan_t;

// Create - returns NULL on failure
fft_plan_t fft_plan_create(size_t n) {
    fft_plan_t plan = malloc(sizeof(struct fft_plan_s));
    if (!plan) return NULL;

    plan->handle = fftw_plan_dft_1d(n, ...);
    if (!plan->handle) {
        free(plan);
        return NULL;
    }
    return plan;
}

// Use - takes handle as first argument
int fft_plan_execute(fft_plan_t plan,
                     const double complex* in,
                     double complex* out) {
    if (!plan) return -1;  // Error code
    fftw_execute_dft(plan->handle, in, out);
    return 0;  // Success
}

// Destroy - explicit cleanup
void fft_plan_destroy(fft_plan_t plan) {
    if (plan) {
        fftw_destroy_plan(plan->handle);
        free(plan);
    }
}
```

#### C Error Handling

| Error Category | C Pattern |
|----------------|-----------|
| Precondition | Return error code, set errno |
| Creation | Return NULL, set errno |
| Execution | Return error code (0 = success, negative = error) |
| Destruction | Silent (safe to call with NULL) |

**Error code conventions:**

```c
typedef enum {
    POLY_OK = 0,
    POLY_ERR_NULL_ARG = -1,
    POLY_ERR_INVALID_SIZE = -2,
    POLY_ERR_SINGULAR = -3,
    POLY_ERR_NO_MEMORY = -4,
} poly_status_t;

// Usage
poly_status_t poly_solve(poly_matrix_t* a, poly_vector_t* b);
```

---

## Substrate in Templates

Templates access substrate via `config`:

```jinja2
{# Get the scalar type for a dtype #}
{% set scalar_type = config.dtypes[variant.dtype].scalar %}

{# Format error based on substrate #}
{% if config.errors.style == 'exceptions' %}
raise {{ config.errors.precondition | format(message=msg) }}
{% elif config.errors.style == 'result_type' %}
return Err({{ config.errors.error_type }}::{{ error_kind }})
{% endif %}

{# Use substrate naming convention #}
{% set fn_name = method_name | naming(config.naming.functions) %}
```

---

## Idiom Examples

### Returning Modified Self

**Rust:**
```rust
pub fn scale(&mut self, alpha: T) -> &mut Self {
    blas::scal(alpha, self.data_mut());
    self
}
```

**Python:**
```python
def scale(self, alpha: float) -> "Array":
    blas.scal(alpha, self._data)
    return self
```

**Go:**
```go
func (a *Array[T]) Scale(alpha T) *Array[T] {
    blas.Scal(alpha, a.data)
    return a
}
```

Same semantic ("scale in place, return self for chaining"), different syntax per substrate.

### Precondition Check

**Rust:**
```rust
assert_eq!(self.len(), other.len(), "Array lengths must match");
```

**Python:**
```python
if len(self) != len(other):
    raise ValueError("Array lengths must match")
```

**Go:**
```go
if len(a.data) != len(b.data) {
    panic("array lengths must match")
}
```

**Java:**
```java
if (this.length() != other.length()) {
    throw new IllegalArgumentException("Array lengths must match");
}
```

### Generic Function

**Rust (monomorphization):**
```rust
pub fn dot<T: BlasFloat>(x: &[T], y: &[T]) -> T {
    // Compiles to separate f32 and f64 versions
}
```

**Python (runtime dispatch):**
```python
def dot(x, y):
    if x.dtype == np.float32:
        return sdot(x, y)
    else:
        return ddot(x, y)
```

**Go (generics + runtime dispatch):**
```go
func Dot[T float64 | float32](x, y []T) T {
    // Still needs type switch inside
    switch any(x).(type) {
    case []float32:
        return T(Sdot(x, y))
    case []float64:
        return T(Ddot(x, y))
    }
}
```

---

## Language Config Schema (`languages/<lang>/config.yml`)

This is the contract the pipeline validates and templates consume. Missing keys or extra keys are generation errors.

```yaml
language: rust | python | go | java | c | typescript
binding:
  name: string
  call_style: direct | wrapped | generic_dispatch   # feeds METHOD call_pattern
  module: string?                                   # namespace/module for FFI layer
naming:
  functions: snake_case|camelCase|PascalCase
  methods: snake_case|camelCase|PascalCase
  types: PascalCase|camelCase
  constants: SCREAMING_CASE|PascalCase|snake_case
dtypes:
  f32:  {ffi_type, array_type, scalar_type, ctype}
  f64:  {ffi_type, array_type, scalar_type, ctype}
  c64:  {ffi_type, array_type, scalar_type, ctype}
  c128: {ffi_type, array_type, scalar_type, ctype}
errors:
  precondition_failed: string
  runtime_error: string
  bounds_error: string
  creation_failed: string
  destruction_failed: string
memory:
  ownership: manual | gc | raII
  layout_default: row_major | col_major | any
  layout_policy: strict | copy_on_demand | auto
generics:
  strategy: monomorphization | type_erasure | runtime_dispatch | none
  type_param: string?                        # required when strategy=monomorphization
  partial_availability_strategy: trait_splitting | conditional_compilation | runtime_guard
                                             # required when strategy != none
                                             # defines how to handle partial availability
templates:
  ffi: string        # path to ffi.j2
  wrapper: string    # path to wrapper.j2
  array: string      # path to render_facts.j2
```

**Validation rules:**
- All four canonical dtypes must be present; no defaults are assumed.
- `binding.call_style` must be one of the three enumerated values; anything else is a schema error.
- Template paths must exist for any layer enabled in the target's `layers` plan; missing paths are errors, not fallbacks.
- `memory.ownership` + `language` drive `needs_wrapper_lock` logic; GC languages must declare `ownership: gc`.
- `generics.partial_availability_strategy` is required when `generics.strategy` is not `none`; missing value is a schema error.
- `generics.partial_availability_strategy` must be one of: `trait_splitting`, `conditional_compilation`, `runtime_guard`.

---

## Substrate Selection

The substrate is determined by the `GenerationTarget`:

```python
def get_substrate(target: GenerationTarget) -> Substrate:
    # Language determines base substrate
    substrate = load_substrate(target.language)

    # Binding may override some aspects
    if target.binding == 'pyo3':
        substrate.memory.pattern = 'rust_managed'

    return substrate
```

---

## Thread Safety of Wrapper Bookkeeping

The `thread_safety` annotation in protocol specs describes the *backend's* guarantees, but the wrapper's own `_destroyed`/`closed`/`disposed` flag introduces new shared state.

**Default behavior:** Generated wrappers are **not** thread-safe for concurrent destroy/execute. This matches standard FFI semantics.

**If thread-safe destruction is required:**

| Language | Mechanism |
|----------|-----------|
| Rust | `AtomicBool` for flag, or wrap in `Mutex` |
| Python | `threading.Lock` around flag check |
| Go | `sync.Mutex` or `atomic.Bool` |
| TypeScript | N/A (single-threaded by default) |
| Java | `synchronized` or `AtomicBoolean` |

This is **caller responsibility**, not a generated default. The generator does not add synchronization unless explicitly requested via annotations.

---

## Summary: Protocol Phase Rendering by Language

| Phase | Rust | Python | Go | TypeScript | Java | C |
|-------|------|--------|-----|------------|------|---|
| Create | `new() -> Result` | `__init__` + exception | `New*() (*T, error)` | `constructor` + throw | `new` + throw | `_create() -> ptr` |
| Use | `&self` method | method + flag check | method + panic if closed | method + flag check | method + flag check | `fn(handle, ...)` |
| Configure | `&mut self` method | method + flag check | method | method + flag check | method + flag check | `fn(handle, ...)` |
| Consume | `Drop` trait | `destroy()` + `__del__` | `Close()` | `dispose()` + `Symbol.dispose` | `close()` | `_destroy(ptr)` |

---

## Cross-References

- **Protocol algebra:** See `protocol-algebra.md` - Phase types, handle lifecycle, validation
- **Error model:** See `error-model.md` - Error categories, propagation, generated types
- **Entity model:** See `entities.md` - Backend entity including **Integer Model (ILP64/LP64)** section
- **Facts system:** See `facts.md`
- **Composition model:** See `composition.md`
- **Pipeline:** See `pipeline.md`
- **Backend validation:** See `annotation-fields.md` - Validation rules for integer model
