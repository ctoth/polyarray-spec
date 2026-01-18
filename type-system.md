# Type System

**Status:** Normative
**Version:** 0.9

This document defines the type system for the Polyarray metacompiler. It formalizes the vocabulary of valid values for all fields, enabling schema validation, typed derivations, and property-based testing.

For the **canonical field catalog** (primitives, derived fields, dependencies), see `annotation-fields.md`.

For the **derivation mechanism** (DAG execution, registry API), see `derivation-registry.md`.

**Machine-readable source:** `polyarray/_resources/schema/types.yml`

---

## Overview

The type system serves three purposes:

1. **Schema Validation** - Catch invalid enum values at YAML load time, not at generation time
2. **Derivation Totality** - Ensure every valid input to a derivation produces a valid output
3. **Testing** - Enable exhaustive and property-based testing via domain enumeration

**Core insight:** Derivations are total functions over well-defined domains. By restricting inputs to valid enums, derivations cannot fail for well-formed specs.

---

## Type Categories

| Category | Definition | Validation Time |
|----------|------------|-----------------|
| **Enum** | Fixed set of valid string/int values | YAML load |
| **Structured Enum** | Enum where each value has typed properties | YAML load |
| **Refinement** | Base type with constraints | YAML load + enrichment |
| **Alias** | Alternative spellings that normalize to canonical form | YAML load |
| **Derived** | Computed by derivation registry (not stated) | Enrichment output |

---

## Structured Enum Values

Some enums require more than just a value - they need properties that vary per value. Rather than maintaining separate mappings for each property (which leads to duplication and inconsistency), we use **structured enum values**.

### The Pattern

```yaml
# WRONG - separate mappings that must stay in sync
ParamRole:
  values: [input_array, output_array, stride, ...]
  wrapper_visibility_by_role:
    hidden: [stride, dimension, leading_dim, layout]
    exposed: [input_array, output_array, ...]

# RIGHT - properties on each value
ParamRole:
  values:
    input_array:
      wrapper_visibility: exposed
      is_array: true
      mutability: read
    stride:
      wrapper_visibility: hidden
      is_array: false
      mutability: read
```

### Benefits

1. **Single source of truth** - Each role's properties are defined once, together
2. **No sync issues** - Cannot forget to add a role to one of many mappings
3. **Extensible** - Adding a new property is one change per role, not a new mapping

---

## Enum Types

This section catalogs all enum types organized by domain. Each enum is the canonical source of truth - validation MUST reject values not in these sets.

### Operation Domain

#### `Level`

**Scope:** `operation.level`
**Base type:** `int`
**Nullable:** Yes (null for non-BLAS operations)

| Value | Description |
|-------|-------------|
| `1` | BLAS Level 1 (vector operations) |
| `2` | BLAS Level 2 (matrix-vector operations) |
| `3` | BLAS Level 3 (matrix-matrix operations) |

**Note:** Use `null` for non-BLAS operations (LAPACK, FFT, elementwise). The `module` field distinguishes operation categories when `level` is null.

---

#### `Module`

**Scope:** `operation.module`
**Nullable:** Yes

| Value | Description | Examples |
|-------|-------------|----------|
| `blas` | BLAS operations | dot, gemm, axpy |
| `lapack` | LAPACK operations | gesv, gesvd, getrf |
| `fft` | FFT operations | fft_1d, fft_2d, rfft |
| `elementwise` | Elementwise operations | exp, tanh, maximum |

**Note:** Module is used for backend resolution and tier derivation. Different backends may provide different modules.

---

#### `Library`

**Scope:** `operation.library`, `interface_binding.library`
**Nullable:** Yes

| Value | Description |
|-------|-------------|
| `blas` | BLAS operations |
| `lapack` | LAPACK operations |
| `fft` | FFT operations |

**Note:** Library is used for interface matching. Backends declare which interface they provide per library.

---

### Interface Domain

Interfaces define ABI contracts for accessing operations. See `interfaces.md` for complete specification.

#### `BlasInterface`

**Scope:** `backend.libraries.blas.interface`
**Nullable:** Yes

| Value | Description | Symbol Pattern |
|-------|-------------|----------------|
| `cblas` | C BLAS interface (standard) | `cblas_<prefix><op>` |
| `fortran_blas` | Fortran BLAS interface | `<prefix><op>_` |

---

#### `LapackInterface`

**Scope:** `backend.libraries.lapack.interface`
**Nullable:** Yes

| Value | Description | Symbol Pattern |
|-------|-------------|----------------|
| `lapacke` | LAPACKE C interface | `LAPACKE_<prefix><op>` |
| `fortran_lapack` | Fortran LAPACK interface | `<prefix><op>_` |
| `clapack` | CLAPACK interface (legacy) | `clapack_<prefix><op>` |

**Key differences:**

| Aspect | `lapacke` | `fortran_lapack` |
|--------|-----------|------------------|
| `matrix_layout` param | Yes (first param) | No (column-major only) |
| Scalar params | By value | By pointer |
| Return convention | Returns info code | Info via output param |
| Layout support | Row or column major | Column-major only |

---

#### `FftInterface`

**Scope:** `backend.libraries.fft.interface`
**Nullable:** Yes

| Value | Description | Example Symbols |
|-------|-------------|-----------------|
| `fftw3` | FFTW3 interface | `fftw_plan_dft_1d` |
| `mkl_fft` | Intel MKL FFT | `DftiCreateDescriptor` |
| `vdsp` | Apple Accelerate vDSP | `vDSP_fft_zripD` |

---

#### `AdapterTransformKind`

**Scope:** `interface_adapter.transforms[*].kind`
**Nullable:** No

| Value | Description | Applies To |
|-------|-------------|------------|
| `passing_convention` | Convert value↔pointer passing | dimension, scalar, stride roles |
| `return_mapping` | Map return value to output param | signature level |
| `layout_constraint` | Reject or require specific layout | layout role |
| `param_injection` | Add a parameter not in source | signature level |
| `param_removal` | Remove a parameter from source | layout, dimension roles |
| `string_length_injection` | Add Fortran CHARACTER lengths | option, uplo, diag, side, transpose roles |
| `type_coercion` | Change C type pattern | scalar roles |
| `enum_value_mapping` | Map CBLAS enum to Fortran char | transpose, uplo, diag, side roles |

**Key principle:** Transforms reference parameters by **role** (not name) for portability across variants.

**See:** `interfaces.md` § Adapter Transform Schema for complete config schemas.

---

#### `PassingConvention`

**Scope:** `interface_adapter.transforms[*].config.from`, `interface_adapter.transforms[*].config.to`
**Nullable:** No

| Value | Description |
|-------|-------------|
| `by_value` | Pass scalar directly (C style) |
| `by_pointer` | Pass address of scalar (Fortran style) |

---

#### `LayoutConstraintMode`

**Scope:** `interface_adapter.transforms[*].config.mode`
**Nullable:** No

| Value | Description |
|-------|-------------|
| `reject` | Reject incompatible layouts with error |
| `require` | Require specific layout, error otherwise |

---

#### `ParamInjectionPosition`

**Scope:** `interface_adapter.transforms[*].config.position`
**Nullable:** Yes
**Default:** `last`

| Value | Description |
|-------|-------------|
| `first` | Before all existing params |
| `last` | After all existing params |
| `before_string_lengths` | Before hidden string lengths (for info param) |

---

#### `AdapterCapability`

**Scope:** `interface_adapter.capabilities[*]`
**Nullable:** No

| Value | Description |
|-------|-------------|
| `column_major_only` | Cannot handle row-major layouts |
| `hidden_string_lengths` | Appends CHARACTER length args |
| `workspace_manual` | Caller must manage workspace arrays |
| `error_via_outparam` | Errors returned via info parameter |

---

#### `OperationPattern`

**Scope:** `operation.pattern`

Each pattern value carries computational metadata for deriving benchmark configuration:

| Value | Description | Complexity | FLOPS Template |
|-------|-------------|------------|----------------|
| `reduction` | Binary reduction to scalar (e.g., dot) | linear | `2 * n` |
| `unary_reduction` | Unary reduction to scalar (e.g., norm) | linear | `n` |
| `transform` | Element-wise transformation | linear | `k * n` |
| `inplace_update` | Modify in place | linear | `k * n` |
| `copy` | Copy data between arrays | linear | `n` |
| `swap` | Swap contents of two arrays | linear | `3 * n` |
| `rotation` | Apply rotation to vector pair | linear | `6 * n` |
| `matrix_vector` | Matrix-vector product | quadratic | `2 * m * n` |
| `matrix_matrix` | Matrix-matrix product | cubic | `2 * m * n * k` |
| `solve` | Linear system solution | cubic | `(2/3) * n**3 + 2 * n**2 * nrhs` |
| `factorization` | Matrix factorization | cubic | `(2/3) * n**3` |
| `decomposition` | SVD decomposition | cubic | `4 * m * n**2` |
| `eigenvalue` | Eigenvalue decomposition | cubic | `(4/3) * n**3` |
| `fft` | Complex FFT | nlogn | `5 * n * log2(n)` |
| `fft_real` | Real FFT | nlogn | `2.5 * n * log2(n)` |
| `rank_update` | Rank-k update | cubic | `n**2 * k` |
| `triangular_solve` | Triangular system solve | quadratic | `n**2` |
| `elementwise_unary` | Elementwise unary (exp, tanh) | linear | `n` |
| `elementwise_binary` | Elementwise binary with broadcast | linear | `n` |

**Metadata Fields:**

- `complexity`: Algorithmic complexity class (linear | quadratic | cubic | nlogn)
- `flops_template`: Formula for computing floating-point operations
- `dimensions`: List of dimension names required by this pattern
- `size_progression`: Default benchmark size progression based on complexity
- `test_shape`: Static TestShape value for this pattern (when deterministic)
- `test_shape_rule`: Dynamic rule when test_shape depends on variant fields (`by_return_type` | `by_inout`)
- `test_shape_map`: Mapping from return type to TestShape (used with `test_shape_rule: by_return_type`)

**Test Shape Metadata:**

Most patterns map directly to a single TestShape value. Two patterns require dynamic derivation based on variant-level fields:

| Pattern | Metadata | Description |
|---------|----------|-------------|
| `reduction` | `test_shape_rule: by_return_type` | Maps to `scalar_reduction`, `index_reduction`, or `scalar_no_return` based on return type |
| `transform` | `test_shape_rule: by_inout` | Maps to `inplace_vector` (has inout_array) or `vector_copy` (no inout_array) |
| `inplace_update` | `test_shape: inplace_vector` | Static mapping |
| `copy` | `test_shape: vector_copy` | Static mapping |
| `swap` | `test_shape: vector_copy` | Static mapping (swap uses copy fixture pattern) |
| `rotation` | `test_shape: inplace_vector` | Static mapping |
| `matrix_vector` | `test_shape: matrix_vector` | Static mapping |
| `matrix_matrix` | `test_shape: matrix_multiply` | Static mapping |
| `solve` | `test_shape: linear_solve` | Static mapping |
| `factorization` | `test_shape: factorization` | Static mapping |
| `decomposition` | `test_shape: decomposition` | Static mapping |
| `eigenvalue` | `test_shape: eigenvalue` | Static mapping |
| `fft` | `test_shape: fft_1d` | Static mapping |
| `fft_real` | `test_shape: fft_1d` | Static mapping |
| `rank_update` | `test_shape: rank_update` | Static mapping |
| `triangular_solve` | `test_shape: triangular_solve` | Static mapping |
| `unary_reduction` | `test_shape_rule: by_return_type` | Same as reduction pattern |
| `elementwise_unary` | `test_shape: vector_copy` | Static mapping |
| `elementwise_binary` | `test_shape: vector_copy` | Static mapping |

**test_shape_map for `by_return_type` rule:**

```yaml
test_shape_map:
  float: scalar_reduction
  double: scalar_reduction
  float32: scalar_reduction  # alias
  float64: scalar_reduction  # alias
  size_t: index_reduction
  int: index_reduction
  blasint: index_reduction
  void: scalar_no_return
```

**Usage:** Pattern metadata enables derivation of test shape without hardcoding per-operation or per-pattern conditionals in code.

---

#### `BenchShape`

**Scope:** Legacy benchmark classification
**Status:** Retained for backward compatibility

| Value | Description |
|-------|-------------|
| `vector_copy` | Copy between vectors |
| `scalar_reduction` | Reduce vector to scalar |
| `index_reduction` | Reduce vector to index |
| `inplace_vector` | In-place vector modification |
| `matrix_vector` | Matrix-vector product |
| `matrix_multiply` | Matrix-matrix product |
| `rank_update` | Rank-k/rank-2k matrix update |
| `outer_product` | Outer product / rank-1 update |
| `triangular_solve` | Triangular system solve |
| `linear_solve` | Linear system solution |
| `factorization` | Matrix factorization |
| `decomposition` | SVD decomposition |
| `eigenvalue` | Eigenvalue decomposition |
| `fft_1d` | 1D Fourier transform |
| `fft_nd` | N-dimensional Fourier transform |

**Note:** Benchmark configuration is now DERIVED from `pattern` metadata. This enum is retained for backward compatibility only.

---

#### `MatrixShape`

**Scope:** `operation.matrix_shape`, `variant.matrix_shape`
**Nullable:** Yes (null for vector operations)

| Value | Description |
|-------|-------------|
| `square` | Square matrix (n x n) |
| `rectangular` | General rectangular matrix (m x n) |
| `symmetric` | Symmetric matrix (A = A^T) |
| `hermitian` | Hermitian matrix (A = A^H) |
| `triangular` | Upper or lower triangular |
| `banded` | Band matrix |
| `packed` | Packed storage format |

---

#### `GenerationMode`

**Scope:** `operation.generation_mode`
**Default:** `normal`

| Value | Description |
|-------|-------------|
| `normal` | Standard codegen with templates |
| `special` | Custom templates in special/ |
| `manual` | Hand-written code, never generated |

---

### Variant Domain

#### `DType`

**Scope:** `variant.dtype`, `method.reduction_spec`

| Value | Description | Size | Groups |
|-------|-------------|------|--------|
| `bool` | Boolean | 1 byte | ordered |
| `i8` | 8-bit signed integer | 1 byte | signed_int, integer, real, ordered, numeric |
| `i16` | 16-bit signed integer | 2 bytes | signed_int, integer, real, ordered, numeric |
| `i32` | 32-bit signed integer | 4 bytes | signed_int, integer, real, ordered, numeric |
| `i64` | 64-bit signed integer | 8 bytes | signed_int, integer, real, ordered, numeric |
| `u8` | 8-bit unsigned integer | 1 byte | unsigned_int, integer, real, ordered, numeric |
| `u16` | 16-bit unsigned integer | 2 bytes | unsigned_int, integer, real, ordered, numeric |
| `u32` | 32-bit unsigned integer | 4 bytes | unsigned_int, integer, real, ordered, numeric |
| `u64` | 64-bit unsigned integer | 8 bytes | unsigned_int, integer, real, ordered, numeric |
| `f32` | 32-bit floating point | 4 bytes | float, real, ordered, numeric |
| `f64` | 64-bit floating point | 8 bytes | float, real, ordered, numeric |
| `c64` | Complex with f32 components | 8 bytes | complex, numeric |
| `c128` | Complex with f64 components | 16 bytes | complex, numeric |

**DType Groups (for dtype_constraint):**

| Group | Members | Use |
|-------|---------|-----|
| `signed_int` | i8, i16, i32, i64 | Signed integers |
| `unsigned_int` | u8, u16, u32, u64 | Unsigned integers |
| `integer` | signed_int + unsigned_int | All integer types |
| `float` | f32, f64 | Floating point types |
| `complex` | c64, c128 | Complex types |
| `real` | bool, integer, f32, f64 | Types that don't require complex handling |
| `ordered` | bool, integer, f32, f64 | Types with total ordering (max/min valid) |
| `numeric` | integer, float, complex | All numeric types (excludes bool) |

**Note:** Complex dtypes (`c64`, `c128`) have no total ordering, so `max`/`min` operations are not valid for them.

**Aliases:**

| Alias | Canonical |
|-------|-----------|
| `boolean` | `bool` |
| `int8` | `i8` |
| `int16` | `i16` |
| `int32` | `i32` |
| `int64` | `i64` |
| `uint8` | `u8` |
| `uint16` | `u16` |
| `uint32` | `u32` |
| `uint64` | `u64` |
| `float32` | `f32` |
| `float64` | `f64` |
| `complex64` | `c64` |
| `complex128` | `c128` |

Aliases are normalized to canonical form during YAML loading.

---

#### `Accuracy`

**Scope:** `variant.accuracy`
**Nullable:** Yes (only applicable to SLEEF elementwise operations)
**Default:** `u10`

| Value | Description |
|-------|-------------|
| `u05` | 0.5 ULP (high precision) |
| `u10` | 1.0 ULP (standard) |
| `u35` | 3.5 ULP (fast) |

**Note:** ULP = Units in Last Place. Lower values mean higher precision but potentially slower execution.

---

#### `ReturnType`

**Scope:** `variant.return_type`

| Value | Description |
|-------|-------------|
| `float` | 32-bit floating point return |
| `double` | 64-bit floating point return |
| `bool` | Boolean return (comparisons) |
| `size_t` | Unsigned integer (index) |
| `int` | Signed integer |
| `blasint` | BLAS integer (LP64: 32-bit, ILP64: 64-bit) |
| `lapack_int` | LAPACK info/status integer |
| `void` | No return value |
| `complex64` | Complex float return (rare) |
| `complex128` | Complex double return (rare) |

**Aliases:** `float32` -> `float`, `float64` -> `double`

**Note:** Most complex operations use `void` return with `output_scalar` parameter due to ABI portability issues. `blasint` depends on `backend.integer_model`.

---

#### `LayoutRequirement`

**Scope:** `variant.layout_requirement`
**Nullable:** Yes (null for vector operations)

| Value | Description |
|-------|-------------|
| `c_contiguous` | Row-major contiguous layout required |
| `f_contiguous` | Column-major contiguous layout required |
| `any` | No layout restriction |

---

#### `LayoutSupport`

**Scope:** `variant.layout_support`

| Value | Description |
|-------|-------------|
| `any` | Accepts row or column major |
| `vector` | Vectors only; no layout parameter |

---

#### `ContiguityRequirement`

**Scope:** `variant.contiguity_requirement`

| Value | Description |
|-------|-------------|
| `major_dimension` | C or Fortran contiguous |
| `none` | No contiguity requirement |

---

#### `LayoutPolicy`

**Scope:** `variant.layout_policy`, `config.layout_policy`
**Default:** `strict`

| Value | Description |
|-------|-------------|
| `strict` | Reject non-compliant layout |
| `copy_on_demand` | Copy when layout is incompatible |
| `auto` | Choose based on operation semantics |

---

### Broadcasting Domain

These types support broadcasting operations for elementwise computations.

#### `BroadcastPattern`

**Scope:** `method.broadcast_pattern`

| Value | Description |
|-------|-------------|
| `none` | No broadcasting (same-shape or scalar ops) |
| `binary` | Two inputs broadcast together (most common) |
| `nary` | N inputs broadcast together (rare) |

---

#### `IterationStrategy`

**Scope:** `method.iteration_strategy`

| Value | Description |
|-------|-------------|
| `scalar` | One operand is scalar, no iteration on it |
| `same_shape` | All operands have same shape, simple loop |
| `broadcast_binary` | Two arrays with different shapes |
| `broadcast_nary` | N arrays with different shapes |

---

### Type Promotion Domain

These types control dtype matching and overflow behavior.

#### `DTypeConstraint`

**Scope:** `method.dtype_constraint`
**Nullable:** Yes
**Default:** `same`

| Value | Description |
|-------|-------------|
| `same` | Dtypes must match exactly (array + array) |
| `promotable` | Scalar promotion allowed (scalar + array) |

---

#### `OverflowMode`

**Scope:** `config.overflow_mode`
**Default:** `saturate`

| Value | Description |
|-------|-------------|
| `saturate` | Clamp to dtype min/max (default) |
| `wrap` | Two's complement modular arithmetic |
| `strict` | Error on overflow |

---

### Parameter Domain

#### `ParamRole`

**Scope:** `param.role`
**Type:** Structured Enum (see [Structured Enum Values](#structured-enum-values))

Each role value has the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `wrapper_visibility` | `exposed` \| `hidden` | Whether param appears in wrapper signature |
| `is_array` | `bool` | Whether this is an array parameter |
| `mutability` | `read` \| `write` \| `readwrite` | Data flow direction |
| `default_arg_map` | `ArgMapSpec` | Default arg_map entry for this role |

**Values and Properties:**

| Value | wrapper_visibility | is_array | mutability |
|-------|-------------------|----------|------------|
| `input_array` | exposed | true | read |
| `output_array` | exposed | true | write |
| `inout_array` | exposed | true | readwrite |
| `input_scalar` | exposed | false | read |
| `output_scalar` | exposed | false | write |
| `inout_scalar` | exposed | false | readwrite |
| `dimension` | hidden | false | read |
| `stride` | hidden | false | read |
| `leading_dim` | hidden | false | read |
| `transpose` | exposed | false | read |
| `uplo` | exposed | false | read |
| `diag` | exposed | false | read |
| `side` | exposed | false | read |
| `scalar` | exposed | false | read |
| `layout` | hidden | false | read |
| `option` | exposed | false | read |

**Resolution order for arg_map:**
1. If param has explicit `arg_map` in annotation, use it
2. Else use `default_arg_map` from role properties
3. Apply dynamic source lookup based on `is_array` and `mutability`
4. Derive `source_var` with the actual variable name

---

#### `WrapperVisibility`

**Scope:** `param.wrapper_visibility`
**Nullable:** Yes (null = derive from role)

| Value | Description |
|-------|-------------|
| `exposed` | Parameter appears in wrapper signature |
| `hidden` | Parameter computed/allocated internally |

---

### Protocol Domain

#### `PhaseType`

**Scope:** `phase.type`
**Case-sensitive:** Yes (PascalCase)

| Value | Semantics | Handle Effect |
|-------|-----------|---------------|
| `Create` | Allocates resource, returns handle | Produces owned handle |
| `Use` | Borrows handle, performs computation | Handle unchanged |
| `Configure` | Borrows handle, modifies internal state | Handle unchanged |
| `Consume` | Takes ownership, releases resource | Handle destroyed |
| `Query` | Pure computation, returns information | No handle effect |
| `MutateGlobal` | Side effect on global/external state | No handle effect |

---

#### `FailureMode`

**Scope:** `phase.failure_mode`
**Nullable:** Yes (null if `may_fail=false`)

| Value | Description |
|-------|-------------|
| `null_handle` | Create returned null |
| `info_code` | LAPACK-style info return |
| `error_code` | General error return |
| `status_enum` | Enumerated status return |
| `panic` | Unrecoverable failure |
| `async_failure` | Async operation failed after return |

---

#### `Multiplicity`

**Scope:** `phase.multiplicity`
**Nullable:** Yes
**Default:** `once`

| Value | Description |
|-------|-------------|
| `once` | Called exactly once |
| `many` | Called zero or more times |
| `optional` | Called zero or one time |

---

#### `LifetimeBackend`

**Scope:** `handle.lifetime_backend`

| Value | Meaning | Needs Consume? |
|-------|---------|----------------|
| `heap` | Backend allocates, caller must free | Yes |
| `stack` | Caller's stack frame, automatic cleanup | Usually no |
| `global` | Singleton/static, never freed | No |

---

#### `Visibility`

**Scope:** `handle.visibility`
**Default:** `public`

| Value | Meaning | Wrapper Type |
|-------|---------|--------------|
| `public` | Exposed to caller | Struct with handle field |
| `internal` | Hidden from caller | Simple function |

---

#### `Sharing`

**Scope:** `handle.sharing`
**Default:** `exclusive`

| Value | Description |
|-------|-------------|
| `shared` | Can be used by multiple operations concurrently |
| `exclusive` | Dedicated to one operation |

---

#### `ThreadSafetyUsage`

**Scope:** `thread_safety.usage`

| Value | Description |
|-------|-------------|
| `single_threaded` | Not thread-safe at all |
| `externally_synchronized` | Thread-safe if caller synchronizes |
| `thread_safe` | Safe for concurrent access |

---

#### `ThreadConfigScope`

**Scope:** `thread_config.scope`
**When:** `phase.type == 'MutateGlobal'`

| Value | Description |
|-------|-------------|
| `process_global` | Affects entire process |
| `thread_local` | Affects only current thread |

---

#### `ThreadConfigSafeWhen`

**Scope:** `thread_config.safe_when`
**When:** `phase.type == 'MutateGlobal'`

| Value | Description |
|-------|-------------|
| `before_first_use` | Safe only before any BLAS calls |
| `single_threaded` | Safe only when single-threaded |
| `always` | Always safe to call |

---

### Method Domain

#### `ArrayMethodPattern`

**Scope:** `method.array_method_pattern`

| Value | Description |
|-------|-------------|
| `copy` | Copy semantics (new array or copy-into) |
| `reduction` | Scalar reduction |
| `inplace` | Modifies self in place |
| `matmul` | Matrix-matrix multiply |
| `matvec` | Matrix-vector multiply |
| `outer` | Outer product / rank-1 update |
| `solve` | Linear solve |
| `factorization` | Factorization (e.g., LU) |
| `decomposition` | Decomposition (e.g., SVD, QR) |
| `predicate` | Returns boolean (no backing operation) |
| `elementwise` | Element-wise operations (exp, tanh, maximum) |

---

#### `ParamKind`

**Scope:** `method.params[*].kind`

| Value | Description |
|-------|-------------|
| `array` | Another array |
| `array_or_scalar` | Array or numeric scalar |
| `scalar` | Numeric value |
| `flag` | Boolean option |
| `index` | Integer index |
| `shape` | Dimension tuple |
| `element` | Single element (for get/set) |
| `index[]` | Array of indices |
| `axis_spec` | Axis specification: `None \| int \| tuple[int]` |

**Note on `axis_spec`:** Used for reduction operations. `None` means reduce over all axes, an integer specifies a single axis, a tuple specifies multiple axes. Negative indices count from the end.

---

#### `ResultKind`

**Scope:** `method.result.kind`

| Value | Description |
|-------|-------------|
| `scalar` | Returns a number |
| `index` | Returns an index |
| `new_array` | Allocates new array |
| `self` | Returns modified self |
| `expr` | Returns named value |
| `void` | No return value |
| `tuple` | Multiple returns |
| `view` | Returns a view |
| `element` | Returns single element |

---

#### `PreconditionType`

**Scope:** `method.preconditions[*].type`
**Extensible:** Yes (extensions must be registered in schema)

| Value | Description |
|-------|-------------|
| `lengths_equal` | Arrays have same length |
| `dtypes_equal` | Arrays have same dtype |
| `is_vector` | Array is 1D |
| `is_matrix` | Array is 2D |
| `is_square` | Matrix has equal dimensions |
| `rows_match` | Matrix dimensions compatible |
| `is_contiguous` | Array has contiguous memory |
| `is_fortran_contiguous` | Array is column-major contiguous |
| `layout_compatible` | Array layout matches backend |
| `writeable` | Array permits writes (not read-only view) |
| `no_broadcast_writes` | Target is not a broadcast view (no stride=0 dims) |
| `broadcast_compatible` | Arrays have broadcast-compatible shapes |
| `axis_valid` | Axis parameter in bounds and no duplicates |
| `nonempty` | Array must be non-empty |

**Note:** New precondition types must be registered in schema. Ad-hoc extension breaks type safety.

---

#### `ArgMappingKind`

**Scope:** `method.arg_map[*].kind`

| Value | Description |
|-------|-------------|
| `length` | Array dimension (N in BLAS) |
| `data` | Array data pointer (immutable) |
| `data_mut` | Array data pointer (mutable) |
| `stride` | Array stride |
| `literal` | Constant value |
| `scalar_ptr` | Scalar argument passed by pointer (dtype-aware) |
| `param` | Method parameter |
| `rows` | Matrix row count |
| `cols` | Matrix column count |
| `leading_dim` | Leading dimension |
| `layout` | Row/column major flag |
| `enum_literal` | Enum literal (e.g., CBLAS constants) |
| `output_scalar` | Output scalar pointer (complex return) |

---

#### `ArgMappingSource`

**Scope:** `method.arg_map[*].source`
**Nullable:** Yes (null when kind is literal, param, or enum_literal)

| Value | Description |
|-------|-------------|
| `self` | The Array method receiver |
| `other` | Secondary array parameter |
| `dest` | Destination array (for output) |

---

#### `DTypeCoverage`

**Scope:** `method.effective_call_pattern.dtype_coverage`

| Value | Description |
|-------|-------------|
| `full` | All dtypes available |
| `partial` | Some dtypes available |
| `single` | Only one dtype available |
| `none` | No dtypes available |

---

### Reduction Domain

These types are used for axis-aware reduction operations (sum, prod, max, min, mean, var, std, any, all, argmax, argmin).

#### `ReductionImpl`

**Scope:** `method.reduction_impl` (derived)
**Nullable:** Yes (null for non-reduction methods)

| Value | Description |
|-------|-------------|
| `blas` | FFI call to BLAS backend (e.g., dot, nrm2, asum) |
| `loop` | Generated iteration code with axis support |

**Derivation Rule:**
- If `operation` field is present -> `blas`
- If `reduction_spec` field is present -> `loop`
- Otherwise -> `null`

---

#### `ReductionBinaryOp`

**Scope:** `method.reduction_spec.binary_op`
**Nullable:** Yes (only when `reduction_impl == "loop"`)

| Value | Used By | Description |
|-------|---------|-------------|
| `add` | sum | Additive reduction |
| `multiply` | prod | Multiplicative reduction |
| `maximum` | max | Maximum value |
| `minimum` | min | Minimum value |
| `logical_or` | any | Logical OR (short-circuit) |
| `logical_and` | all | Logical AND (short-circuit) |

---

#### `ReductionResultKind`

**Scope:** `method.reduction_spec.result_kind`
**Nullable:** Yes (only when `reduction_impl == "loop"`)
**Default:** `value`

| Value | Description |
|-------|-------------|
| `value` | Return the accumulated value |
| `index` | Return the index of an extremum |

**Note:** Index reductions return `i64` and initialize from the first element instead of using the identity.

---

#### `ReductionIdentity`

**Scope:** `method.reduction_spec.identity`
**Nullable:** Yes (only when `reduction_impl == "loop"`)

| Value | Description | Resolution |
|-------|-------------|------------|
| `"0"` | Additive identity (sum) | Literal 0 |
| `"1"` | Multiplicative identity (prod) | Literal 1 |
| `dtype_min` | Minimum value for dtype (max reduction) | Resolved per dtype at codegen |
| `dtype_max` | Maximum value for dtype (min reduction) | Resolved per dtype at codegen |
| `"false"` | Logical false (any) | Literal false/0 |
| `"true"` | Logical true (all) | Literal true/1 |

**dtype_min/dtype_max Resolution:**

| DType | dtype_min | dtype_max |
|-------|-----------|-----------|
| `i8` | -128 | 127 |
| `i16` | -32768 | 32767 |
| `i32` | INT32_MIN | INT32_MAX |
| `i64` | INT64_MIN | INT64_MAX |
| `u8` | 0 | 255 |
| `u16` | 0 | 65535 |
| `u32` | 0 | UINT32_MAX |
| `u64` | 0 | UINT64_MAX |
| `f32` | -Inf | +Inf |
| `f64` | -Inf | +Inf |

**Note:** Complex dtypes (c64, c128) do not support max/min operations due to lack of total ordering.

---

### Availability Domain

#### `AvailabilityStatus`

**Scope:** `availability.status` (computed at Stage 3)
**Computed:** Yes (not stated in YAML)

| Value | Scope | Description |
|-------|-------|-------------|
| `available` | Variant, Method | Can be generated |
| `unavailable` | Variant, Method | Cannot be generated |
| `degraded` | Variant | Available with limitations |
| `partial` | Method | Some variants available |

---

#### `AvailabilityReason`

**Scope:** `availability.reason` (computed at Stage 3)
**Computed:** Yes
**Nullable:** Yes (null when available)

| Value | Description |
|-------|-------------|
| `backend_missing` | Backend doesn't provide operation |
| `interface_mismatch` | Backend provides different interface than operation requires |
| `binding_limited` | Binding can't express this |
| `platform_unsupported` | Platform doesn't support this |
| `dtype_unsupported` | Dtype not supported |
| `variant_unsupported` | Specific variant not supported |
| `manual_override` | Manually marked unavailable |

---

### Backend Domain

#### `IntegerModel`

**Scope:** `backend.integer_model`

| Value | Description | blasint Size |
|-------|-------------|--------------|
| `lp64` | 32-bit blasint (int) | 4 bytes |
| `ilp64` | 64-bit blasint (long long) | 8 bytes |
| `detect` | Runtime detection | varies |

---

### Platform Domain

#### `HardwareMode`

**Scope:** `platform.hardware_mode`

| Value | Description |
|-------|-------------|
| `native` | Native hardware support |
| `emulated` | Software emulation with performance cost |
| `unavailable` | Not supported on this platform |

---

### Substrate Domain

#### `CallStyle`

**Scope:** `binding.call_style`

| Value | Description |
|-------|-------------|
| `direct` | Array calls raw FFI |
| `wrapped` | Array calls simplified wrappers |
| `generic_dispatch` | Array calls generic dispatcher |

---

#### `BindingMechanism`

**Scope:** `binding.mechanism`

| Value | Description |
|-------|-------------|
| `dynamic_load` | Load library at runtime |
| `static_link` | Link at compile time |
| `extension` | Language extension (e.g., PyO3) |
| `wasm` | WebAssembly module |

---

#### `MemoryPattern`

**Scope:** `substrate.memory`

| Value | Description | Languages |
|-------|-------------|-----------|
| `ownership` | Move semantics, borrowing | Rust |
| `gc` | Garbage collected | Python, Java, Go, TypeScript |
| `manual` | Explicit alloc/free | C |
| `arena` | Scoped lifetime | Java Panama |
| `rust_managed` | Rust owns, other language borrows | FFI extensions |

---

#### `GenericsStrategy`

**Scope:** `substrate.generics`

| Value | Description | Languages |
|-------|-------------|-----------|
| `monomorphization` | Compile-time specialization | Rust, Zig |
| `type_erasure` | Runtime type erasure | Java |
| `runtime_dispatch` | Runtime type switch | Python |
| `go_generics` | Go 1.18+ generics | Go |
| `none` | No generics (separate functions) | C |

---

#### `ErrorsStyle`

**Scope:** `substrate.errors`

| Value | Description | Languages |
|-------|-------------|-----------|
| `result_type` | `Result<T, E>` | Rust |
| `exceptions` | raise/throw | Python, Java, TypeScript |
| `error_return` | return ..., err | Go |
| `error_codes` | Return status codes | C |

---

### Error Domain

#### `ErrorCategory`

**Scope:** Runtime error classification

| Value | Description |
|-------|-------------|
| `precondition` | User violated contract |
| `creation` | Backend refused to create resource |
| `execution` | Backend operation failed |
| `destruction` | Cleanup failed |
| `resource` | System limits exceeded |

---

#### `ErrorModel`

**Scope:** `variant.error_model`

| Value | Description |
|-------|-------------|
| `lapack_info` | LAPACK info parameter convention |
| `return_code` | Return value indicates error |
| `none` | Operation cannot fail |

---

#### `ErrorKind`

**Scope:** `info_meanings[*].kind`

| Value | Description |
|-------|-------------|
| `success` | No error |
| `invalid_argument` | Bad input |
| `singular_matrix` | Matrix is singular |
| `convergence_failed` | Iterative method didn't converge |
| `rank_deficient` | Matrix is rank-deficient |
| `not_positive_definite` | Matrix not positive definite |
| `ill_conditioned` | Condition number issue |
| `other_error` | Unclassified error |

---

### Derivation Domain

#### `DerivationPhase`

**Scope:** `derivation.phase`
**Default:** `CORE`

| Value | Description |
|-------|-------------|
| `CORE` | Stage 2: Before availability computation |
| `POST_AVAILABILITY` | Stage 4: After availability computation |

**Note:** Most derivations run in CORE phase. POST_AVAILABILITY is for derivations that need availability data (e.g., `effective_call_pattern`).

---

### Packaging Domain

These types support package generation and distribution configuration.

#### `ModuleType`

**Scope:** `module.type`

| Value | Description |
|-------|-------------|
| `source` | We implement directly |
| `ffi_wrapper` | We wrap native library |

---

#### `ProviderType`

**Scope:** `provider.type`

| Value | Description |
|-------|-------------|
| `native` | Wraps native library via FFI |
| `pure` | Our implementation, no native deps |

---

#### `LicenseTier`

**Scope:** `provider.license_tier`
**Base type:** `int`

| Value | Description |
|-------|-------------|
| `1` | Permissive (bundle OK) |
| `2` | LGPL (dynamic only) |
| `3` | GPL (never bundle) |

---

#### `Coverage`

**Scope:** `provider.coverage`

| Value | Description |
|-------|-------------|
| `full` | All operations implemented |
| `partial` | Some operations only |

---

#### `BundlingPolicy`

**Scope:** `profile.bundling_policy`

| Value | Description |
|-------|-------------|
| `system` | Expect libs installed on system |
| `bundled` | Ship libs with package |
| `static` | Link statically |

---

#### `PlatformKey`

**Scope:** `platform.key`

| Value | Description |
|-------|-------------|
| `linux-x86_64` | Linux on x86-64 |
| `linux-aarch64` | Linux on ARM64 |
| `darwin-x86_64` | macOS on Intel |
| `darwin-arm64` | macOS on Apple Silicon |
| `windows-x86_64` | Windows on x86-64 |
| `wasm32` | WebAssembly |

---

### Derived Enum Types

These enums are computed by derivations, never stated in YAML.

#### `Tier`

**Scope:** `operation.tier` (derived from `level` and `module`)

| Value | Derivation Rule |
|-------|-----------------|
| `vector` | `level == 1` |
| `matrix` | `level in {2, 3}` |
| `lapack` | `level is null and module != "fft" and module != "elementwise"` |
| `fft` | `level is null and module == "fft"` |
| `elementwise` | `level is null and module == "elementwise"` |

---

#### `TestShape`

**Scope:** `variant.test_shape` (derived from pattern metadata)

Test shapes are derived by looking up the `OperationPattern` metadata in the schema. The derivation reads `test_shape` (static mapping) or applies `test_shape_rule` (dynamic mapping based on variant fields).

| Value | Source Pattern(s) | Derivation |
|-------|-------------------|------------|
| `scalar_reduction` | reduction, unary_reduction | `test_shape_rule: by_return_type` with return_type in {float, double} |
| `index_reduction` | reduction, unary_reduction | `test_shape_rule: by_return_type` with return_type in {size_t, int, blasint} |
| `scalar_no_return` | reduction, unary_reduction | `test_shape_rule: by_return_type` with return_type == void |
| `inplace_vector` | transform, inplace_update, rotation | Static (`test_shape: inplace_vector`) or dynamic (`test_shape_rule: by_inout` with has_inout=true) |
| `vector_copy` | transform, copy, swap, elementwise_unary, elementwise_binary | Static (`test_shape: vector_copy`) or dynamic (`test_shape_rule: by_inout` with has_inout=false) |
| `matrix_vector` | matrix_vector | Static (`test_shape: matrix_vector`) |
| `matrix_multiply` | matrix_matrix | Static (`test_shape: matrix_multiply`) |
| `linear_solve` | solve | Static (`test_shape: linear_solve`) |
| `factorization` | factorization | Static (`test_shape: factorization`) |
| `decomposition` | decomposition | Static (`test_shape: decomposition`) |
| `eigenvalue` | eigenvalue | Static (`test_shape: eigenvalue`) |
| `fft_1d` | fft, fft_real | Static (`test_shape: fft_1d`) |
| `rank_update` | rank_update | Static (`test_shape: rank_update`) |
| `triangular_solve` | triangular_solve | Static (`test_shape: triangular_solve`) |

**Derivation mechanism:** The `derive_test_shape` function looks up the pattern metadata from `@schema.patterns[@parent.pattern]` and either returns the static `test_shape` value or applies the `test_shape_rule` with the variant's `return_type` and `has_inout` fields. See `derivation-registry.md` for the implementation.

---

#### `ProtocolShape`

**Scope:** `protocol.protocol_shape` (derived)

| Value | Description |
|-------|-------------|
| `query` | No handles, pure read, no side effects |
| `global_state` | No handles, mutates global state - **requires safety markers** |
| `raii_type` | Public Create + Consume -> wrapper struct |
| `internal_workspace` | Only internal handles |
| `session_with_children` | Outer handle + per-call inner handles |
| `leaky_handle` | Create without Consume |
| `borrowed_handle` | Uses handle created elsewhere |

**Note:** `global_state` protocols mutate process-wide state and are inherently thread-unsafe. Templates MUST mark these functions as unsafe or include thread-safety warnings.

---

## Refinement Types

Types with constraints beyond simple enums.

### Identifier

**Base type:** `string`
**Pattern:** `^[a-z_][a-z0-9_]*$` (case-insensitive)
**Fields using:** `operation.name`, `variant.c_name`, `param.name`, `handle.name`, `phase.name`, `method.name`

---

### PositiveInt

**Base type:** `int`
**Constraint:** `value > 0`
**Fields using:** Array dimensions, phase ordering indices

---

### NonNegativeInt

**Base type:** `int`
**Constraint:** `value >= 0`
**Fields using:** Offsets, LAPACK info codes (0 = success)

---

### CType

**Base type:** `string`
**Constraint:** Valid C type expression
**Examples:** `float*`, `blasint`, `complex64*`, `void`
**Fields using:** `param.type`, `handle.c_type`

---

### JMESPathQuery

**Base type:** `string`
**Constraint:** Valid JMESPath expression OR prefixed with `@parent.`, `@target.`, `@resolved.`
**Examples:** `level`, `@parent.pattern`, `params[?role == 'inout_array']`
**Fields using:** Derivation input queries

---

### EntityReference

**Base type:** `string`
**Constraint:** Must resolve to existing entity of specified type

| Type | Target | Uniqueness |
|------|--------|------------|
| `OperationRef` | Operation | Global |
| `HandleRef` | Handle | Within protocol |

**Fields using:** `method.operation` (OperationRef), `phase.handles[*]` (HandleRef), `handle.parent` (HandleRef)

---

## Type Aliases and Normalization

Aliases are alternative spellings that normalize to canonical form during YAML loading.

### Normalization Rules

The loader MUST normalize all type-bearing fields using the appropriate alias mapping. This is done systematically, not ad-hoc per field.

| Field Path | Alias Type | Notes |
|------------|------------|-------|
| `variant.dtype` | `dtype` | Canonical dtype form |
| `variant.return_type` | `return_type` | C return type |
| `param.type` | `dtype` | Handles pointer types |

**Pointer Type Handling:**

When a field value ends with `*` (pointer type), strip the suffix, normalize the base type, then reattach:

```
float32*  ->  strip *  ->  float32  ->  normalize  ->  f32  ->  add *  ->  f32*
```

**Normalization Timing:**

Normalization MUST happen during Stage 1 (Loading), before any enrichment runs. This ensures:
1. Derivations see only canonical forms
2. Templates see only canonical forms
3. Invalid types are caught at load time (fail-fast)

---

## Validation Rules

### When Validation Runs

| Stage | What's Validated |
|-------|------------------|
| **YAML Load** | Enum values, required fields, type compatibility |
| **Pre-Enrichment** | Reference resolution, well-formedness |
| **Post-Enrichment** | Derived field types, cross-entity constraints |

### Validation Behavior

**Strict mode (default):**
- Unknown enum values -> `ValidationError`
- Missing required fields -> `ValidationError`
- Invalid references -> `ValidationError`

### Case Sensitivity

Most enums use lowercase values. Exceptions:
- `PhaseType`: PascalCase (`Create`, not `create`)

Match values exactly as documented.

### Extensible Enums

Some enums (like `PreconditionType`) are marked `extensible: true` in the schema. Extensions MUST be registered in schema - ad-hoc extension breaks type safety.

### Extension Fields

Custom fields MUST use the `x_` prefix to avoid collision with future spec fields:

```yaml
operation:
  name: custom_gemm
  level: 3
  pattern: matrix_matrix
  x_custom_hint: "extension field"
```

Extension fields are NOT validated against the type system.

---

## Numeric Representation

This section defines normative rules for constructing typed values from raw bits. These rules ensure cross-language consistency for operations that generate numeric values.

### Float Construction from Unsigned Integers

When converting raw random bits to floating-point values in [0, 1):

| Target Type | Source | Formula | Interval | Precision |
|-------------|--------|---------|----------|-----------|
| `f64` | `u64` | `(bits >> 11) * 0x1.0p-53` | [0, 1) | 53 bits of mantissa |
| `f32` | `u32` | `(bits >> 8) * 0x1.0p-24` | [0, 1) | 24 bits of mantissa |

**Rationale:**
- Right-shift discards low-order bits to use only the mantissa width
- Multiplication by 2^-53 (or 2^-24) scales to [0, 1)
- The interval is half-open: 0.0 is possible, 1.0 is not
- This matches NumPy's `Generator` implementation

**Cross-language equivalents:**

```c
// C/Rust
double u64_to_f64(uint64_t bits) {
    return (bits >> 11) * 0x1.0p-53;
}

float u32_to_f32(uint32_t bits) {
    return (bits >> 8) * 0x1.0p-24f;
}
```

```python
# Python
def u64_to_f64(bits: int) -> float:
    return (bits >> 11) * (2.0 ** -53)
```

### Integer Range Semantics

| Convention | Semantics | Example |
|------------|-----------|---------|
| **Half-open** (default) | `[low, high)` includes low, excludes high | `integers(0, 10)` -> 0..9 |
| **Closed** (explicit) | `[low, high]` includes both endpoints | Must be explicitly requested |

**Normative:** The default convention is half-open `[low, high)`, matching NumPy and Python's `range()`.

### Special Value Handling

| Condition | Behavior |
|-----------|----------|
| NaN in float params | Implementation-defined (MAY reject or propagate) |
| Inf in float params | Implementation-defined (MAY reject or clamp) |
| Negative scale/std | MUST reject with error |
| Empty shape | Returns scalar (0-d array) |

### Endianness

Numeric representations are **native-endian** within each language runtime. Cross-language serialization MUST explicitly specify endianness in the serialization format.

---

## Runtime Forms

Runtime algorithms in `schema/runtime.yml` are expressed using **Runtime Forms**, a statement/expression DSL that is separate from semantic forms.

**FormStatement kinds:** `loop`, `for_indices`, `if`, `assign`, `call`, `error`.

**FormExpression kinds:** `literal`, `var`, `call`, `add`, `sub`, `mul`, `div`, `mod`, `neg`, `abs`, comparisons (`eq`, `ne`, `lt`, `le`, `gt`, `ge`), boolean operators (`and`, `or`, `not`), `index`, `length`, `array_alloc`.

Runtime Forms are rendered directly by runtime stencils and are not subject to semantic form lowering.

---

## Summary: Complete Enum Registry

**62 enum types total:**

### Primitive Enums (57)

| Domain | Enums |
|--------|-------|
| Operation | `Level`, `Module`, `Library`, `OperationPattern`, `BenchShape`, `MatrixShape`, `GenerationMode` |
| Interface | `BlasInterface`, `LapackInterface`, `FftInterface`, `AdapterTransformKind`, `PassingConvention`, `LayoutConstraintMode`, `ParamInjectionPosition`, `AdapterCapability` |
| Variant | `DType`, `Accuracy`, `ReturnType`, `LayoutRequirement`, `LayoutPolicy`, `LayoutSupport`, `ContiguityRequirement` |
| Broadcasting | `BroadcastPattern`, `IterationStrategy` |
| Type Promotion | `DTypeConstraint`, `OverflowMode` |
| Parameter | `ParamRole`, `WrapperVisibility` |
| Protocol | `PhaseType`, `FailureMode`, `Multiplicity`, `LifetimeBackend`, `Visibility`, `Sharing`, `ThreadSafetyUsage`, `ThreadConfigScope`, `ThreadConfigSafeWhen` |
| Method | `ArrayMethodPattern`, `ParamKind`, `ResultKind`, `PreconditionType`, `ArgMappingKind`, `ArgMappingSource`, `DTypeCoverage` |
| Reduction | `ReductionImpl`, `ReductionBinaryOp`, `ReductionResultKind`, `ReductionIdentity` |
| Availability | `AvailabilityStatus`, `AvailabilityReason` |
| Backend | `IntegerModel` |
| Platform | `HardwareMode` |
| Substrate | `CallStyle`, `BindingMechanism`, `MemoryPattern`, `GenericsStrategy`, `ErrorsStyle` |
| Error | `ErrorCategory`, `ErrorModel`, `ErrorKind` |
| Derivation | `DerivationPhase` |
| Packaging | `ModuleType`, `ProviderType`, `LicenseTier`, `Coverage`, `BundlingPolicy`, `PlatformKey` |

### Derived Enums (5)

- `Tier` (from `level`, `module`)
- `TestShape` (from `pattern`, `return_type`, params)
- `ProtocolShape` (from handles, phases)
- `ReductionImpl` (from `operation`, `reduction_spec` fields)
- `DTypeCoverage` (from availability)

---

## Cross-References

- **Field definitions:** See `annotation-fields.md`
- **Derivation mechanism:** See `derivation-registry.md`
- **Protocol algebra:** See `protocol-algebra.md`
- **Error model:** See `error-model.md`
- **Entity field catalog:** See `annotation-fields.md`
- **Machine-readable types:** See `polyarray/_resources/schema/types.yml`
