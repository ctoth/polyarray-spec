# Metacompiler Entity Model

**Status:** Conceptual
**Version:** 0.9-candidate

This document defines the **conceptual model** of the Polyarray metacompiler entities and their relationships. It describes what entities exist and how they relate, not the exact field names or IR shapes.

**For canonical field names and derivation rules:** See `annotation-fields.md`.
**For IR shape (dict-of-dicts representation):** See `derivation-registry.md`.

---

## Entity Overview

Fourteen entities form the conceptual model:

| Entity | What It Is | Multiplicity |
|--------|-----------|--------------|
| **Library** | Semantic bundle of operations | Few (blas, lapack, fft) |
| **Operation** | Logical operation with semantics | ~50-100 |
| **Variant** | Concrete ABI function | ~200-400 |
| **DType** | Data type with language representations | 12 (bool, i8-i64, u8-u64, f32, f64, c64, c128) |
| **Interface** | ABI contract for a library | 2-4 per library |
| **InterfaceBinding** | FFI signatures for an interface | Per operation × interface |
| **Protocol** | Lifecycle and state management pattern | ~5-20 |
| **Method** | User-facing Array API method | ~30-50 |
| **Provider** | Implementation unit mapping modules to native libraries | ~5-15 |
| **NativeLibrary** | Physical native library artifact | ~5-15 |
| **Substrate** | Language idioms and type mappings | 1 per language |
| **Language** | Target programming language | ~10 |
| **Binding** | FFI mechanism for a language | 1-3 per language |
| **Platform** | Runtime constraints | ~3 (native, wasm, embedded) |

**Derivation scopes:** The derivation registry operates on five entity types: DTYPE, PROTOCOL, OPERATION, VARIANT, METHOD. Other entities (Library, Provider, NativeLibrary, Substrate, Language, Binding, Platform, Interface, InterfaceBinding) are configuration-only and do not have derived fields computed by the registry. See `derivation-registry.md` for scope details.

---

## Static Specification vs. Runtime State

The metacompiler specification defines the **static shape** of entities, not their runtime execution state.

**What the spec defines:**
- The **structure** of entities (fields, relationships, constraints)
- The **schema** of what a ProtocolHandle, Variant, or Method contains
- The **derivation rules** that compute properties from annotations
- The **types** and **interfaces** that generated code will implement

**What the spec does NOT define:**
- **Runtime state:** Actual memory addresses, thread counts, live handle instances
- **Execution state:** Current values of variables, call stacks, active resources
- **Concrete instances:** A specific `cublasLtHandle_t` with value `0x7f8a4c003210`

**The IR is stateless:** It describes structure, not execution. The intermediate representation (IR) produced by the metacompiler contains:
- Entity schemas (what fields exist)
- Derived properties (computed from annotations)
- Relationships between entities
- Rules for code generation

The IR does **not** contain runtime state. It is a static blueprint that the code generator uses to produce executable code.

**Examples:**

| Entity | Static Specification (in IR) | Runtime State (in generated code) |
|--------|-------------------------------|-----------------------------------|
| **ProtocolHandle** | Describes what a handle IS: `{ name: "handle", c_type: "cublasLtHandle_t", visibility: "public" }` | An actual handle instance: `handle: cublasLtHandle_t = 0x7f8a4c003210` |
| **Protocol phase** | Defines the Create phase: `{ type: "Create", handles: ["handle"], may_fail: true }` | Execution of create: `cublasLtCreate(&handle)` returns status `CUBLAS_STATUS_SUCCESS` |
| **Variant** | ABI signature: `{ c_name: "cblas_sdot", parameters: [...], return_type: "float" }` | Function pointer at runtime: `cblas_sdot @ 0x7f8a4b8e2340` |
| **Operation availability** | Provider declares: `{ blas.dot: "available" }` | Loaded library provides symbol `cblas_sdot` at runtime |
| **Threading protocol** | Spec says: `{ phases: [MutateGlobal], handles: [] }` | Actual thread count: `openblas_set_num_threads(8)` sets global state to 8 threads |

**Why this distinction matters:**

1. **Separation of concerns:** The metacompiler reasons about structure. The generated code manages runtime state.
2. **Reproducibility:** The same annotations always produce the same IR, regardless of execution environment.
3. **Type safety:** Static schema validation happens at generation time; runtime validation happens in generated code.
4. **Debugging clarity:** IR bugs are schema/derivation errors. Runtime bugs are in generated code or native libraries.

**Concrete example - ProtocolHandle:**

The spec defines:
```yaml
handles:
  - name: handle
    c_type: cublasLtHandle_t
    visibility: public
```

This produces IR (static shape):
```python
{
  "name": "handle",
  "c_type": "cublasLtHandle_t",
  "visibility": "public",
  "thread_safety": {"usage": "externally_synchronized"}
}
```

The generated Rust code contains runtime state:
```rust
pub struct CublasLtContext {
    handle: cublasLtHandle_t,  // Runtime value: 0x7f8a4c003210 (example)
}

impl CublasLtContext {
    pub fn new() -> Result<Self, CublasError> {
        let mut handle = std::ptr::null_mut();
        unsafe { cublasLtCreate(&mut handle) }?;  // Runtime call
        Ok(Self { handle })
    }
}
```

The IR describes the **shape** (what fields exist, what types they have). The generated code holds the **state** (actual values during execution).

---

## Entity Definitions

### DType

A **DType** is a data type with language-specific representations and properties.

```yaml
dtype:
  name: DType               # Canonical name: "f32", "f64", "c64", "c128", etc.
  size: int                 # Size in bytes (4, 8, 16)
  alignment: int            # Memory alignment requirement
  groups: list[string]      # Group memberships: ["float", "real", "ordered", "numeric"]

  # Language-specific type mappings (derived per target)
  rust_type: string         # "f32", "Complex<f32>", etc.
  rust_vec_type: string     # "Vec<f32>", "Vec<Complex<f32>>", etc.
  rust_ptr_type: string     # "*const f32", "*const Complex<f32>", etc.
  rust_mut_ptr_type: string # "*mut f32", "*mut Complex<f32>", etc.
  storage_variant: string   # "F32", "C64", etc. (enum variant name)

  python_numpy: string      # "np.float32", "np.complex64", etc.
  python_ctype: string      # "c_float", "c_double", etc.
  python_cffi: string       # "float", "double", etc.
  python_struct_format: string  # "f", "d", etc.

  go_type: string           # "float32", "complex64", etc.
  go_cgo_type: string       # "C.float", "C.double", etc.

  c_type: string            # "float", "double", "_Complex float", etc.
  zig_type: string          # "f32", "f64", "Complex(f32)", etc.

  # Boolean properties (derived)
  is_complex: bool          # dtype in (c64, c128)
  is_float: bool            # dtype in (f32, f64)
  is_integer: bool          # dtype in integer group
  is_bool: bool             # dtype == bool
  is_signed: bool           # dtype in signed_int group
  is_unsigned: bool         # dtype in unsigned_int group
  is_ordered: bool          # dtype in ordered group
  is_numeric: bool          # dtype in numeric group
  is_real: bool             # dtype in real group
  blas_supported: bool      # dtype in (f32, f64, c64, c128)

  # Identity values for reductions (derived, language-specific)
  dtype_min: string | None  # Minimum representable value expression (null for complex dtypes c64, c128)
  dtype_max: string | None  # Maximum representable value expression (null for complex dtypes c64, c128)
  zero_literal: string      # Language-specific zero literal
  one_literal: string       # Language-specific one literal
```

**Note:** Language-specific fields (rust_type, python_ctype, go_type, etc.) are only present when `@target.language` matches. For example, `rust_type` is only present when generating Rust code.

**Examples:**

| DType | Size | Groups | Rust Type | Python NumPy | Go Type |
|-------|------|--------|-----------|--------------|---------|
| `f32` | 4 | float, real, ordered, numeric | `f32` | `np.float32` | `float32` |
| `f64` | 8 | float, real, ordered, numeric | `f64` | `np.float64` | `float64` |
| `c64` | 8 | complex, numeric | `Complex<f32>` | `np.complex64` | `complex64` |
| `c128` | 16 | complex, numeric | `Complex<f64>` | `np.complex128` | `complex128` |
| `i32` | 4 | signed_int, integer, real, ordered, numeric | `i32` | `np.int32` | `int32` |
| `bool` | 1 | ordered | `bool` | `np.bool_` | `bool` |

**Key insight:** DTypes are first-class entities enriched per generation target. Each DType has ~25 derived fields computed by DTYPE-scope derivations. Language-specific type mappings flow through derivations, never through hardcoded template conditionals.

**Invariant:** DTypes exist independently of operations. Operations reference dtypes via `variant.dtype`, but dtype entities define language mappings globally.

**Relationship to Variants:** A Variant specifies `dtype: f32`, which references the canonical DType entity. The Variant inherits all dtype-derived properties (is_complex, rust_type, etc.) via `@dtype.` queries.

### DType Lifecycle

DTypes are loaded from:
- **Core facts**: `_resources/dtypes/core.yml` (name, size, alignment, groups)
- **Derived fields**: Computed by DTYPE-scope derivations during enrichment (rust_type, python_numpy, etc.)

This differs from operation annotations because dtypes are schema-level primitives, not domain annotations. DType primitives live in their own dedicated location rather than in `annotations/*.yml` because:

1. DTypes define the fundamental type system for the entire metacompiler
2. DTypes are referenced by all domains (operations, methods, protocols)
3. Each dtype requires ~25 language-specific derived fields computed per generation target

Language-specific type mappings (e.g., rust_type, python_numpy) are **never stated in YAML**. They are always computed by derivations based on the `@target.language` configuration, ensuring type mappings stay synchronized with language substrates.

---

### Library

A **Library** is a named collection of related operations with shared conventions.

```yaml
library:
  name: string           # "blas", "lapack"
  version: string        # API version being described
  operations: Operation[]
```

**Examples:** BLAS (Basic Linear Algebra Subprograms), LAPACK (Linear Algebra PACKage)

**Invariant:** Each Operation belongs to exactly one Library.

---

### Operation

An **Operation** is a logical computation with defined semantics, independent of data type or ABI.

```yaml
operation:
  name: string           # "dot", "gemm", "gesv"
  library: string        # Library standard: "blas", "lapack", "fft"
  description: string    # What it computes
  level: int             # BLAS level (1, 2, 3) or null for LAPACK
  pattern: enum          # reduction, transform, matrix_vector, matrix_matrix, solve
  variants: Variant[]    # Concrete implementations

  # Semantic contract (future expansion; not part of the canonical field set yet)
  inputs: Parameter[]    # Logical inputs
  outputs: Parameter[]   # Logical outputs
  preconditions: Predicate[]  # What must hold

  # Required primitives for testing/benchmarking (see annotation-fields.md)
  matrix_shape: string   # Matrix dimensions if applicable: "m,n" for level-2
  layout_mode: enum      # Memory layout: standard | packed | banded | diagonal (default: standard)

  # Derived benchmark fields (computed from pattern metadata in schema/types.yml)
  bench_complexity: string        # Algorithmic complexity class: linear, quadratic, cubic, etc.
  bench_dimensions: list[string]  # Required dimension names for benchmarking
  bench_size_progression: list[int]  # Default benchmark sizes
  bench_flops_formula: string     # FLOPS calculation formula   
```

**Examples:**
- `dot`: Inner product of two vectors → scalar
- `gemm`: General matrix-matrix multiply
- `gesv`: Solve linear system Ax = B

**Key insight:** An Operation describes *what*, not *how*. The Variant describes *how*.

**Invariant:** Each Operation belongs to exactly one Library.

**Name uniqueness invariants:**
- **Operation names are globally unique across all libraries.** There is no `blas.dot` vs `lapack.dot` - just `dot`.
- This allows Method references (`method.operation: "dot"`) to be unambiguous without library qualification.
- If a future library needs an operation with the same name, use a qualified form (e.g., `sparse_dot` not `dot`).
- Variant names are globally unique (C ABI requires this - `cblas_sdot` can't collide with anything).

---

### Variant

A **Variant** is a concrete ABI function implementing an Operation for specific types.

```yaml
variant:
  name: string           # "cblas_sdot", "cblas_ddot", "cblas_cdotu_sub"
  operation: Operation   # Parent operation
  dtype: DType           # Primary data type

  # ABI contract
  c_name: string         # C symbol name
  parameters: AbiParameter[]  # Exact C signature (see note below)
  return_type: Type      # C return type

  # Classification (computed, not specified)
  # See annotation-fields.md for canonical derived field names
  supported: bool        # Can standard templates handle this?
  test_shape: string     # Test pattern: scalar_reduction, matrix_multiply, etc.
  is_complex: bool       # Whether dtype is complex
```

**Note on `parameters` vs `params`:** The conceptual model uses `parameters: AbiParameter[]` to describe the C signature. During loading, this is normalized to `params: dict[name → {role, type, for, ...}]` for use by derivations. See `derivation-registry.md` for the enriched IR shape.

**Examples:**
- `cblas_sdot` - dot product for float32
- `cblas_ddot` - dot product for float64
- `cblas_cdotu_sub` - dot product for complex64 (output via pointer)

**Invariant:** Every Variant maps to exactly one Operation.

**Invariant:** `variant.dtype` must be consistent with `variant.parameters`.

---

### Interface

An **Interface** is a named ABI contract for accessing operations within a library. Different interfaces for the same library provide different symbol names, calling conventions, and parameter sets.

**Canonical identity:** Interfaces are uniquely identified by `<library>/<name>` (e.g., `blas/cblas`, `lapack/fortran_lapack`).

```yaml
interface:
  id: "lapack/fortran_lapack"  # Primary key
  library: lapack
  name: fortran_lapack
  abi:                         # ABI-specific details (Fortran interfaces)
    mangling: lowercase_underscore
    integer_model: inherit     # lp64 | ilp64 | inherit from native library
```

**Examples:**

| Interface ID | Symbol Pattern | Notes |
|--------------|----------------|-------|
| `blas/cblas` | `cblas_dgemm` | C calling convention |
| `blas/fortran_blas` | `dgemm_` | Fortran calling convention |
| `lapack/lapacke` | `LAPACKE_dgesv` | C interface with `matrix_layout` |
| `lapack/fortran_lapack` | `dgesv_` | Fortran interface, column-major only |
| `fft/fftw3` | `fftw_plan_dft_1d` | FFTW3 plan-execute model |
| `fft/vdsp` | `vDSP_fft_zripD` | Apple Accelerate vDSP |

**Key insight:** Interfaces differ along multiple axes: symbol naming, calling convention (by-value vs by-pointer), parameter set (e.g., `matrix_layout` present or absent), return convention (return value vs output parameter), and ABI details (mangling, integer width).

**See:** `interfaces.md` for complete interface specification including Fortran ABI variants.

---

### InterfaceBinding

An **InterfaceBinding** provides FFI signatures for operations on a specific interface.

**Canonical document shape** (all InterfaceBinding YAMLs MUST use this envelope):

```yaml
# interface_bindings/lapack/lapacke/driver.yml
interface_binding:
  interface_id: "lapack/lapacke"   # References interface by canonical ID
  operations:
    <op_name>:
      kind: signature              # Default; or "recipe" for lifecycle APIs
      variants:
        <variant_name>:
          c_name: string
          dtype: DType
          return_type: CType
          params: [...]
```

**Relationship to Operations:**
- Operations describe *what* a computation does (semantics)
- InterfaceBindings describe *how* to call it on a specific interface (FFI)
- This decoupling allows the same operation to be available via different interfaces

**Relationship to Providers and NativeLibraries:**
- Providers reference NativeLibraries for their module implementations
- NativeLibraries declare which interface(s) they provide per library
- During availability computation, the pipeline matches operation interface requirements to NativeLibrary-provided interfaces
- Matching supports direct match (same interface) or adapted match (via interface adapters)

**Example:**

The same logical operation (`gesv` - solve linear system) has different bindings:

```yaml
# interface_bindings/lapack/lapacke/driver.yml
interface_binding:
  interface_id: "lapack/lapacke"
  operations:
    gesv:
      variants:
        sgesv:
          c_name: LAPACKE_sgesv
          dtype: f32
          return_type: lapack_int    # Returns info code
          params:
            matrix_layout: {type: int, role: layout}
            n: {type: lapack_int, role: dimension}
            # ...

# interface_bindings/lapack/fortran_lapack/driver.yml
interface_binding:
  interface_id: "lapack/fortran_lapack"
  operations:
    gesv:
      variants:
        sgesv:
          c_name: sgesv_
          dtype: f32
          return_type: void          # Info via output param
          params:
            n: {type: lapack_int*, role: dimension}  # By pointer
            # ... no matrix_layout param
            info: {type: lapack_int*, role: output_scalar}
```

**Invariant:** InterfaceBindings are keyed by `interface_id` + operation name.

**See:** `interfaces.md` for complete interface binding specification including binding kinds and adapters.

---

### Protocol

A **Protocol** defines lifecycle and state management patterns for native library resources (handles, contexts, descriptors).

```yaml
protocol:
  name: string           # "openblas_threading", "cublaslt_matmul"
  description: string    # What resource this manages

  # Handle definitions
  handles:               # List of handles this protocol manages
    - name: string       # "handle", "descriptor", "layout"
      c_type: string     # "cublasLtHandle_t"
      visibility: enum   # public | internal
      parent: string?    # Parent handle name (for nested handles)
      thread_safety:
        usage: enum      # thread_safe | single_threaded | externally_synchronized

  # Lifecycle phases
  phases:                # Ordered list of lifecycle phases
    - type: enum         # Create | Use | Configure | Consume | Query | MutateGlobal
      handles: [string]  # Which handles this phase affects
      may_fail: bool     # Whether this phase can fail
      failure_mode: string?  # Error category if may_fail
      ignore_errors: bool?   # For Consume: ignore destruction errors

  # Derived fields (computed by derivation registry)
  # See annotation-fields.md for canonical derived field names
  protocol_shape: string     # "query", "global_state", "raii_type", "session_with_children"
  needs_raii: bool           # Whether wrapper needs RAII pattern
  needs_destroy_checked: bool # Whether explicit destroy_checked() needed
  public_handles: list       # Handles exposed in public API
  error_modes: list          # Collected failure modes
```

#### ViewTransform

A **ViewTransform** is a first-class entity defining how view operations (slice, transpose, reshape, broadcast, reverse) compute output shape, strides, and offset at runtime. Unlike Protocols (which manage handles), ViewTransforms describe pure computations with no side effects.

```yaml
view_transform:
  key: Identifier            # "slice_along_axis", "transpose", "reshape_contiguous"
  description: string        # Human-readable description

  # Primitive fields (stated in YAML)
  category: enum             # slice | transpose | reshape | broadcast | reverse | squeeze | expand
  preserves_contiguity: bool # Can output be contiguous if input is?
  may_alias: bool            # Does output share memory with input?
  requires_validation: bool  # Must validate inputs at runtime?

  # Layout constraints (which memory orders this transform supports)
  supported_layouts:
    - layout: enum           # row_major | column_major | any
      algorithm: Identifier  # Key into runtime.yml algorithms

  # Input/output signature (for validation and stencil dispatch)
  inputs:                    # Required input facts
    - name: Identifier       # "shape", "strides", "axis", "start", "stop", "step"
      type: RuntimeType      # See RuntimeType enum in schema
  outputs:                   # Computed output facts
    - name: Identifier       # "new_shape", "new_strides", "new_offset"
      type: RuntimeType      # int | bool | string | int[] | bool[] | int[][] | array | any

  # Derived fields (computed by derivation registry)
  algorithm_key: Identifier  # Resolved from (key, target.layout_order)
  validation_algorithm: Identifier | null  # If requires_validation, key for validation
```

**Resolution rule:** Given `method.transform = "slice_along_axis"` and `backend.layout_order = "row_major"`, the derivation registry resolves:
1. Look up `view_transforms["slice_along_axis"]`
2. Find entry in `supported_layouts` where `layout` matches `backend.layout_order` (or `any`)
3. Set `algorithm_key` to the matching `algorithm` field
4. If `requires_validation`, resolve `validation_algorithm` similarly

**Design invariant:** ViewTransforms NEVER switch on the transform name in derivations or templates. The `category` field enables any necessary behavioral distinctions, and `algorithm_key` is the only value templates use for dispatch.

**Example:**
```yaml
# In _resources/schema/types.yml (view_transforms section)
# Algorithms defined in _resources/schema/runtime.yml
slice_along_axis:
  description: "Extract a slice along a single axis"
  category: slice
  preserves_contiguity: false  # Slicing generally breaks contiguity
  may_alias: true              # Output views same memory
  requires_validation: true    # Must check bounds
  supported_layouts:
    - layout: any
      algorithm: slice_along_axis_generic
  inputs:
    - { name: shape, type: "int[]" }
    - { name: strides, type: "int[]" }
    - { name: axis, type: int }
    - { name: start, type: int }
    - { name: stop, type: int }
    - { name: step, type: int }
  outputs:
    - { name: new_shape, type: "int[]" }
    - { name: new_strides, type: "int[]" }
    - { name: new_offset, type: int }
```

**Relationship to Operations:**
- Protocols are **independent** of Operations - they describe resource management, not computations
- An Operation may **reference** a Protocol if it requires handle setup (e.g., cuBLASLt operations reference the matmul protocol)
- Most BLAS operations are protocol-less (query semantics: pure read, no handles)

**Multi-handle protocols:** Complex native libraries like cuBLASLt require multiple handles with dependencies:
- Library handle (parent)
- Operation descriptors (children of library handle)
- Layout descriptors (may outlive operation descriptors)
- Algorithm heuristics (temporary)

The `handles` list with `parent` references forms a dependency graph. Nested cleanup rule: destroy in reverse topological order of the dependency graph.

**Examples:**
- `openblas_threading` - Global thread count management (MutateGlobal)
- `mkl_threading` - MKL-specific threading (similar pattern)
- `cublaslt_matmul` - cuBLASLt matrix multiply with descriptors

**Invariants:**
- Handle names are unique within a protocol
- If `handle.parent` is set, the parent must exist in the same protocol
- Create phases must precede Use/Configure/Consume phases for each handle
- Consume phases occur at most once per handle

**See also:** `protocol-algebra.md` for well-formedness rules and phase semantics.

---

### Method

A **Method** is a user-facing Array API function that maps to zero or more BLAS/LAPACK operations.

```yaml
method:
  name: string           # "dot", "solve", "matmul"
  description: string    # What it computes
  operation: string?     # Backing operation name (reference, not containment)

  # Semantic contract
  preconditions: Predicate[]  # What must hold (lengths_equal, is_matrix, etc.)
  params: Parameter[]         # Method parameters
  result: ResultSpec          # Return type specification

  # Derived fields (computed by derivation registry)
  # See annotation-fields.md for canonical derived field names
  preconditions_facts: list   # Renderable precondition facts
  method_params: list         # Parameter facts with kinds
  result_facts: dict          # Result facts (kind, dtype_from, etc.)
  blas_op: dict?              # BLAS variant mapping
  call_pattern: dict          # How to call BLAS layer
```

**Key difference from Variant:**

| Aspect | Variant | Method |
|--------|---------|--------|
| Relationship | Structural containment (Operation → Variant) | Reference (Method → Operation) |
| Access pattern | `@parent.` prefix | `@resolved.` prefix |
| Source | `annotations/*.yml` | `spec/array.yml` |

**Examples:**
- `dot` - Inner product (maps to BLAS dot)
- `solve` - Linear system solver (maps to LAPACK gesv)
- `norm` - Vector/matrix norm (maps to BLAS nrm2 or LAPACK lange)
- `shape` - View operation (no backing operation)

**Invariants:**
- If `method.operation` is set, it must reference a valid Operation name (globally unique, no library qualifier needed).
- **Method names are unique within `spec/array.yml`.** A method named `dot` can only appear once.
- A Method may have the same name as its backing Operation (`method.dot` → `operation.dot`) but this is not required (`method.solve` → `operation.gesv`).

**Reference resolution:** During IR normalization, `operation: "dot"` is resolved to a direct reference stored in `_resolved_operation`. This allows METHOD-scope derivations to access the operation's enriched fields via `@resolved.operation.*`.

---

### Provider

A **Provider** is an implementation unit that maps modules (blas, lapack, fft) to NativeLibraries. Providers are the primary composition unit for PackageSpecs.

```yaml
provider:
  name: string           # "openblas-linalg", "mkl-full", "blis-blas"

  # What modules this provider covers
  modules: [string]      # ["blas", "lapack"] or just ["blas"]

  # Native library dependencies
  native_deps:
    - library: NativeLibrary  # Reference to NativeLibrary
      purpose: string         # "blas", "lapack", "threading"

  # Operation availability (what this provider actually provides)
  availability:
    blas:                # Per-module availability
      dot: {f32: true, f64: true, c64: true, c128: true}
      gemm: {f32: true, f64: true, c64: true, c128: true}
    lapack:
      gesv: {f32: true, f64: true, c64: true, c128: true}
```

**Examples:**
- `openblas-linalg`: Provides blas+lapack via OpenBLAS native library
- `mkl-full`: Provides blas+lapack+fft via MKL native library
- `blis-blas`: Provides only blas via BLIS native library
- `pocketfft`: Provides only fft via PocketFFT native library

**Provider vs NativeLibrary:**

| Aspect | Provider | NativeLibrary |
|--------|----------|---------------|
| **What** | Logical implementation unit | Physical artifact |
| **Maps** | Modules to native libraries | Interfaces to symbols |
| **Availability** | Operation-level coverage | Interface-level capability |
| **Composition** | Combined in PackageSpec | Referenced by Provider |

**Invariants:**
- Each module in `modules` must have corresponding availability declarations
- All `native_deps` must be valid NativeLibrary references
- Provider names are globally unique

**See:** `packaging.md` for Provider configuration schema and composition rules.

---

### NativeLibrary

A **NativeLibrary** is a physical native library artifact that provides BLAS/LAPACK implementations.

```yaml
native_library:
  name: string           # "openblas", "mkl", "blis", "accelerate"

  # What interfaces this library provides
  interfaces:
    - id: "blas/cblas"
      headers: ["cblas.h"]
    - id: "lapack/lapacke"
      headers: ["lapacke.h"]

  # Integer model (critical for FFI correctness)
  integer_model: lp64 | ilp64 | detect

  # Platform availability
  platforms: [string]    # ["linux-x86_64", "darwin-arm64", ...]

  # Linking information
  link_name: string      # Library name for linker: "openblas", "mkl_rt"
```

**Integer Model (ILP64 vs LP64)**

BLAS libraries use an integer type (`blasint`) for array dimensions and strides. This integer can be either 32-bit (LP64) or 64-bit (ILP64). Mismatches cause silent data corruption, stack smashing, and crashes.

| Value | `blasint` Size | Typical Usage |
|-------|----------------|---------------|
| `lp64` | 32-bit (`int`) | Default for most BLAS builds; arrays limited to 2^31 elements per dimension |
| `ilp64` | 64-bit (`long long`) | Required for arrays > 2^31 elements; MKL with `-DMKL_ILP64`, OpenBLAS with `INTERFACE64=1` |
| `detect` | Runtime detection | Probe library symbols or preprocessor defines at build time |

**Platform-NativeLibrary Compatibility Validation**

| NativeLibrary Integer Model | Platform | Result |
|-----------------------------|----------|--------|
| ILP64 (64-bit BLAS integers) | WASM32 (32-bit pointers) | ERROR |
| ILP64 | Any 32-bit platform | ERROR |

**Concrete type mappings based on integer_model:**

| `integer_model` | `blasint` C Type | Rust FFI | Python ctypes | Go cgo |
|-----------------|------------------|----------|---------------|--------|
| `lp64` | `int` (32-bit) | `c_int` | `c_int` | `C.int` |
| `ilp64` | `long long` (64-bit) | `c_longlong` | `c_longlong` | `C.longlong` |

**Examples:**
- OpenBLAS: Open-source, provides BLAS + LAPACK via cblas/lapacke interfaces
- MKL: Intel's implementation, provides multiple interface variants
- Accelerate: macOS-only, provides cblas/clapack interfaces

**See:** `packaging.md` for NativeLibrary configuration schema.

---

### Substrate

A **Substrate** defines how abstract concepts render to a specific language's idioms.

```yaml
substrate:
  name: string           # "rust", "python", "go"

  # Type mappings (required)
  type_mappings:
    f32: f32             # Language-specific type for f32
    f64: f64             # Language-specific type for f64
    c64: "Complex<f32>"  # Language-specific type for c64
    c128: "Complex<f64>" # Language-specific type for c128
    blasint: c_int       # Language-specific type for blasint (LP64 or ILP64)

  # Conventions
  naming:
    functions: snake_case
    types: PascalCase
    constants: SCREAMING_CASE

  # Error handling pattern
  errors:
    style: result_type | exceptions | error_return
    precondition: 'assert!({cond}, "{msg}")'

  # Memory model
  memory:
    pattern: ownership | gc | manual | arena
```

**Type Mappings:**

The `type_mappings` field is a **required** map from abstract data types to language-specific type names:

```yaml
# Example: Rust substrate
type_mappings:
  f32: f32
  f64: f64
  c64: "Complex<f32>"
  c128: "Complex<f64>"
  blasint: c_int

# Example: Python substrate
type_mappings:
  f32: float32
  f64: float64
  c64: complex64
  c128: complex128
  blasint: int32

# Example: Go substrate
type_mappings:
  f32: float32
  f64: float64
  c64: complex64
  c128: complex128
  blasint: int32
```

Templates access type mappings via `target.substrate.type_mappings[dtype]`:

```jinja2
{# Rust template #}
impl Array<{{ target.substrate.type_mappings[dtype] }}> {
    pub fn dot(&self, other: &Self) -> {{ target.substrate.type_mappings[dtype] }} { ... }
}

{# Python template #}
def dot(self, other: Array) -> np.{{ target.substrate.type_mappings[self.dtype] }}:
    ...
```

**Why type_mappings instead of filter functions:**
- **Pure data:** No Python code needed; adding a language = adding YAML + templates
- **Explicit:** Type mappings are visible in substrate config, not hidden in filter functions
- **Extensible:** New types (e.g., f16, bf16) = add one line to substrate config

**The rule:** Language determines base Substrate. Binding may apply modifiers.

```
Substrate = base_substrate(Language) + modifiers(Binding, Platform)
```

**Example modifiers:**
- PyO3 binding → memory pattern becomes `rust_managed` (Rust owns, Python borrows)
- WASM platform → no threading primitives available

---

### Language

A **Language** is a target programming language. Each Language has exactly one base Substrate.

```yaml
language:
  name: string           # "rust", "python", "go"
  substrate: Substrate   # Base substrate for this language
```

**Examples:** Rust, Python, Go, Java, C, TypeScript, Zig

The substrate lives in `languages/{name}/config.yml`. Language is implicit in directory structure.

---

### Binding

A **Binding** is an FFI mechanism. It adds capabilities and may modify the substrate.

```yaml
binding:
  name: string           # "ctypes", "pyo3", "cgo", "panama"
  language: Language     # Which language

  # FFI characteristics
  mechanism: enum        # dynamic_load, static_link, extension, wasm
  call_style: enum       # direct, wrapped, generic_dispatch

  # Substrate modifications (optional)
  substrate_modifiers:
    memory_pattern: string?  # Override memory pattern
    # ... other overrides

  # Capability constraints
  capabilities:
    supports_complex: bool
    supports_output_params: bool

  layout_policy: enum?     # strict | copy_on_demand | auto (optional override)
```

**Call Styles:**

| Style | Description | Example |
|-------|-------------|---------|
| `direct` | Array calls raw FFI | `CBlas.sdot(n, x, 1, y, 1)` |
| `wrapped` | Array calls simplified wrappers | `sdot(x, y)` |
| `generic_dispatch` | Array calls generic dispatcher | `blas::dot(&x, &y)` |

**Concrete bindings:**

| Binding | Language | Mechanism | Call Style | Substrate Modifier |
|---------|----------|-----------|------------|-------------------|
| ctypes | Python | dynamic_load | wrapped | — |
| pyo3 | Python | extension | generic_dispatch | memory: rust_managed |
| unsafe-ffi | Rust | static_link | generic_dispatch | — |
| cgo | Go | static_link | wrapped | — |
| panama | Java | dynamic_load | direct | memory: arena |
| wasm | TypeScript | wasm | wrapped | — |

---

### Platform

A **Platform** is an **explicit** entity that constrains what native libraries and features are available.

**Status:** Platform is always explicit in the GenerationTarget. This is required because platform constraints materially affect code generation:
- WASM requires different memory management and has no threading
- Embedded targets have allocation limits and may lack filesystem
- Platform determines which NativeLibraries are valid choices

```yaml
platform:
  name: string           # "native", "wasm", "embedded"

  constraints:
    has_threads: bool
    has_filesystem: bool
    pointer_width: int   # 32 or 64
    max_allocation: int? # bytes, for embedded

  # Hardware capabilities affecting dtype support
  hardware:
    has_f16: bool        # Native float16 (ARM, CUDA, Apple Silicon)
    has_bf16: bool       # Bfloat16 (newer x86, ARM, TPUs)
    f16_mode: native | emulated | unavailable

  native_library_filter: [NativeLibrary]  # Only these native libraries work
```

**Hardware dtype support:**

| Platform | f16 | bf16 | Notes |
|----------|-----|------|-------|
| native (x86) | emulated | native (AVX-512 BF16) | f16 via software, bf16 on Zen4/Sapphire Rapids |
| native (ARM) | native | native | Apple Silicon, recent ARM |
| native (CUDA) | native | native | Tensor cores, Ada Lovelace+ |
| wasm | unavailable | unavailable | No SIMD f16/bf16 support |
| embedded | varies | varies | Hardware-dependent |

**Why this matters:** BLAS doesn't have f16/bf16 variants, but SLEEF and custom kernels might. Platform constraints affect which dtypes can be offered without performance-killing emulation.

**Concrete platforms:**

#### `native` (default)

Full desktop/server environment. All native libraries available.

| Constraint | Value |
|------------|-------|
| has_threads | true |
| has_filesystem | true |
| pointer_width | 64 (usually) |
| NativeLibraries | openblas, mkl, blis, accelerate, mock |

#### `wasm` (WebAssembly)

Browser or Node.js WASM runtime. Currently implemented for TypeScript.

| Constraint | Value |
|------------|-------|
| has_threads | false (SharedArrayBuffer requires COOP/COEP headers) |
| has_filesystem | false |
| pointer_width | 32 |
| NativeLibraries | zig-blas (pure Zig BLAS compiled to WASM) |

**How TypeScript WASM works:**

1. `blas-wasm.c` - Pure C BLAS implementations (no external deps)
2. `build.zig` - Zig build system compiles C to `wasm32-wasi`
3. `blas.ts` - TypeScript loads WASM, manages memory, exports typed wrappers
4. Result: `blas::dot(x, y)` runs entirely in browser

```
blas-wasm.c  ──(zig build)──>  blas.wasm  ──(JS loader)──>  TypeScript API
```

**WASM constraints that affect generation:**
- No dynamic linking → must statically compile BLAS
- 32-bit pointers → different memory layout
- No threads → no multi-threaded BLAS (unless SharedArrayBuffer enabled)
- Limited stack → some LAPACK routines may fail

#### `embedded` (future)

Microcontroller or bare-metal. Not yet implemented.

| Constraint | Value |
|------------|-------|
| has_threads | false |
| has_filesystem | false |
| pointer_width | 32 |
| max_allocation | ~64KB typical |
| NativeLibraries | blis-tiny (subset), manual implementations |

**Default:** If Platform is not specified in the generation command, use `native`. The platform is still explicit in the resulting GenerationTarget - it is never inferred from other components.

---

## Entity Relationships

```
Library (1) ──────< Operation (many)
                        │
                        ├───────────────────────────────────┐
                        │                                   │ reference
                        ▼                                   │
                   Variant (many) ───references──> DType (12 canonical)
                        │                            │
                        │                            │ enriched per target
                        │                            │ (language-specific fields)
                        │                            │
                        ▲                            │
                        │ provides FFI signatures    │
                        │                            │
              InterfaceBinding (per interface)       │
                        ▲                            │
                        │ declares                   │
                        │                            │
                  Interface ←───── NativeLibrary.interfaces
                 (per library)            │
                                          │ provides interfaces
                                          ▼
                                   NativeLibrary ←───── Provider.native_deps
                                          │                    │
                                          │                    │ maps modules to
                                          │                    ▼
                                          │              Provider (per module)
                                          │                    │
                                          │                    │ composed into
                                          │                    ▼
                                          │              PackageSpec (resolved plan)
                                          │
                                          └────────< Protocol (many)
                                                            │
                                                            └───< Handle (many)

                   Method (many) ──references──> DType (result dtype)
                  (spec/array.yml)


Language (1) ───── Substrate (1)    ← base idioms
      │
      └────< Binding (1-3)          ← FFI mechanism + substrate modifiers
                  │
                  ▼
Platform ─────> constrains native libraries, features
                  │
                  ▼
         GenerationTarget = (PackageSpec, Language, Binding, Platform)
                  │
                  │ determines
                  ▼
         DType entities enriched with target-specific derived fields
```

**Three kinds of containment/reference relationships:**
- **Variant → Operation:** Structural containment (parent). Access via `@parent.`
- **Method → Operation:** Named reference. Access via `@resolved.`
- **Handle → Protocol:** Structural containment (parent). Access via `@parent.`

**Provider and NativeLibrary relationships:**
- Providers map modules to NativeLibraries (e.g., `openblas-linalg` provides blas+lapack via OpenBLAS)
- NativeLibraries declare which interfaces they provide (e.g., `blas/cblas`, `lapack/lapacke`)
- Protocols belong to NativeLibraries (e.g., OpenBLAS threading protocol)
- Protocols contain Handles (with parent/child relationships between handles)
- Operations may optionally reference a Protocol if they require resource setup

**Resolution order:**
1. Language → base Substrate
2. Binding → substrate modifiers + call_style
3. Platform → native library filter + feature constraints
4. PackageSpec → resolved providers → operation availability + protocol availability

---

## The Generation Target

Code generation requires a **Generation Target**: the tuple that determines what to produce.

```
GenerationTarget = (PackageSpec, Language, Binding, Platform)
```

**PackageSpec** is a resolved dependency plan that specifies which Providers are used for each module. The PackageSpec is resolved before the pipeline runs, ensuring that all Provider → NativeLibrary dependencies are satisfied for the target platform.

**Layers (optional, part of PackageSpec):**
- Specifies which code layers to generate: `ffi`, `wrapper`, `array`
- Defaults to `["ffi", "wrapper", "array"]` (all layers)
- Layers have dependencies: `array` requires `wrapper`, `wrapper` requires `ffi`
- CLI usage: `--layers ffi,wrapper` or `--layers array` (implicitly includes dependencies)
- See `composition.md` for complete layer documentation

**PackageSpec composition:**
- Composed from one or more Providers: `providers: [openblas-linalg]`
- Each Provider maps modules to NativeLibraries: `openblas-linalg` provides blas+lapack via OpenBLAS
- Mixed configurations: `providers: [blis-blas, openblas-lapack]`

**Examples:**
- `({providers: [openblas-linalg]}, python, ctypes, native)` → Python ctypes bindings using openblas-linalg provider (BLAS + LAPACK)
- `({providers: [openblas-linalg]}, python, pyo3, native)` → Python PyO3 extension for OpenBLAS
- `({providers: [blis-blas, openblas-lapack]}, rust, unsafe-ffi, native)` → Rust bindings using BLIS for BLAS, OpenBLAS for LAPACK
- `({providers: [mock-provider]}, typescript, wasm, wasm)` → TypeScript WASM bindings for mock provider

**Module Resolution:**

At generation time, resolve which Provider covers each operation's module:

1. Look up operation's module (e.g., `blas`, `lapack`)
2. Find Provider that covers that module in the PackageSpec
3. Provider references NativeLibrary with required interface

**Availability Resolution:**

For a given target `(PS, L, Bi, P)`:

1. **Provider coverage:** Does PackageSpec PS have a Provider that covers this module?
2. **NativeLibrary interface:** Does the Provider's NativeLibrary provide the required interface?
3. **Binding capability:** Can Binding Bi express Variant V?
4. **Platform constraint:** Does Platform P support this NativeLibrary?

```
variant_available(V, PS, L, Bi, P) =
    resolve_provider(V.operation.module, PS).covers(V.operation) AND
    provider.native_library.provides_interface(V.interface) AND
    Bi.can_express(V) AND
    P.supports(provider.native_library)
```

---

## Computed vs Specified

Some entity properties are specified in YAML. Others are computed during enrichment.

| Entity | Specified | Computed |
|--------|-----------|----------|
| Operation | name, description, inputs, outputs | tier, test_meta |
| Variant | name, c_name, parameters | supported, test_shape, is_complex |
| Method | name, operation, preconditions, params, result | preconditions_facts, blas_op, call_pattern |
| Provider | modules, native_deps | resolved_coverage |
| Binding | call_style, capabilities | - |

**Principle:** Computed properties derive from specified properties through deterministic rules defined in the derivation registry.

---

## Previously Open Questions (Resolved)

1. **Provider composition:** Providers can be composed to cover multiple modules. Each Provider maps a module to a NativeLibrary; the PackageSpec resolution ensures no module conflicts.

2. **Binding capability granularity:** Binding capabilities are explicit feature flags (e.g., `supports_complex`, `supports_output_params`, `supports_variadic_ld`, `supports_row_major`). Operations express their needs via parameter roles and derived fields; availability marks `binding_limited` when a required capability is absent. No name-based special cases are allowed.

---

## Array Representation Predicates

The Array type (defined in `spec/array.yml`) has a representation model: `(pointer, offset, shape, strides, dtype)`. **Predicates** are boolean properties computed from this representation.

### Existing Predicates

| Predicate | Definition |
|-----------|------------|
| `dense` | Memory has no gaps (elements form a contiguous block in some order) |
| `c_contiguous` | Row-major layout, no gaps, positive strides |
| `f_contiguous` | Column-major layout, no gaps, positive strides |
| `reshapable` | Dense with all positive strides (can be reshaped without copying) |

### Layout Preference Predicates

**Motivation:** When combining arrays with different memory layouts (e.g., element-wise ops, multi-array reductions), iteration order affects cache efficiency. The `c_contiguous` and `f_contiguous` predicates are too strict - a sliced view loses contiguity but may still have a preferred iteration direction.

**`c_prefer`**: The innermost axis has unit stride (stride equal to element size).
- Indicates C-order (row-major) iteration is cache-efficient
- Weaker than `c_contiguous`: doesn't require all axes be contiguous

**`f_prefer`**: The outermost axis has unit stride (stride equal to element size).
- Indicates Fortran-order (column-major) iteration is cache-efficient
- Weaker than `f_contiguous`: doesn't require all axes be contiguous

### Predicate Hierarchy

| Predicate | Implies |
|-----------|---------|
| `c_contiguous` | `c_prefer`, `dense` |
| `f_contiguous` | `f_prefer`, `dense` |
| `c_prefer` | (nothing) |
| `f_prefer` | (nothing) |

### Edge Cases

| Condition | `c_prefer` | `f_prefer` |
|-----------|------------|------------|
| 0D array | True | True |
| 1D contiguous | True | True |
| 1D strided (e.g., `[::2]`) | False | False |
| 2D C-contiguous | True | False |
| 2D F-contiguous | False | True |
| 2D transposed C-contiguous | False | True |
| Empty array (shape has 0) | stride alignment check | stride alignment check |

### Formal Definition

```python
def c_prefer(shape, strides, element_size):
    if len(shape) == 0: return True  # 0D
    if product(shape) == 0: return strides[-1] % element_size == 0  # empty
    return strides[-1] == element_size

def f_prefer(shape, strides, element_size):
    if len(shape) == 0: return True  # 0D
    if product(shape) == 0: return strides[0] % element_size == 0  # empty
    return strides[0] == element_size
```

### Usage: Layout Tendency

Layout preference predicates enable adaptive iteration order selection:

```python
def elementwise_add(a, b, out):
    # Compute tendency: positive = C-order, negative = F-order
    tendency = (a.is_c_prefer() + b.is_c_prefer()) - (a.is_f_prefer() + b.is_f_prefer())
    if tendency > 0:
        iterate_c_order(a, b, out)
    elif tendency < 0:
        iterate_f_order(a, b, out)
    else:
        iterate_c_order(a, b, out)  # default
```

This "voting" approach extends to multi-array operations: each array contributes its layout preference, and the collective tendency determines iteration order.

---

## Cross-References

- **Canonical field catalog:** See `annotation-fields.md`
- **Derivation mechanism:** See `derivation-registry.md`
- **Composition of layers:** See `composition.md`
- **How entities flow through generation:** See `pipeline.md`
- **Method facts system:** See `facts.md`
- **Type mappings per binding:** See `substrates.md`
