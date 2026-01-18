# Protocol Algebra

**Status:** Normative
**Version:** 0.9-candidate
**Last Updated:** 2025-12-09

This specification defines how the Polyarray metacompiler models stateful API protocols. It applies to backend libraries with lifecycle patterns including pure query operations, global state mutation, plan-execute patterns, workspace management, and multi-handle sessions.

The protocol algebra is a **generator-side abstraction** for spec validation and template selection - it does not imply runtime FSM machinery in generated code.

---

## Motivation

Backend libraries have diverse lifecycle patterns:

| Library | Pattern | Phases |
|---------|---------|--------|
| BLAS | Query | call (pure read) |
| SLEEF | Query | call (pure read) |
| OpenBLAS | Global State | set_num_threads (mutates global) |
| FFTW | Plan-Execute | create, execute*, destroy |
| LAPACK LU | Factor-Solve | factor, solve*, (implicit free) |
| LAPACK Expert | Workspace-Query | query, alloc, compute, free |
| cuBLASLt | Multi-Handle | create_desc, create_layouts, get_heuristic, execute*, destroy_all |

Enumerating these as special cases doesn't scale. Each exotic backend would add another protocol type, another template branch, another special case.

This specification models protocols as compositions of typed primitives with formal validation rules. Templates pattern-match on structure, not names.

---

## Design Principle: Ownership Is The State Machine

For most protocols, **the wrapper struct's existence IS the state**:

- **Created?** The struct exists.
- **Ready to execute?** You have a reference to it.
- **Destroyed?** The struct was dropped.

Rust's ownership system enforces valid sequences at compile time:
- Can't use after drop (compile error)
- Can't double-drop (Drop runs exactly once)
- Can't call methods on moved value

Python/Go/TypeScript need minimal runtime checks (a `_destroyed` boolean), not full FSM machinery.

**The protocol algebra lives in the generator.** It validates specs and selects templates. Generated code is simpler than the spec - that's the point.

---

## The Algebra

### Phase Types

Every protocol phase has one of six types:

| Type | Semantics | Handle Effect |
|------|-----------|---------------|
| `Create` | Allocates resource, returns handle | Produces owned handle |
| `Use` | Borrows handle, performs computation (read-only) | Handle unchanged |
| `Configure` | Borrows handle, modifies its internal state | Handle unchanged |
| `Consume` | Takes ownership, releases resource (see `async_cleanup`/`sync_before_destroy` metadata) | Handle destroyed |
| `Query` | Pure computation, returns information | No handle effect |
| `MutateGlobal` | Side effect on global/external state (see `thread_config` metadata) | No handle effect |

**Use vs Configure:** Both borrow a handle, but `Use` is read-only (e.g., `fftw_execute`) while `Configure` mutates the handle's internal configuration (e.g., `cublasSetStream(handle, stream)`, `set_option(plan, ...)`). Both are subject to the same ordering constraints: cannot use or configure after `Consume`.

**MutateGlobal:** Modifies global state with no handle involvement (e.g., `fftw_plan_with_nthreads(n)`, `openblas_set_num_threads(n)`). No handle constraints apply.

**⚠️ MutateGlobal is inherently unsafe.** If Library A uses PolyArray setting threads to 1, and Library B uses PolyArray setting threads to 8, they will fight if the backend uses a global singleton for configuration. Generated bindings MUST mark `MutateGlobal` phases as `unsafe` (Rust) or document as "not thread-safe" (other languages) based on `thread_config`. See [Thread Safety of Global Mutation](#thread-safety-of-global-mutation).

### Handle Model

Handles are opaque values representing backend state:

```yaml
handle:
  name: Plan           # Identifier
  c_type: fftw_plan    # FFI type
  lifetime_backend: heap  # heap | stack | global
  thread_safety:
    creation: single   # FFTW planning not thread-safe
    usage: safe        # Execute is thread-safe with separate buffers
```

**lifetime_backend:** Specifies where the handle's memory lives at the FFI boundary:

| Value | Meaning | Consume Phase? |
|-------|---------|----------------|
| `heap` | Allocated by backend, must be explicitly freed | Yes |
| `stack` | Lives in caller's stack frame, freed automatically | Usually no |
| `global` | Singleton/static, never freed | No |

`Consume` means "explicit deallocation at this API boundary." Language-level cleanup (Rust's Drop, Python's `__del__`) is a codegen concern, not a protocol concern. Protocols with `lifetime_backend: stack` typically have no `Consume` phase at the backend boundary.

**visibility:** Handles can be `public` (exposed to caller, part of wrapper API) or `internal` (function-scoped, invisible to caller):

```yaml
handle:
  name: Workspace
  visibility: internal  # public | internal (default: public)
```

Internal handles (like workspace buffers) are created and destroyed within a single function. Template selection ignores internal handles when deciding RAII vs immediate.

### Multi-Handle Dependencies

Protocols with multiple handles require explicit dependency relationships. A handle can depend on another, meaning the dependent must be destroyed before its dependency:

```yaml
handles:
  - name: Context
    c_type: cublasLtHandle_t
    # No parent - root handle

  - name: MatmulDesc
    c_type: cublasLtMatmulDesc_t
    parent: Context           # Must destroy before Context

  - name: MatrixLayout
    c_type: cublasLtMatrixLayout_t
    parent: Context           # Also depends on Context (sibling to MatmulDesc)

  - name: Preference
    c_type: cublasLtMatmulPreference_t
    parent: Context
```

**Dependency types:**

| Pattern | Example | Cleanup Order |
|---------|---------|---------------|
| **Parent/child** | MatmulDesc → Context | Child first, then parent |
| **Sibling** | MatmulDesc, MatrixLayout both → Context | Any order between siblings, both before parent |
| **Diamond** | D → B, D → C, B → A, C → A | D first, then B or C (any order), then A |

**Invariant:** Handle dependencies form a DAG (directed acyclic graph). Cycles are rejected at validation time.

### Circular Handle Dependency Detection

Handle parent references MUST form a DAG. Circular dependencies are detected during protocol validation (Enrichment Stage 2).

If a cycle is detected:
```
Protocol '{name}' has cyclic handle dependency: A → B → C → A
```

Generation MUST fail; no enriched spec is produced.

**Cleanup order generation:**

```python
def compute_cleanup_order(handles: list[Handle]) -> list[Handle]:
    """Topological sort: children before parents."""
    # Build dependency graph
    deps = {h.name: getattr(h, 'parent', None) for h in handles}

    # Kahn's algorithm for topological sort
    in_degree = {h.name: 0 for h in handles}
    for child, parent in deps.items():
        if parent:
            in_degree[parent] = in_degree.get(parent, 0) + 1

    # Start with leaves (no children depend on them)
    queue = [h for h in handles if in_degree[h.name] == 0]
    result = []

    while queue:
        h = queue.pop(0)
        result.append(h)
        if deps[h.name]:
            in_degree[deps[h.name]] -= 1
            if in_degree[deps[h.name]] == 0:
                parent_handle = next(x for x in handles if x.name == deps[h.name])
                queue.append(parent_handle)

    return result  # Children first, parents last
```

**Shared vs exclusive dependencies:**

Some handles can be shared across multiple operations (e.g., a single Context with multiple MatmulDescs), while others are exclusive (workspace buffer for one computation). The `sharing` field controls this:

```yaml
handles:
  - name: Context
    sharing: shared      # Single instance, multiple users

  - name: Workspace
    sharing: exclusive   # One per operation
    visibility: internal
```

| Sharing | Meaning | Generated Pattern |
|---------|---------|-------------------|
| `shared` | Can be used by multiple operations concurrently | Struct field, Arc/Rc if needed |
| `exclusive` | Dedicated to one operation | Function-local, no sharing |

### Composition Operators

```
P1 ; P2      Sequential: P1 then P2
P*           Zero or more repetitions
P+           One or more repetitions
P?           Optional: zero or one
skip         Identity element (empty protocol)
```

**Status: Normative.** The composition operators form a Kleene algebra with linear resource semantics. These operators have formal algebraic laws (see [Appendix B: Algebraic Laws](#appendix-b-algebraic-laws-informational)) that govern valid protocol composition. The canonical machine-readable form is the ordered `phases:` list in YAML (see [Annotation Format](#annotation-format)). Multiplicity is expressed via `multiplicity: many | optional` on individual phases, not via `*` syntax in YAML.

**Mathematical Structure:** The algebra `(Proto, ;, skip)` forms a monoid under sequential composition, with `P*` as the Kleene star operator. This is constrained by linear type discipline - handles must be created exactly once and consumed exactly once.

### Linear Type Semantics

The protocol algebra enforces linearity through a type system on handle contexts.

#### Handle States

Each handle exists in one of three states:

| State | Meaning |
|-------|---------|
| `Fresh` | Handle declared but not yet created |
| `Owned` | Handle created and available for use |
| `Consumed` | Handle destroyed, no longer usable |

#### Handle Context

A handle context `Γ` is a partial map from handle names to states:

```
Γ ::= ∅ | Γ, H:Fresh | Γ, H:Owned | Γ, H:Consumed
```

#### Typing Judgments

Phase typing rules define how each phase type transforms the handle context:

| Phase | Precondition | Effect |
|-------|--------------|--------|
| `Create(H)` | `Γ(H)` undefined or `Fresh` | `Γ' = Γ[H ↦ Owned]` |
| `Use(H)` | `Γ(H) = Owned` | `Γ' = Γ` (unchanged) |
| `Configure(H)` | `Γ(H) = Owned` | `Γ' = Γ` (unchanged) |
| `Consume(H)` | `Γ(H) = Owned` | `Γ' = Γ[H ↦ Consumed]` |
| `Query` | — | `Γ' = Γ` (unchanged) |
| `MutateGlobal` | — | `Γ' = Γ` (unchanged) |

#### Well-Formed Protocol as Typing Derivation

A protocol `P` is **well-formed** if there exists a derivation:

```
∅ ⊢ P : Γ_final
```

Where either:
1. All handles in `Γ_final` are `Consumed` (closed protocol), or
2. Unclosed handles are explicitly documented with `lifetime_backend: global` or `visibility: internal`

This formalizes the well-formedness rules as a linear type discipline.

### Well-Formedness Rules

A protocol is valid if it satisfies the following rules. These are consequences of the algebraic laws (see [Appendix B: Algebraic Laws](#appendix-b-algebraic-laws-informational) for the formal mathematical properties):

1. **Create-before-use**: `Create(H)` precedes all `Use(H)` and `Consume(H)`
   - Use/Consume require handle to be `Owned`, which requires prior `Create`
2. **Use-before-consume**: All `Use(H)` precede `Consume(H)`
   - `Consume` transitions handle to `Consumed` state; subsequent `Use` is ill-formed
3. **Single-consume**: `Consume(H)` occurs at most once per handle
   - Double-consume is explicitly ill-formed
4. **Nested cleanup**: Child handles destroyed before parent handles
   - `idx(Consume(H_child)) < idx(Consume(H_parent))`
5. **Acyclic dependencies**: Handle `parent` relationships form a DAG (no cycles)
   - Required for nested cleanup to have a valid topological ordering
6. **MutateGlobal requires thread_config**: Protocols with `MutateGlobal` phases must declare `thread_config`
   - Global state mutation requires explicit thread safety specification

These rules are checked at generation time, not runtime. See [Validation](#validation) for implementation. The linear type semantics (see [Linear Type Semantics](#linear-type-semantics)) provides the formal foundation for these rules.

---

## Standard Protocols

### Query (Pure Read)

The degenerate case: no handles, no lifecycle, no side effects.

```
query = Query
```

**Examples:** BLAS operations, SLEEF math functions

**Semantics:** Pure read operations with no global state mutation. Like HTTP GET or SQL SELECT.

**Generated code:** Direct function call, no wrapper type.

```rust
pub fn sdot(x: &[f32], y: &[f32]) -> f32 {
    unsafe { cblas_sdot(x.len() as i32, x.as_ptr(), 1, y.as_ptr(), 1) }
}
```

### Global State Mutation

No handles, but mutates process-global or thread-local state.

```
global_state = MutateGlobal
```

**Examples:** `openblas_set_num_threads`, `fftw_plan_with_nthreads`

**Semantics:** Side effects on global configuration. No handles involved. Requires explicit thread safety specification via `thread_config`.

**Generated code:** Direct function call, marked `unsafe` (Rust/Zig) or documented as not thread-safe (other languages).

```rust
pub unsafe fn set_num_threads(n: i32) {
    unsafe { openblas_set_num_threads(n) }
}
```

**Safety:** MutateGlobal protocols MUST include `thread_config` to specify scope and safe usage conditions. See [Thread Safety of Global Mutation](#thread-safety-of-global-mutation).

### Plan-Execute

Create once, execute many times, destroy.

```
plan_execute = Create(P) ; Use(P)* ; Consume(P)
```

**Examples:** FFTW, cuFFT

**Generated code:** Wrapper struct with RAII cleanup.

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

### Factor-Solve

Factor once, solve for multiple right-hand sides.

```
factor_solve = Create(F) ; Use(F)* ; Consume(F)?
```

**Note:** When `lifetime_backend: stack`, there is no `Consume` phase at the FFI boundary - the factorization data lives in the wrapper struct and is freed by language-level mechanisms (Rust's Drop, stack unwinding).

**Examples:** LAPACK getrf/getrs, potrf/potrs

**Generated code:** Factorization struct holding LU factors and pivots.

```rust
pub struct LuFactorization {
    lu: Vec<f64>,
    ipiv: Vec<i32>,
    n: usize,
}

impl LuFactorization {
    pub fn factor(a: Vec<f64>, n: usize) -> Result<Self, Error> {
        // Mutates a in place, stores result
        let mut lu = a;
        let mut ipiv = vec![0i32; n];
        let info = unsafe { LAPACKE_dgetrf(...) };
        if info != 0 { return Err(Error::Singular(info)); }
        Ok(Self { lu, ipiv, n })
    }

    pub fn solve(&self, b: &mut [f64]) -> Result<(), Error> {
        let info = unsafe { LAPACKE_dgetrs(...) };
        if info != 0 { return Err(Error::SolveFailed(info)); }
        Ok(())
    }
}
// No explicit Drop needed - Vec handles cleanup
```

### Workspace-Query

Query optimal workspace size, allocate, compute, free.

```
workspace_query = Query ; Create(W) ; Use(W) ; Consume(W)
```

**Examples:** LAPACK expert routines (dgeev, dgesvd with lwork=-1)

**Generated code:** Workspace is function-scoped, invisible to caller.

```rust
pub fn eigenvalues(a: &mut [f64], n: usize) -> Result<Vec<f64>, Error> {
    // Query phase
    let mut work_query = [0.0f64];
    unsafe { dgeev_(..., work_query.as_mut_ptr(), -1, ...) };
    let lwork = work_query[0] as usize;

    // Allocate + Compute + Free (implicit via scope)
    let mut work = vec![0.0f64; lwork];
    let mut eigenvalues = vec![0.0f64; n];
    unsafe { dgeev_(..., work.as_mut_ptr(), lwork as i32, ...) };

    Ok(eigenvalues)
}
```

### Multi-Handle (Nested Scopes)

Multiple handles with nested lifetimes.

```
multi_handle = Create(H1) ; (Create(H2) ; Use(H1, H2)* ; Consume(H2))* ; Consume(H1)
```

**Examples:** cuBLASLt (handle + descriptor + preference + algorithm)

**Generated code:** Outer struct holds session, methods create/destroy inner handles.

```rust
pub struct CublasLtContext {
    handle: cublasLtHandle_t,
}

impl CublasLtContext {
    pub fn new() -> Result<Self, Error> { ... }

    pub fn matmul(&self, cfg: MatmulConfig, a: &GpuBuf, b: &GpuBuf, c: &mut GpuBuf) -> Result<(), Error> {
        // Create inner handles (desc, preference)
        let desc = unsafe { cublasLtMatmulDescCreate(...) };
        let pref = unsafe { cublasLtMatmulPreferenceCreate(...) };

        // Get algorithm
        let algo = unsafe { cublasLtMatmulAlgoGetHeuristic(...) };

        // Execute
        unsafe { cublasLtMatmul(self.handle, desc, ..., &algo, ...) };

        // Destroy inner handles
        unsafe { cublasLtMatmulPreferenceDestroy(pref) };
        unsafe { cublasLtMatmulDescDestroy(desc) };

        Ok(())
    }
}

impl Drop for CublasLtContext {
    fn drop(&mut self) {
        unsafe { cublasLtDestroy(self.handle); }
    }
}
```

---

## Applicability Beyond BLAS

**Status:** Informative (out of scope for v1.0)

The algebra is not secretly BLAS-only. Any resource with a start/write/finish lifecycle maps directly: `Create(Stream)` opens a file or allocates buffers, `Use(Stream)` writes chunks or receives partial responses, and `Consume(Stream)` flushes and closes. GPU pipelines, async I/O, network streams, HTTP response writers - all fit the same grammar. The primitives are general because resource management is general; BLAS happens to be the degenerate case where most operations are stateless `Query` phases with no handle at all.

This section demonstrates the generality of the protocol algebra but these patterns are not currently specified for code generation.

---

## Annotation Format

### Protocol Definition

```yaml
protocol:
  name: plan_execute

  handles:
    - name: Plan
      c_type: fftw_plan
      thread_safety:
        creation: single_threaded
        usage: thread_safe_with_separate_buffers

  phases:
    - name: create
      type: Create
      handles: [Plan]
      api: public           # public | internal (default: public)
      may_fail: true
      failure_mode: null_handle

    - name: execute
      type: Use
      handles: [Plan]
      api: public
      multiplicity: many

    - name: destroy
      type: Consume
      handles: [Plan]
      api: public
      may_fail: false         # Can destroy return an error?
      ignore_errors: true     # If may_fail, swallow errors in Drop?
```

**Phase api field:** Phases can be `public` (exposed in generated API) or `internal` (implementation detail). For example, workspace allocation is `api: internal` - the caller never sees `Create(Workspace)`; it happens inside the generated function.

**Consume error handling:** Some backends return errors from destroy functions (e.g., `cudaStreamDestroy` can fail if the stream is still capturing). The `may_fail` and `ignore_errors` fields control code generation:

| `may_fail` | `ignore_errors` | Generated Code |
|------------|-----------------|----------------|
| `false` | — | Simple destroy, no error check |
| `true` | `true` | RAII cleanup swallows errors (logs warning) |
| `true` | `false` | Generate both `Drop` (swallows) and explicit `destroy_checked() -> Result` |

Rust's `Drop` cannot return `Result`, so fallible destroy always requires a separate checked method for callers who need shutdown error handling. Go's `defer` can log but not bubble errors cleanly. This is an inherent limitation of RAII patterns.

**Async cleanup metadata (normative):** Consume phases with asynchronous destruction semantics MUST set `async_destroy: true`, which makes the following fields required:

- `async_cleanup: bool` — When true, destroy enqueues work and can fail after return. Generated bindings MUST surface this risk (panic in debug or log) and flag the wrapper as potentially leaking.
- `sync_before_destroy: bool` — When true, generate an explicit synchronization before destroy (e.g., stream sync) to avoid zombie handles; templates MUST emit the sync call.

Validation fails if `async_destroy: true` but `async_cleanup` or `sync_before_destroy` are missing. When `async_destroy` is false or omitted, the other fields are ignored.

### Operation Binding

```yaml
# In annotations/fftw.yml
operations:
  fft_1d:
    description: "1D discrete Fourier transform"
    protocol: plan_execute

    bindings:
      create:
        callable: fftw_plan_dft_1d
        params: [n, in, out, sign, flags]

      execute:
        callable: fftw_execute_dft
        params: [plan, in, out]

      destroy:
        callable: fftw_destroy_plan
        params: [plan]
```

---

## Phase-to-Symbol Mapping

Every Phase in a Protocol must be associated with a concrete FFI symbol. This mapping is the bridge between abstract protocol semantics (Create, Use, Consume, etc.) and the actual C function calls that implement them.

### Schema

Each phase declares its FFI function binding:

```yaml
phases:
  - name: create
    type: Create
    handles: [Plan]
    ffi_symbol: fftw_plan_dft_1d          # REQUIRED: C function name
    ffi_signature:                        # REQUIRED: parameter mapping
      params:
        - name: n
          phase_param: size               # Maps phase param 'size' to FFI param 'n'
        - name: in
          phase_param: input_buffer
        - name: out
          phase_param: output_buffer
        - name: sign
          value: FFTW_FORWARD             # Constant value
        - name: flags
          value: FFTW_ESTIMATE
      return:
        type: fftw_plan                   # Handle type returned
        null_means_failure: true          # Null return indicates failure
```

### Required Fields

- **`ffi_symbol: string`** - The C function name at the FFI boundary. Must match the symbol exported by the backend library.
- **`ffi_signature: object`** - Describes how phase parameters map to FFI parameters:
  - `params: list` - Ordered list of FFI parameters
    - `name: string` - C parameter name (for documentation)
    - `phase_param: string` - Name of the phase parameter this maps to (for operation inputs)
    - `value: any` - Constant value (for backend-specific flags/enums)
    - `handle: string` - Handle name (for phases that take handles as input)
  - `return: object` - Return value handling
    - `type: string` - C type of return value
    - `null_means_failure: bool` - Whether null/zero return indicates error
    - `error_code: string` - For backends that return status codes

### Examples

#### MutateGlobal Phase - Threading Configuration

```yaml
protocol:
  name: openblas_threading

  phases:
    - name: set_num_threads
      type: MutateGlobal
      ffi_symbol: openblas_set_num_threads
      ffi_signature:
        params:
          - name: num_threads
            phase_param: n
        return:
          type: void
```

**Generated code (Rust):**

```rust
pub unsafe fn set_num_threads(n: i32) {
    unsafe { openblas_set_num_threads(n) }
}
```

#### Create Phase - cuBLASLt Context

```yaml
protocol:
  name: cublaslt_session

  handles:
    - name: LtContext
      c_type: cublasLtHandle_t

  phases:
    - name: create
      type: Create
      handles: [LtContext]
      ffi_symbol: cublasLtCreate
      ffi_signature:
        params:
          - name: handle
            handle: LtContext              # Output parameter
            direction: out
        return:
          type: cublasStatus_t
          error_code: CUBLAS_STATUS_SUCCESS
```

**Generated code (Rust):**

```rust
impl CublasLtContext {
    pub fn new() -> Result<Self, Error> {
        let mut handle: cublasLtHandle_t = std::ptr::null_mut();
        let status = unsafe { cublasLtCreate(&mut handle as *mut _) };
        if status != CUBLAS_STATUS_SUCCESS {
            return Err(Error::CreationFailed(status));
        }
        Ok(Self { handle })
    }
}
```

#### Consume Phase - Resource Cleanup

```yaml
phases:
  - name: destroy
    type: Consume
    handles: [LtContext]
    ffi_symbol: cublasLtDestroy
    ffi_signature:
      params:
        - name: handle
          handle: LtContext
          direction: in
      return:
        type: cublasStatus_t
        error_code: CUBLAS_STATUS_SUCCESS
    may_fail: true
    ignore_errors: true
```

**Generated code (Rust):**

```rust
impl Drop for CublasLtContext {
    fn drop(&mut self) {
        let status = unsafe { cublasLtDestroy(self.handle) };
        if status != CUBLAS_STATUS_SUCCESS {
            eprintln!("WARNING: cublasLtDestroy failed: {:?}", status);
        }
    }
}
```

#### Use Phase - FFTW Execution

```yaml
phases:
  - name: execute
    type: Use
    handles: [Plan]
    ffi_symbol: fftw_execute_dft
    ffi_signature:
      params:
        - name: plan
          handle: Plan
          direction: in
        - name: in
          phase_param: input
        - name: out
          phase_param: output
      return:
        type: void
```

**Generated code (Rust):**

```rust
impl FftPlan {
    pub fn execute(&self, input: &[Complex<f64>], output: &mut [Complex<f64>]) {
        unsafe {
            fftw_execute_dft(
                self.handle,
                input.as_ptr() as *mut _,
                output.as_mut_ptr() as *mut _
            )
        }
    }
}
```

### Parameter Direction

The `direction` field clarifies how handles are passed:

| Direction | Meaning | Example |
|-----------|---------|---------|
| `in` | Handle passed by value or const pointer | `fftw_execute(plan)` |
| `out` | Handle returned via output parameter | `cublasCreate(&handle)` |
| `inout` | Handle modified in place | Rare, mainly for reinitialization |

For non-handle parameters (buffers, scalars), `direction` is inferred from the phase semantics and C convention.

### Validation Rules

The metacompiler validates phase-to-symbol mappings at generation time:

1. **Missing FFI symbol is an error**: Every phase MUST have `ffi_symbol`. A phase without it cannot be code-generated.

   ```python
   def validate_phase_ffi(phase: Phase) -> list[str]:
       errors = []
       if not hasattr(phase, 'ffi_symbol') or not phase.ffi_symbol:
           errors.append(f"Phase '{phase.name}' missing required field 'ffi_symbol'")
       if not hasattr(phase, 'ffi_signature') or not phase.ffi_signature:
           errors.append(f"Phase '{phase.name}' missing required field 'ffi_signature'")
       return errors
   ```

2. **Handle coverage**: Every handle declared in `phase.handles` must appear in `ffi_signature.params` with a matching `handle` field.

3. **Parameter consistency**: Phase parameters referenced in `ffi_signature.params[].phase_param` must be declared in the operation's parameter list.

4. **Type consistency**: The `ffi_signature.return.type` must match the handle's `c_type` for Create phases.

5. **Constant vs dynamic**: Each param must have exactly one of: `phase_param`, `value`, or `handle`. Mixing is an error.

### Backend vs Operation Binding

The phase-to-symbol mapping happens at **two levels**:

1. **Protocol level (backend-agnostic)**: Declares the abstract phases and their structure
2. **Operation level (backend-specific)**: Binds concrete FFI symbols to those phases

This allows multiple backends to implement the same protocol with different FFI functions:

```yaml
# Protocol declaration (abstract)
protocol:
  name: plan_execute
  phases:
    - name: create
      type: Create
      # No ffi_symbol here - it's abstract

# FFTW backend binding (concrete)
operations:
  fft_1d:
    protocol: plan_execute
    bindings:
      create:
        ffi_symbol: fftw_plan_dft_1d
        ffi_signature: { ... }

# cuFFT backend binding (concrete)
operations:
  fft_1d:
    protocol: plan_execute
    bindings:
      create:
        ffi_symbol: cufftPlan1d
        ffi_signature: { ... }
```

The generator resolves `operation.bindings[phase_name]` to get the FFI symbol for each phase. If a binding is missing, validation fails with "Operation 'X' does not bind phase 'Y'".

---

## Template Selection

### Protocol Shape Classification

Rather than ad-hoc Jinja checks, the generator computes a `ProtocolShape` in a pre-pass:

```python
class ProtocolShape(Enum):
    QUERY = "query"                      # No handles, pure read, no side effects
    GLOBAL_STATE = "global_state"        # No handles, mutates global state
    RAII_TYPE = "raii_type"              # Public handle with Create/Consume → wrapper struct
    INTERNAL_WORKSPACE = "internal_workspace"  # Only internal handles → function with hidden alloc
    SESSION_WITH_CHILDREN = "session_with_children"  # Outer handle + per-call inner handles
    LEAKY_HANDLE = "leaky_handle"        # Create without Consume (caller manages lifetime)
    BORROWED_HANDLE = "borrowed_handle"  # Uses handle created elsewhere, never destroys it

def classify_protocol(protocol: Protocol) -> ProtocolShape:
    public_handles = [h for h in protocol.handles if h.visibility != 'internal']
    has_public_create = any(
        p.type == 'Create' and any(h.name in p.handles for h in public_handles)
        for p in protocol.phases
    )
    has_public_consume = any(
        p.type == 'Consume' and any(h.name in p.handles for h in public_handles)
        for p in protocol.phases
    )

    if not public_handles:
        if any(h.visibility == 'internal' for h in protocol.handles):
            return ProtocolShape.INTERNAL_WORKSPACE
        # Check for MutateGlobal-only protocols (no handles, global state mutation)
        if any(p.type == 'MutateGlobal' for p in protocol.phases):
            return ProtocolShape.GLOBAL_STATE
        # Pure read with no handles and no mutation
        return ProtocolShape.QUERY

    if has_public_create and has_public_consume:
        # Check for nested children (session pattern)
        if any(getattr(h, 'parent', None) for h in protocol.handles):
            return ProtocolShape.SESSION_WITH_CHILDREN
        return ProtocolShape.RAII_TYPE

    if has_public_create and not has_public_consume:
        return ProtocolShape.LEAKY_HANDLE

    # Has Use/Configure but no Create - borrows handle from elsewhere
    has_public_use = any(
        p.type in ('Use', 'Configure') and any(h.name in p.handles for h in public_handles)
        for p in protocol.phases
    )
    if has_public_use and not has_public_create:
        return ProtocolShape.BORROWED_HANDLE

    return ProtocolShape.QUERY
```

### Template Dispatch

Templates switch on `protocol.shape`, keeping Jinja logic simple:

```jinja2
{% if protocol.shape == 'query' %}
    {{ render_query(op) }}
{% elif protocol.shape == 'global_state' %}
    {{ render_global_mutation(op, protocol) }}
{% elif protocol.shape == 'raii_type' %}
    {{ render_raii_wrapper(op, protocol) }}
{% elif protocol.shape == 'internal_workspace' %}
    {{ render_workspace_function(op, protocol) }}
{% elif protocol.shape == 'session_with_children' %}
    {{ render_session_wrapper(op, protocol) }}
{% elif protocol.shape == 'leaky_handle' %}
    {{ render_unmanaged_wrapper(op, protocol) }}
{% elif protocol.shape == 'borrowed_handle' %}
    {{ render_borrowed_wrapper(op, protocol) }}
{% endif %}
```

For multi-handle protocols, templates iterate over handles:

```jinja2
{% for handle in protocol.handles %}
{% if handle.lifetime == 'session' %}
    {# Long-lived, stored in struct #}
    {{ handle.name | snake }}: {{ handle.c_type }},
{% elif handle.lifetime == 'per_call' %}
    {# Created/destroyed within method #}
{% endif %}
{% endfor %}
```

**Performance note for SESSION_WITH_CHILDREN:** The example shows inner handles created/destroyed inside `matmul()`. For tight loops, this can be overhead. The algebra supports lifting `Create(H2)` outside the loop: generate a `MatmulSession` (holding descriptors) that users create from the `Context`, then call `session.execute()` repeatedly. The `handle.lifetime` field (`session` vs `per_call`) controls this - templates can offer both patterns.

---

## Language-Specific Patterns

**Thread safety of wrapper bookkeeping:** The `thread_safety` annotation describes the *backend's* guarantees, but the wrapper's own `_destroyed`/`closed` flag introduces new shared state. By default, generated wrappers are **not** thread-safe for concurrent destroy/execute - this matches standard FFI semantics. If thread-safe destruction is required, use `sync.Mutex` (Go), `threading.Lock` (Python), or `atomic.Bool` (Go) around the flag check. This is a caller responsibility, not a generated default.

### Rust

- **Ownership enforces lifecycle** - no runtime state needed
- **Drop trait** for Consume phases
- **Result<T, E>** for fallible Create phases
- **Configure → `&mut self`**: Map `Configure` phases to methods taking `&mut self`, leveraging the borrow checker to ensure no concurrent reads while mutating handle state
- **PhantomData** only when different methods per state (rare); also needed as `PhantomData<&'a T>` when wrapper is a view over data with a lifetime tied to another object
- **thread_safety → Send/Sync**: The handle's `thread_safety` annotation maps to trait implementations. `creation: single_threaded` implies the wrapper is `!Send + !Sync` or requires single-threaded construction. `usage: safe` may allow `Send` while still marking `!Sync` if the backend isn't reentrant.

### Python

- **`_destroyed` flag** - GC doesn't guarantee Drop timing
- **`weakref.finalize`** (preferred) for cleanup - more robust than `__del__` because it survives reference cycles and interpreter shutdown edge cases. `__del__` is acceptable for simple cases but `weakref.finalize` should be the generator default.
- **Context manager** (`__enter__`/`__exit__`) for scoped usage
- **RuntimeError** on use-after-destroy

```python
class FftPlan:
    def __init__(self, n):
        self._handle = fftw_plan_dft_1d(n, ...)
        if self._handle is None:
            raise RuntimeError("Plan creation failed")
        self._destroyed = False

    def execute(self, input, output):
        if self._destroyed:
            raise RuntimeError("Plan already destroyed")
        fftw_execute_dft(self._handle, input, output)

    def destroy(self):
        if not self._destroyed:
            fftw_destroy_plan(self._handle)
            self._destroyed = True

    def __del__(self):
        self.destroy()

    def __enter__(self):
        return self

    def __exit__(self, *args):
        self.destroy()
```

### Go

- **`defer`** for cleanup
- **Explicit `Close()` method** (Go convention)
- **`closed` flag** for safety
- **Use-after-close panics** because it's a programmer error (violating the protocol), not a recoverable condition that callers should handle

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

### TypeScript

- **No destructor** - caller must explicitly dispose
- **`disposed` flag** for safety
- **`using` declaration** (TC39 proposal) when available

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

    [Symbol.dispose](): void {
        this.dispose();
    }
}
```

---

## Validation

The generator validates protocols at generation time:

```python
def validate_protocol(protocol: dict) -> list[str]:
    """Check protocol well-formedness. Returns list of ALL errors.

    CRITICAL: This function collects all validation violations before returning.
    It does NOT fail on the first error. This provides better UX - users see all
    issues at once rather than having to fix them one at a time.
    """
    errors = []

    # All phase types use 'handles' (list) for uniformity, even when single-handle
    for handle in protocol["handles"]:
        creates = [p for p in protocol["phases"] if p["type"] == 'Create' and handle["name"] in p["handles"]]
        consumes = [p for p in protocol["phases"] if p["type"] == 'Consume' and handle["name"] in p["handles"]]
        uses = [p for p in protocol["phases"] if p["type"] == 'Use' and handle["name"] in p["handles"]]

        # Rule 0: Can't Use/Consume a handle that was never Created
        if not creates and (uses or consumes):
            errors.append(f"Use/Consume of {handle['name']} without Create")
            # NOTE: We continue checking other rules even after finding this error

        # Rule 1: Create before Use/Consume
        if creates:
            create_idx = protocol["phases"].index(creates[0])
            for use in uses:
                if protocol["phases"].index(use) < create_idx:
                    errors.append(f"Use of {handle['name']} before Create")

        # Rule 2: Consume after all Uses
        # Note: multiplicity (many, optional) affects runtime repetition but not
        # static ordering - we validate phase declaration order only
        if consumes:
            consume_idx = protocol["phases"].index(consumes[0])
            for use in uses:
                if protocol["phases"].index(use) > consume_idx:
                    errors.append(f"Use of {handle['name']} after Consume")

        # Rule 3: At most one Consume
        if len(consumes) > 1:
            errors.append(f"Multiple Consume phases for {handle['name']}")

    # Rule 4: Nested cleanup (inner handles destroyed before outer)
    # Validated by checking parent Consume index >= all children's Consume indices
    for handle in protocol["handles"]:
        if not handle.get('parent'):
            continue
        child_consumes = [p for p in protocol["phases"] if p["type"] == 'Consume' and handle["name"] in p["handles"]]
        parent_consumes = [p for p in protocol["phases"] if p["type"] == 'Consume' and handle["parent"] in p["handles"]]
        if child_consumes and parent_consumes:
            child_idx = protocol["phases"].index(child_consumes[0])
            parent_idx = protocol["phases"].index(parent_consumes[0])
            if child_idx > parent_idx:
                errors.append(f"Child handle {handle['name']} destroyed after parent {handle['parent']}")

    # Rule 5: Handle dependency graph is acyclic (DAG)
    errors.extend(validate_handle_dag(protocol["handles"]))

    # Rule 6: MutateGlobal phases require thread_config
    mutate_global_phases = [p for p in protocol["phases"] if p["type"] == 'MutateGlobal']
    if mutate_global_phases:
        if "thread_config" not in protocol or protocol["thread_config"] is None:
            phase_names = ', '.join(f"'{p['name']}'" for p in mutate_global_phases)
            errors.append(
                f"Protocol '{protocol['name']}' has MutateGlobal phase(s) {phase_names} "
                f"but no thread_config. MutateGlobal phases require thread_config to "
                f"specify locking behavior."
            )

    # IMPORTANT: Return ALL collected errors, not just the first one
    # This allows users to see all validation issues in a single run
    return errors


def validate_handle_dag(handles: list) -> list[str]:
    """Detect cycles in handle dependency graph."""
    errors = []

    # Build adjacency: child -> parent
    deps = {h.name: getattr(h, 'parent', None) for h in handles}

    # DFS cycle detection
    visited = set()
    rec_stack = set()

    def has_cycle(node: str, path: list[str]) -> bool:
        if node in rec_stack:
            cycle = path[path.index(node):] + [node]
            errors.append(f"Cyclic handle dependency: {' -> '.join(cycle)}")
            return True
        if node in visited:
            return False

        visited.add(node)
        rec_stack.add(node)

        parent = deps.get(node)
        if parent and has_cycle(parent, path + [node]):
            return True

        rec_stack.remove(node)
        return False

    for h in handles:
        if h.name not in visited:
            has_cycle(h.name, [])

    return errors
```

---

## Thread Safety of Global Mutation

`MutateGlobal` phases (like `openblas_set_num_threads`) modify process-global state with no handle involvement. This creates race conditions:

```python
# Thread 1: Library A
polyarray.set_num_threads(1)  # I want single-threaded
polyarray.gemm(...)           # Uses 1 thread? Maybe!

# Thread 2: Library B
polyarray.set_num_threads(8)  # I want 8 threads
polyarray.gemm(...)           # Uses 8 threads? Maybe!
```

**Generated code MUST honor `thread_config`:**

| Language | Pattern |
|----------|---------|
| Rust | Mark as `unsafe fn` with doc comment when `scope: process_global` and `safe_when` ≠ `always` |
| Python | Document as "not thread-safe" in docstring when `scope: process_global`; include when- safe guidance |
| Go | Document in comments; consider `sync.Mutex` wrapper for `process_global` |

**Backend metadata (normative):**

```yaml
thread_config:
  scope: process_global  # or: thread_local
  safe_when: before_first_use     # before_first_use | single_threaded | always
  locking_ownership: internal     # internal | external (default: external)
```

**`locking_ownership` semantics:**

| Value | Meaning | API Safety |
|-------|---------|------------|
| `internal` | Wrapper generates the lock, handles synchronization automatically | Safe API (even in Rust/Zig) |
| `external` | Caller must synchronize, wrapper provides no locking | Unsafe API (Rust/Zig marked `unsafe fn`) |

**Rationale:** The conflict between `needs_global_lock` and `is_unsafe_fn` arises from conflating two ownership models. When `needs_global_lock` is true, the question is: who owns the lock? If the wrapper generates an internal lock (e.g., `lazy_static! { static ref LOCK: Mutex<()> = ...; }`), the resulting function is thread-safe and should NOT be marked `unsafe`. If the caller is expected to hold a lock before calling, the function exposes an unsafe contract.

**Default:** `external` preserves backward compatibility. Existing protocols without `locking_ownership` remain unsafe when `needs_global_lock` is true.

`thread_config` is required for every `MutateGlobal` phase. Validation fails if it is missing or uses unknown values. Templates MUST surface the scope/safety combination and mark unsafe entry points accordingly. For backends with `thread_local` configuration, the race condition is scoped to the current thread; generated docs should state that.

---

## What We Don't Generate

The protocol algebra is expressive, but generated code is simple:

| Concept | In Spec | In Generated Code |
|---------|---------|-------------------|
| Phase types | Yes | No (implicit in methods) |
| State enum | Conceptual | No (ownership is state) |
| Transition table | Validation | No |
| Typestate markers | Rare | Only for multi-stage APIs |
| Runtime FSM | Never | Just a boolean flag |

**Complexity lives in the metacompiler, not the output.**

---

## Summary

1. **Protocols are compositions** of Create, Use, Configure, Consume, Query, MutateGlobal phases
2. **Handles flow through phases** with ownership semantics
3. **Well-formedness rules** validate specs at generation time
4. **Templates pattern-match** on structure, not protocol names
5. **Generated code is simple** - ownership/RAII handles most cases
6. **Runtime checks are minimal** - a boolean flag where needed

The protocol algebra lets us express exotic backends (cuBLASLt) without special-casing, while generating straightforward wrappers that leverage each language's resource management idioms.

---

## Cross-References

### Normative References
- `substrates.md` - Language-specific rendering patterns
- `entities.md` - Protocol entity definition and relationships
- `annotation-fields.md` - Protocol-scope derived fields

### Historical Research (Non-Normative)
The following reports informed this specification but are not authoritative:
- `reports/metacompiler-protocol-algebra-phases.md`
- `reports/metacompiler-protocol-algebra-fsm.md`
- `reports/metacompiler-protocol-algebra-effects.md`

---

## Appendix A: Future Extensions (v2.0+)

**Status:** Exploratory (not normative)

### A.1 Async Backends and Zombie Handles

#### The Zombie Handle Problem

Protocol algebra assumes synchronous failure. But async backends (CUDA, HIP) may:

1. **Enqueue destroy** - `cudaFree` enqueues a free operation on the stream
2. **Fail asynchronously** - The destroy fails after the wrapper returns
3. **Create zombies** - Memory is leaked but the wrapper object is gone

```cuda
// cudaFree on a pointer still being used by a kernel
// Returns cudaSuccess immediately (async!)
// Actually fails later, but wrapper is already cleaned up
```

#### Generated Code Patterns

For protocols with `async_destroy: true`:

```yaml
protocol:
  name: gpu_plan
  phases:
    - name: destroy
      type: Consume
      async_destroy: true       # Trigger: async destruction semantics
      async_cleanup: true       # Destroy enqueues work, may fail later
      sync_before_destroy: false
```

**Debug mode (panic on leak):**

```rust
impl Drop for GpuPlan {
    fn drop(&mut self) {
        let result = unsafe { cuda_destroy_plan(self.handle) };
        if result != CUDA_SUCCESS {
            if cfg!(debug_assertions) {
                panic!("GPU resource leak: destroy failed with {:?}", result);
            } else {
                eprintln!("WARNING: GPU resource leak: {:?}", result);
            }
        }
    }
}
```

**Sync-before-destroy pattern:**

```rust
impl GpuPlan {
    pub fn destroy_sync(self) -> Result<(), Error> {
        // Synchronize stream before destroying
        unsafe { cuda_stream_synchronize(self.stream) }?;
        unsafe { cuda_destroy_plan(self.handle) }?;
        std::mem::forget(self);  // Don't run Drop
        Ok(())
    }
}
```

**Annotation for code generation:**

```yaml
phases:
  - name: destroy
    type: Consume
    async_destroy: true       # Trigger: async destruction semantics
    async_cleanup: true       # Backend destroy is async
    sync_before_destroy: true # Generate synchronize call before destroy
```

---

## Appendix B: Algebraic Laws (Informational)

**Status:** Informational

This appendix documents the formal algebraic properties of protocol composition. These laws are informational only and are not currently enforced by the generator. They may inform future optimizations.

The protocol algebra satisfies the following laws. These enable mathematical reasoning about protocol equivalence and composition.

### Law 1: Associativity of Sequential Composition

```
(P1 ; P2) ; P3 = P1 ; (P2 ; P3)
```

**Intuition:** The order of grouping doesn't affect the execution sequence. Whether we think of "create then (use then destroy)" or "(create then use) then destroy", the linear order of phases is identical.

**Example:**
```yaml
# These are equivalent:
protocol_a: (Create(H) ; Use(H)) ; Consume(H)
protocol_b: Create(H) ; (Use(H) ; Consume(H))
```

### Law 2: Identity Element (skip)

```
skip ; P = P = P ; skip

where skip is the empty protocol (no phases, no handle effects)
```

**Intuition:** Doing nothing before or after a protocol doesn't change the protocol.

**Caveat:** `skip` must have no phases AND no handle declarations. An empty protocol with handle declarations is not `skip`.

### Law 3: Kleene Star Laws

```
P* = skip | (P ; P*)           (Unfolding)
P* = skip | (P* ; P)           (Reverse unfolding)
(P*)* = P*                     (Idempotence)
skip* = skip                   (Star of identity)
```

**Intuition:** Zero-or-more repetitions can be understood as "do nothing, or do it at least once." Nesting stars is redundant.

**Example:**
```
Use(H)* = skip | Use(H) | Use(H);Use(H) | ...
(Use(H)*)* = Use(H)*
```

### Law 4: Optional as Choice with Skip

```
P? = skip | P
P?? = P?                       (Idempotence)
skip? = skip
```

**Intuition:** Optional means "do it or don't." Making something optional twice is the same as making it optional once.

### Law 5: Plus as Star-with-One

```
P+ = P ; P*
P+ = P* ; P                    (Both valid decompositions)
```

**Intuition:** One-or-more is the same as "one, then zero-or-more."

### Law 6: Non-Distributivity Warning

```
(P1 ; P2)* ≠ P1* ; P2*       (NOT distributive in general)

BUT:
(P?)* = P*                     (Optional inside star collapses)
```

**Intuition:** Sequential composition does NOT distribute over Kleene star. The left side means "repeat the sequence P1;P2 zero or more times" while the right means "some P1s followed by some P2s" - different languages.

**Example:**
```
(Create(H) ; Use(H))* = skip | Create;Use | Create;Use;Create;Use | ...
Create(H)* ; Use(H)* = ILL-FORMED (multiple Creates of same H!)
```

### Law 7: Handle Linearity

```
Create(H) ; Create(H) is ILL-FORMED      (No double-create)
Consume(H) ; Use(H) is ILL-FORMED        (No use-after-consume)
Consume(H) ; Consume(H) is ILL-FORMED    (No double-consume)
Use(H) without prior Create(H) is ILL-FORMED
```

**Intuition:** Handles are linear resources. Each handle must be created exactly once (before use) and consumed exactly once (after all uses). This is the fundamental constraint that distinguishes the protocol algebra from a general Kleene algebra.

### Law 8: Nested Handle Ordering

```
If parent(H_child) = H_parent, then:
  Consume(H_child) must precede Consume(H_parent)

Formally: idx(Consume(H_child)) < idx(Consume(H_parent))
```

**Intuition:** Children must be cleaned up before parents. This mirrors LIFO/stack discipline for nested resources.

### Law 9: Configure/Use Commutativity (Conditional)

```
Configure(H) ; Use(H) ≠ Use(H) ; Configure(H)   (NOT equal in general)

BUT if Configure(H) doesn't affect what Use(H) observes:
  Configure(H_unrelated) ; Use(H) = Use(H) ; Configure(H_unrelated)
```

**Intuition:** Configure changes handle state, Use reads it. The order matters when they touch the same handle. They commute when they touch independent handles.

### Law 10: Query and MutateGlobal Independence

```
Query ; Query = Query ; Query                  (Trivially, same)
Query ; MutateGlobal ≠ MutateGlobal ; Query    (Order-dependent if Query reads global)
```

**Intuition:** Pure queries can be reordered with each other. Global mutation creates ordering dependencies.
