# Annotation Fields

**Status:** Normative
**Version:** 0.9-candidate

This document is the **canonical catalog** of all fields in the metacompiler's data model. It defines what fields exist, their scopes, whether they are primitive or derived, and their dependencies.

For the derivation **mechanism** (DAG execution, topological sort, registry API), see `derivation-registry.md`.

For the **type system** (enum values, refinements, aliases, validation), see `type-system.md`.

**Query notation:** Derived field inputs use JMESPath syntax. See `derivation-registry.md` for scope prefixes (`@parent.`, `@target.`).

---

## Field Categories

| Category | Definition | Source |
|----------|------------|--------|
| **Primitive** | Must be stated in YAML; cannot be derived | Annotations |
| **Derived** | Computed from primitives via principled rules | Enrichment |
| **Evaluated** | Stated as expression, mechanically evaluated | Enrichment (effectful) |

**Key distinction:** Derived fields use pure functions. Evaluated fields may perform I/O (numpy calls, etc.) and are handled separately from the derivation registry.

---

## Primitive Field Location Policy

**MANDATE:** All primitive fields MUST be specified in YAML annotation files (`annotations/*.yml` or `spec/*.yml`). Primitives are FORBIDDEN from being hardcoded in generator logic, template code, or Python dictionaries.

**Rationale:** Primitives are the source of truth. Hardcoding them in generator logic violates the separation between data (annotations) and mechanism (templates). When primitives live in code, they cannot be:
- Queried without reading Python source
- Validated against the schema
- Extended without modifying generator logic
- Inspected by external tooling

**Critical primitive fields subject to this policy:**

| Field | Scope | Description | Forbidden Pattern |
|-------|-------|-------------|-------------------|
| `matrix_shape` | Operation, Variant | Matrix/layout classification | `MATRIX_SHAPE_MAP = {"gemm": "rectangular", ...}` |
| `array_method_pattern` | Method | Method rendering pattern | `METHOD_PATTERN_MAP = {"dot": "chained", ...}` |
| `level` | Operation | BLAS level (1/2/3) | `OPERATION_LEVELS = {"dot": 1, ...}` |
| `pattern` | Operation | Semantic pattern | `OPERATION_PATTERNS = {"dot": "reduction", ...}` |

**Note:** Benchmark configuration (`bench_complexity`, `bench_dimensions`, `bench_size_progression`, `bench_flops_formula`) is **derived** from `pattern` metadata in `schema/types.yml`. See the "Derived Fields" section below.

**Violation examples (all forbidden):**

```python
# FORBIDDEN: Hardcoded map in generator
BENCHMARK_SHAPE_MAP = {
    "dot": "scalar_reduction",
    "axpy": "inplace_vector",
    "gemm": "matrix_multiply"
}

# FORBIDDEN: Pattern matching in template
if operation.name == "dot":
    complexity = "linear"
elif operation.name == "gemm":
    complexity = "cubic"

# FORBIDDEN: Derivation from name
complexity = derive_complexity(operation.name)
```

**Correct approach:**

```yaml
# annotations/blas1.yml
operations:
  dot:
    level: 1
    pattern: reduction    # Pattern metadata provides benchmark config
    matrix_shape: null    # Not applicable to vectors
```

```python
# Derivation accesses pattern metadata materialized during loading
# from schema/types.yml OperationPattern definition
complexity = operation.bench_complexity  # Derived from pattern metadata
```

**Enforcement:** Generators MUST fail at load time if required primitives are missing from annotations. Templates MUST NOT contain fallback logic that derives primitives from entity names.

---

## Scopes

Fields belong to scopes that correspond to the nested IR structure:

```
Library
└── Operation
    ├── Variant
    │   └── Parameter
    └── Fixture (evaluated during OPERATION enrichment)

Protocol
├── Handle
└── Phase
```

### Derivation Scope Hierarchy

The derivation registry operates on the following scopes, in order of enrichment:

1. **DTYPE** - Data type entities (f32, f64, c64, c128, etc.)
2. **PROTOCOL** - Protocol lifecycle definitions
3. **OPERATION** - BLAS/LAPACK operation definitions (fixtures evaluated here)
4. **VARIANT** - Dtype-specific operation variants
5. **METHOD** - Array API method definitions
6. **PARAM** - Parameter-level derivations

**Note:** Fixtures are **not** a derivation scope. They are test data attached to Operations and are evaluated as part of OPERATION enrichment. Fixture evaluation calls numpy (I/O), so it uses the "evaluated" field mechanism rather than pure derivation functions.

Each derivation runs at a specific scope level.

---

## Canonical Enum Values and Schema Fragments

This section summarizes the allowed values for frequently referenced fields. For the complete type system including all 40 enum types, refinement types, and aliases, see `type-system.md`.

**Operation / Variant classification**

| Field | Type | Values | Nullable |
|-------|------|--------|----------|
| `operation.level` | `Level` | `1 \| 2 \| 3` | No |
| `operation.pattern` | `OperationPattern` | `reduction \| transform \| inplace_update \| copy \| matrix_vector \| matrix_matrix \| solve \| factorization \| decomposition \| eigenvalue \| fft \| fft_real \| rank_update \| triangular_solve` | No |
| `operation.module` | `Module` | `"blas" \| "lapack" \| "fft"` | Yes |
| `operation.matrix_shape` | `MatrixShape` | `square \| rectangular \| symmetric \| hermitian \| triangular \| banded \| packed` | Yes |
| `operation.layout_mode` | `LayoutMode` | `standard \| packed \| banded \| diagonal` | Yes (default: `standard`) |
| `variant.dtype` | `DType` | `bool \| i8 \| i16 \| i32 \| i64 \| u8 \| u16 \| u32 \| u64 \| f32 \| f64 \| c64 \| c128` | No |
| `variant.return_type` | `ReturnType` | `float \| double \| size_t \| int \| blasint \| lapack_int \| void \| complex64 \| complex128` | No |

**Note:** Benchmark fields (`bench_complexity`, `bench_dimensions`, `bench_size_progression`, `bench_flops_formula`) are **derived** from `pattern` metadata in `schema/types.yml`. See "Operation Derived Fields" section.

**Aliases:** `float32` -> `f32`, `float64` -> `f64`, `complex64` -> `c64`, `complex128` -> `c128` (normalized at load time)

**Method schema (from `spec/array.yml`)**

| Field | Type | Values | Nullable |
|-------|------|--------|----------|
| `method.array_method_pattern` | `ArrayMethodPattern` | `copy \| reduction \| inplace \| matmul \| matvec \| outer \| solve \| factorization \| decomposition \| predicate` | Yes |
| `method.category` | `string` | `vector \| matrix \| lapack \| reduction \| elementwise \| comparison \| conditional \| view \| predicate \| element_access \| extension` (extensible) | Yes |
| `method.transform` | `string` | Runtime algorithm key (e.g., `slice_along_axis`, `reshape_contiguous`) | Yes |
| `method.predicate` | `string` | Predicate key (e.g., `c_contiguous`, `dense`) | Yes |
| `method.elementwise_op` | `Identifier` | Elementwise operator key (e.g., `add`, `gt`) | Yes |
| `method.broadcast` | `bool` | `true \| false` | No (default: `false`) |
| `method.result.kind` | `ResultKind` | `scalar \| index \| new_array \| self \| expr \| void \| tuple \| view \| element` | No |
| `method.params[*].kind` | `ParamKind` | `array \| scalar \| flag \| index \| shape \| element \| index[] \| axis_spec` | No |
| `method.preconditions[*].type` | `PreconditionType` | See `type-system.md` (extensible) | No |
| `method.dtype_constraint` | `string` | `real \| ordered \| integer \| float \| same \| promotable` | Yes |

**Protocol schema**

| Field | Type | Values | Nullable |
|-------|------|--------|----------|
| `phase.type` | `PhaseType` | `Create \| Use \| Configure \| Consume \| Query \| MutateGlobal` | No |
| `phase.failure_mode` | `FailureMode` | `null_handle \| info_code \| error_code \| status_enum \| panic \| async_failure` | Yes |
| `phase.multiplicity` | `Multiplicity` | `once \| many \| optional` | Yes (default: `once`) |
| `handle.lifetime_backend` | `LifetimeBackend` | `heap \| stack \| global` | No |
| `handle.visibility` | `Visibility` | `public \| internal` | No (default: `public`) |
| `thread_safety.usage` | `ThreadSafetyUsage` | `single_threaded \| externally_synchronized \| thread_safe` | No |

**Fixture schema**
```yaml
fixture:
  inputs: dict[str, array_or_scalar]   # required
  expr: string                         # required, numpy expression
  expected: any                        # derived/evaluated only, never stated
```

**Validation:** Values outside these enums MUST fail at load time. See `type-system.md` for validation rules and timing.

---

## Annotation-Level Fields

Fields defined at the annotation file root (not per-operation). These are accessed via `@annotation.` prefix in derivations.

### option_types

**Type:** `dict[str, object]`
**Placement:** Annotation-level (e.g., `annotations/lapack.yml` root)
**Nullable:** Yes
**Purpose:** Maps internal parameter names to user-friendly boolean/enum APIs for LAPACK-style option parameters.

**Schema:**

```yaml
option_types:
  <param_name>:          # e.g., "jobz", "uplo", "trans"
    api_name: string     # User-facing parameter name (e.g., "compute_vectors")
    true_char: string    # Character value when True (e.g., "V")
    false_char: string   # Character value when False (e.g., "N")
    default: boolean     # Default value
```

**Example:**

```yaml
# annotations/lapack.yml (root level)
option_types:
  jobz:
    api_name: compute_vectors
    true_char: "V"
    false_char: "N"
    default: false
  uplo:
    api_name: upper_triangle
    true_char: "U"
    false_char: "L"
    default: true

operations:
  syev:
    # ... operation definition uses jobz parameter
```

**Usage in derivations:** Accessed via `@annotation.option_types` to transform cryptic LAPACK character parameters into intuitive boolean/enum APIs.

---

## DType Domain

### Scope: DType

DTypes are first-class entities enriched per generation target. Each of the 12 canonical dtypes (bool, i8-i64, u8-u64, f32, f64, c64, c128) is materialized as a DType entity during loading and enriched with ~25 derived fields based on the (Language, Binding, Platform) tuple.

**Primitives:**

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `name` | `DType` enum | No | Canonical dtype name: "f32", "f64", "c64", "c128", etc. |
| `size` | `PositiveInt` | No | Size in bytes (4, 8, 16) |
| `alignment` | `PositiveInt` | No | Memory alignment requirement (typically equals size) |
| `groups` | `list[string]` | No | Group memberships: ["float", "real", "ordered", "numeric"], etc. |

**Derived (Language-Specific Type Mappings):**

All type mapping fields are target-dependent and computed during DTYPE enrichment based on the (Language, Binding, Platform) tuple.

**Rust Fields:**

| Field | Type | Inputs (JMESPath) | Rule |
|-------|------|-------------------|------|
| `rust_type` | `string` | `name`, `@target.language` | f32 → "f32", c64 → "Complex<f32>" |
| `rust_vec_type` | `string` | `rust_type` | "Vec<{rust_type}>" |
| `rust_ptr_type` | `string` | `rust_type` | "*const {rust_type}" |
| `rust_mut_ptr_type` | `string` | `rust_type` | "*mut {rust_type}" |
| `storage_variant` | `string` | `name` | f32 → "F32", c64 → "C64" (PascalCase enum variant) |

**Python Fields:**

| Field | Type | Inputs (JMESPath) | Rule |
|-------|------|-------------------|------|
| `python_numpy` | `string` | `name`, `@target.language` | f32 → "np.float32", c64 → "np.complex64" |
| `python_ctype` | `string` | `name`, `@target.binding` | f32 → "c_float", f64 → "c_double" |
| `python_cffi` | `string` | `name`, `@target.binding` | f32 → "float", f64 → "double" |
| `python_struct_format` | `string` | `name` | f32 → "f", f64 → "d" |

**Go Fields:**

| Field | Type | Inputs (JMESPath) | Rule |
|-------|------|-------------------|------|
| `go_type` | `string` | `name`, `@target.language` | f32 → "float32", c64 → "complex64" |
| `go_cgo_type` | `string` | `name`, `@target.binding` | f32 → "C.float", f64 → "C.double" |

**C/Zig Fields:**

| Field | Type | Inputs (JMESPath) | Rule |
|-------|------|-------------------|------|
| `c_type` | `string` | `name`, `@target.language` | f32 → "float", c64 → "_Complex float" |
| `zig_type` | `string` | `name`, `@target.language` | f32 → "f32", c64 → "Complex(f32)" |

**Complete DType Mapping Tables:**

The following table provides **complete** mappings for all 12 dtypes across all supported languages. This is the canonical reference for language-specific type mappings.

| dtype | rust_type | python_numpy | python_ctype | go_type | c_type | zig_type |
|-------|-----------|--------------|--------------|---------|--------|----------|
| bool | bool | np.bool_ | c_bool | bool | bool | bool |
| i8 | i8 | np.int8 | c_int8 | int8 | int8_t | i8 |
| i16 | i16 | np.int16 | c_int16 | int16 | int16_t | i16 |
| i32 | i32 | np.int32 | c_int32 | int32 | int32_t | i32 |
| i64 | i64 | np.int64 | c_int64 | int64 | int64_t | i64 |
| u8 | u8 | np.uint8 | c_uint8 | uint8 | uint8_t | u8 |
| u16 | u16 | np.uint16 | c_uint16 | uint16 | uint16_t | u16 |
| u32 | u32 | np.uint32 | c_uint32 | uint32 | uint32_t | u32 |
| u64 | u64 | np.uint64 | c_uint64 | uint64 | uint64_t | u64 |
| f32 | f32 | np.float32 | c_float | float32 | float | f32 |
| f64 | f64 | np.float64 | c_double | float64 | double | f64 |
| c64 | Complex32 | np.complex64 | (c_float, c_float) | complex64 | float _Complex | Complex(f32) |
| c128 | Complex64 | np.complex128 | (c_double, c_double) | complex128 | double _Complex | Complex(f64) |

**Notes:**
- Python ctypes complex types are represented as tuples of real/imaginary parts
- Python CFFI uses the same C type names as c_type column
- Go cgo types prepend "C." to c_type names (e.g., "C.float", "C.int32_t")
- Rust complex types use the `num-complex` crate (Complex32/Complex64)
- Language-specific derived fields are only computed when `@target.language` matches the field's language prefix (see note below)

**Boolean Properties:**

| Field | Type | Inputs (JMESPath) | Rule |
|-------|------|-------------------|------|
| `is_complex` | `bool` | `name` | name in ("c64", "c128") |
| `is_float` | `bool` | `name` | name in ("f32", "f64") |
| `is_integer` | `bool` | `groups` | "integer" in groups |
| `is_bool` | `bool` | `name` | name == "bool" |
| `is_signed` | `bool` | `groups` | "signed_int" in groups |
| `is_unsigned` | `bool` | `groups` | "unsigned_int" in groups |
| `is_ordered` | `bool` | `groups` | "ordered" in groups |
| `is_numeric` | `bool` | `groups` | "numeric" in groups |
| `is_real` | `bool` | `groups` | "real" in groups |
| `blas_supported` | `bool` | `name` | name in ("f32", "f64", "c64", "c128") |

**Identity Values (for Reductions):**

These are language-specific literal expressions used in generated code for reductions (max, min, sum, etc.).

| Field | Type | Inputs (JMESPath) | Rule |
|-------|------|-------------------|------|
| `dtype_min` | `string?` | `name`, `@target.language` | Minimum representable value: "-INFINITY", "INT32_MIN", etc. Null for complex dtypes (c64, c128) which have no total ordering. |
| `dtype_max` | `string?` | `name`, `@target.language` | Maximum representable value: "INFINITY", "INT32_MAX", etc. Null for complex dtypes (c64, c128) which have no total ordering. |
| `zero_literal` | `string` | `name`, `@target.language` | Zero value: "0.0f", "0", "false", etc. |
| `one_literal` | `string` | `name`, `@target.language` | One value: "1.0f", "1", "true", etc. |

**Access Pattern:**

VARIANT and METHOD scopes access dtype properties via `@dtype.<field>` queries. The `@dtype.` prefix resolves to the DType entity referenced by `variant.dtype` or the result dtype field.

**Example:**

```python
# VARIANT derivation - access dtype properties
@registry.register("needs_output_scalar_wrapper", Scope.VARIANT,
    inputs={
        "is_complex": "@dtype.is_complex",
        "return_type": "return_type",
    })
def derive_needs_output_scalar_wrapper(is_complex: bool, return_type: str) -> bool:
    return is_complex and return_type == "void"
```

**Critical:** DTYPE scope does NOT support `@dtype.` prefix - dtypes cannot self-reference. This prevents circular dependencies in dtype derivations.

**Language-Specific Field Gating:**

Language-specific derived fields (e.g., `rust_type`, `python_numpy`, `go_type`) are **only computed when `@target.language` matches the field's language prefix**. This means:

- When generating Rust code, only `rust_*` fields are present in the enriched DType IR
- When generating Python code, only `python_*` fields are present
- When generating Go code, only `go_*` fields are present
- Fields for non-target languages are not computed and do not exist in the IR

**Example:** When target language is Rust, the DType entity for `f32` contains `rust_type: "f32"`, `rust_vec_type: "Vec<f32>"`, etc., but does **not** contain `python_numpy`, `go_type`, or other language-specific fields. Templates and derivations querying non-target language fields will encounter missing keys (fail-fast behavior).

---

## Operation Domain

### Scope: Operation

**Primitives:**

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `name` | `Identifier` | No | Operation identifier (e.g., "dot", "gemm") |
| `level` | `Level` enum | **Yes** | BLAS level: `1 \| 2 \| 3 \| null`. **MUST be stated in YAML**; never derived from operation name. Use `null` for non-BLAS operations (LAPACK, FFT). |
| `library` | `Library` enum | Yes | Which library provides this operation: `"blas" \| "lapack" \| "fft"`. Used for interface matching. |
| `interface` | `Interface` | Yes | Required interface for this operation (e.g., `"cblas"`, `"lapacke"`, `"fortran_lapack"`). When set, availability computation checks that backend provides this interface. See `interfaces.md`. |
| `protocol` | `ProtocolRef` | Yes | Reference to a protocol definition (e.g., `"fftw_plan_execute"`). Required for operations with lifecycle semantics (Create/Use/Consume patterns). |
| `phase_bindings` | `dict` | Yes | Maps protocol phase names to FFI symbols per dtype. Required when `protocol` is set. Schema: `{phase_name: {dtype: symbol_name}}`. |
| `pattern` | `OperationPattern` enum | No | Semantic pattern with computational metadata (see `type-system.md`). **MUST be stated in YAML**; never derived from operation name. Pattern carries complexity, FLOPS formula, dimensions, and default size progression. |
| `module` | `Module` enum | Yes | Library module that provides this operation: `"blas" \| "lapack" \| "fft"`. Used for backend resolution during availability computation. When null, operation is assumed to be provided by the primary backend. **MUST be stated in YAML when non-null**. |
| `description` | `string` | No | Human-readable documentation |
| `matrix_shape` | `MatrixShape` enum | Yes | Matrix/layout classification for docs/tests. Null for vector operations. **MUST be stated in YAML when non-null**; FORBIDDEN to derive from operation name. |
| `layout_mode` | `LayoutMode` enum | Yes | Memory layout mode: `standard \| packed \| banded \| diagonal`. Determines CBLAS layout support. Default: `standard`. **MUST be stated in YAML when non-standard**. See `derive_layout_support` in `derivation-registry.md`. |

**Note:** The canonical list of 12 dtypes (bool, i8, i16, i32, i64, u8, u16, u32, u64, f32, f64, c64, c128) is defined in `_resources/dtypes/core.yml` (loaded during Stage 1). Current BLAS/LAPACK operations only use the 4 BLAS-supported dtypes (f32, f64, c64, c128), but the system supports all 12 dtypes for future expansion to integer/boolean array operations.

**Derived:**

| Field | Type | Inputs (JMESPath) | Rule |
|-------|------|-------------------|------|
| `tier` | `Tier` enum | `level`, `module` | 1 -> "vector", 2/3 -> "matrix", null with module=fft -> "fft", null otherwise -> "lapack" |
| `test_meta` | `dict` | `pattern`, `variants[*].return_type`, `variants[*].params[*].role` | Aggregated test metadata for the operation |
| `bench_complexity` | `string` | `@type_system.OperationPattern[pattern].complexity` | Algorithmic complexity class from pattern metadata |
| `bench_flops_formula` | `string` | `@type_system.OperationPattern[pattern].flops_template` | FLOPS calculation formula from pattern metadata |
| `bench_dimensions` | `list[string]` | `@type_system.OperationPattern[pattern].dimensions` | Required dimension names from pattern metadata |
| `bench_size_progression` | `list[int]` | `@type_system.OperationPattern[pattern].size_progression` | Default benchmark sizes from pattern metadata |

**Note:** Benchmark configuration is now **derived** from `pattern` metadata, not stated as separate primitives. The `OperationPattern` enum carries computational characteristics (complexity, FLOPS formula, dimensions, size progression) that enable mechanical derivation of benchmark parameters. This eliminates hardcoded maps like `BENCHMARK_SHAPE_MAP`.

### Scope: Variant

**Primitives:**

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `c_name` | `Identifier` | No | FFI symbol name (e.g., "cblas_sdot") |
| `dtype` | `DType` enum | No | Data type: `bool \| i8 \| i16 \| i32 \| i64 \| u8 \| u16 \| u32 \| u64 \| f32 \| f64 \| c64 \| c128`. Currently, BLAS/LAPACK variants use only the 4 BLAS-supported dtypes (f32, f64, c64, c128). |
| `return_type` | `ReturnType` enum | No | C return type (semantic, not just spelling) |
| `matrix_shape` | `MatrixShape` enum | Yes | Matrix/layout classification override for this variant. **MUST be stated in YAML when present**; FORBIDDEN to derive from variant or operation name. |

**Derived:**

| Field | Type | Inputs (JMESPath) | Rule |
|-------|------|-------------------|------|
| `is_complex` | `bool` | `dtype` | dtype in ("c64", "c128") |
| `is_real` | `bool` | `dtype` | not dtype.is_complex (all non-complex dtypes are real) |
| `test_shape` | `TestShape` enum | `@parent.pattern`, `return_type`, `params[?role == 'inout_array']` | Classification for test generation (see below) |
| `supported` | `bool` | `params` | True unless explicitly overridden; output_scalar no longer forces false |
| `needs_output_scalar_wrapper` | `bool` | `params[?role == 'output_scalar']`, `dtype`, `return_type` | True when complex-return-via-pointer pattern exists |
| `param_groups` | `dict[str, list]` | `params[*].role` | Parameters bucketed by role |
| `cblas_args` | `list[dict]` | `params`, `param_groups` | Ordered argument list for FFI call |
| `wrapper_signature` | `dict` | `params`, `dtype`, `return_type`, `@parent.tier`, `param_groups`, `params[?role == 'output_scalar']`, `params[?role == 'output_array']`, `params[?conditional_on]` | High-level wrapper function signature |
| `layout_support` | `LayoutSupport` enum | `@parent.level` | What layouts CBLAS accepts: `"any"` (Level 2/3, use CBLAS_ORDER), `"vector"` (Level 1, arbitrary strides OK) |
| `contiguity_requirement` | `ContiguityRequirement` enum | `@parent.level` | What contiguity BLAS requires: `"major_dimension"` (Level 2/3, must be C or F contiguous), `"none"` (Level 1, strided access OK) |
| `needs_layout_parameter` | `bool` | `layout_support` | True when `layout_support == "any"` - indicates `CBLAS_ORDER` should be in cblas_args |
| `layout_requirement` | `LayoutRequirement` enum | `@parent.level`, `params[*].role` | Required array layout: `"c_contiguous"`, `"f_contiguous"`, `"any"`, or `null` |
| `layout_arrays` | `list[str]` | `params[?role == 'input_array' || role == 'inout_array']` | Array params that need layout checks |
| `layout_policy` | `LayoutPolicy` enum | `layout.policy`, `@target.binding.layout_policy`, `@target.substrate.layout_policy` | Effective layout policy (override > binding > language > strict) |
| `needs_copy_support` | `bool` | `layout_requirement` | True when copy logic may be required |

**test_shape derivation rule:**

Test shapes are derived by looking up `OperationPattern` metadata in `schema/types.yml`. The mapping is NOT hardcoded in the derivation function.

**Static patterns** (have `test_shape` metadata):
```
pattern=inplace_update                       → test_shape: inplace_vector
pattern=copy                                 → test_shape: vector_copy
pattern=swap                                 → test_shape: vector_copy
pattern=rotation                             → test_shape: inplace_vector
pattern=matrix_vector                        → test_shape: matrix_vector
pattern=matrix_matrix                        → test_shape: matrix_multiply
pattern=solve                                → test_shape: linear_solve
pattern=factorization                        → test_shape: factorization
pattern=decomposition                        → test_shape: decomposition
pattern=eigenvalue                           → test_shape: eigenvalue
pattern=fft                                  → test_shape: fft_1d
pattern=fft_real                             → test_shape: fft_1d
pattern=rank_update                          → test_shape: rank_update
pattern=triangular_solve                     → test_shape: triangular_solve
pattern=elementwise_unary                    → test_shape: vector_copy
pattern=elementwise_binary                   → test_shape: vector_copy
```

**Dynamic patterns** (have `test_shape_rule` metadata):
```
pattern=reduction + test_shape_rule=by_return_type:
  return_type∈{float,double}                 → scalar_reduction
  return_type∈{size_t,int,blasint}           → index_reduction
  return_type=void                           → scalar_no_return
  else                                       → ERROR (update test_shape_map in schema)

pattern=unary_reduction + test_shape_rule=by_return_type:
  (same as reduction)

pattern=transform + test_shape_rule=by_inout:
  has_inout_array=true                       → inplace_vector
  has_inout_array=false                      → vector_copy

unknown pattern                              → ERROR (add test_shape to schema)
```

**Key principle:** Adding a new pattern requires updating `schema/types.yml`, not the derivation code. The derivation is a pure lookup with no hardcoded pattern names.

**Complex Scalar Returns (output_scalar pattern):**

When a variant has:
- `dtype` in (`c64`, `c128`)
- `return_type: void`
- A parameter with `role: output_scalar`

This indicates the **CBLAS complex return convention**: the result is written to the `output_scalar` parameter rather than returned by value.

**Rationale:** C99 `_Complex` return-by-value has undefined ABI across platforms (MSVC uses struct return, GCC/Clang use register pairs, etc.). Return-by-pointer is universally portable.

**Example from annotations:**

```yaml
cdotu_sub:
  c_name: cblas_cdotu_sub
  dtype: complex64
  return_type: void
  params:
    # ... input params ...
  ret: {type: complex64*, role: output_scalar}
```

**Template impact:** Wrappers must:
1. Allocate temporary storage for the output scalar
2. Call the FFI function with pointer to temporary
3. Return the dereferenced value to the caller

The `needs_output_scalar_wrapper` derived field is `true` for variants with `output_scalar` params. These variants remain supported; templates must route them through the value-return transformation rather than treating them as unsupported.

**Layout fields:** `layout_support`, `contiguity_requirement`, and `needs_layout_parameter` collectively describe how CBLAS handles memory layout. These fields separate two orthogonal concerns:

1. **Layout (row vs column major):** CBLAS Level 2/3 functions accept a `CBLAS_ORDER` parameter (`CblasRowMajor=101`, `CblasColMajor=102`) as their first argument and handle both layouts natively via the transpose trick (C = A×B ⟺ C^T = B^T×A^T). Level 1 functions operate on vectors with arbitrary strides.

2. **Contiguity (gaps in memory):** Level 2/3 matrix operations require data to be contiguous along at least one dimension (C-contiguous or F-contiguous). Level 1 vector operations accept arbitrary strides.

**Key insight:** Row-major A has the same memory layout as column-major A^T. CBLAS exploits this: internally it may call FORTRAN BLAS with swapped operands and transposed flags. This is a zero-copy operation - no data movement required.

These fields are derived mechanically from `@parent.level` and `@parent.layout_mode`; templates MUST NOT infer layout rules by operation name.

**layout_mode semantics:**

| Value | Meaning | Layout Support |
|-------|---------|----------------|
| `standard` | Normal dense matrix storage | `"any"` - CBLAS_ORDER parameter works |
| `packed` | Triangular/symmetric packed storage (e.g., `spmv`, `tpmv`, `hpmv`) | `"column_only"` - Fortran column-major required |
| `banded` | Banded matrix storage (e.g., `gbmv`, `sbmv`) | `"column_only"` - CBLAS_ORDER transposition trick does not apply |
| `diagonal` | Diagonal matrix (layout agnostic) | `"any"` - no layout constraints |

**Rationale for packed/banded restrictions:** The CBLAS transpose trick (passing `CblasRowMajor` and having CBLAS internally swap operands) only works when memory can be reinterpreted. Packed formats store only the triangular portion; banded formats have a specific column-wise layout. Passing `CblasRowMajor` to these functions would cause silent data corruption.

#### Layout Support Algorithm

For a variant entity `V` with operation level `L` and layout mode `M`, the derivation MUST:

1. **If** `M = packed`:
   - Return `column_only` (packed formats require column-major)

2. **Else if** `M = banded`:
   - Return `column_only` (banded formats require column-major)

3. **Else if** `L = 1`:
   - Return `vector` (vectors with arbitrary strides)

4. **Else if** `L` is in `{2, 3}`:
   - Return `any` (standard matrices accept both layouts)

5. **Else**:
   - MUST raise `DerivationError` with message "Unknown level/layout_mode combination"

#### Contiguity Requirement Algorithm

For a variant entity `V` with operation level `L`, the derivation MUST:

1. **If** `L = 1`:
   - Return `none` (strided access OK for vectors)

2. **Else if** `L` is in `{2, 3}`:
   - Return `major_dimension` (must be C or F contiguous)

3. **Else**:
   - MUST raise `DerivationError` with message "Unknown level for contiguity"

#### Needs Layout Parameter Algorithm

For a variant entity `V` with derived `layout_support` value `LS`, the derivation MUST:

1. **If** `LS = any`:
   - Return `true` (include `CBLAS_ORDER` in cblas_args)

2. **Else if** `LS = vector`:
   - Return `false` (no layout parameter for Level 1)

3. **Else if** `LS = column_only`:
   - Return `false` (fixed column-major, no parameter needed)

4. **Else**:
   - MUST raise `DerivationError` with message "Unknown layout_support value"

**Stride computation:** Parameters with `role: stride` are auto-computed by wrappers. Templates derive stride values from array metadata using the formula defined in the memory model:

```
stride_param = array.strides[axis] // dtype.size
```

See `docs/memory-model/memory-model-rationale.md` section "BLAS Stride Requirements" for the complete specification. Key points:
- Polyarray uses byte strides internally; BLAS expects element strides
- Level 1 operations pass `incx`/`incy` directly from array strides
- Level 2/3 operations use `lda`/`ldb`/`ldc` as leading dimensions

### Scope: Parameter

**Primitives:**

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `name` | `Identifier` | No | Parameter name |
| `type` | `CType` | No | C type (e.g., "float*", "blasint") |
| `role` | `ParamRole` enum | No | Semantic role (see below) |
| `for` | `Identifier` | Yes | Links stride/dimension to its array |
| `source` | `ArgMappingSource` enum | Yes | Array source (self/other/dest) for multi-array operations; null means infer from position |
| `dimension_kind` | `DimensionKind` enum | Yes | What dimension this param represents (rows/cols/length); null means infer from param name |
| `wrapper_visibility` | `WrapperVisibility` enum | Yes | Override whether param appears in wrapper signature |
| `conditional_on` | `Identifier` | Yes | Name of option param that controls whether this output is computed |

**Derived:**

| Field | Type | Description |
|-------|------|-------------|
| `effective_wrapper_visibility` | `WrapperVisibility` enum | Resolved visibility: explicit override or default for role |
| `is_conditional` | `bool` | True if `conditional_on` is set |

**Parameter roles (`ParamRole` enum):**

| Role | Meaning | Direction |
|------|---------|-----------|
| `input_array` | Read-only input buffer | in |
| `output_array` | Write-only output buffer | out |
| `inout_array` | Read-write buffer (modified in place) | inout |
| `input_scalar` | Scalar value passed by value | in |
| `output_scalar` | Scalar returned via pointer | out |
| `inout_scalar` | Scalar modified in place | inout |
| `dimension` | Array length or matrix dimension | in |
| `stride` | Memory stride between elements | in |
| `leading_dim` | Leading dimension of matrix | in |
| `transpose` | Transpose flag | in |
| `uplo` | Upper/lower triangle selector | in |
| `diag` | Diagonal type selector | in |
| `side` | Left/right side selector | in |
| `scalar` | Generic scalar (ambiguous role) | in |

### Fixture Fields (Evaluated, Not a Derivation Scope)

**Primitives:**

| Field | Type | Description |
|-------|------|-------------|
| `inputs` | dict | Named input arrays/scalars |
| `expr` | string | NumPy expression defining expected result |

**Evaluated (not derived):**

| Field | Inputs (JMESPath) | How |
|-------|-------------------|-----|
| `expected` | `inputs`, `expr` | Execute numpy expression with inputs |

**Why evaluated, not derived:** Fixture evaluation calls numpy, which is I/O. The derivation registry only contains pure functions. Evaluated fields use the same query syntax but are processed outside the registry.

---

## Protocol Domain

### Scope: Protocol

**Primitives:**

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `name` | `Identifier` | No | Protocol identifier |
| `description` | `string` | No | Human-readable documentation |

**Derived:**

| Field | Type | Inputs (JMESPath) | Rule |
|-------|------|-------------------|------|
| `protocol_shape` | `ProtocolShape` enum | `handles[*].visibility`, `handles[*].parent`, `phases[*].type`, `phases[*].api` | Classification (see below) |
| `needs_raii` | `bool` | `protocol_shape` | RAII_TYPE or SESSION_WITH_CHILDREN |
| `needs_destroy_checked` | `bool` | `phases[?type == 'Consume' && may_fail && !ignore_errors]` | Consume with may_fail=true and ignore_errors=false |
| `needs_wrapper_lock` | `bool` | `needs_raii`, `@target.language`, `handles[?thread_safety.usage != 'single_threaded']` | Thread-safe wrapper state for GC languages (see below) |
| `needs_global_lock` | `bool` | `phases[?type == 'MutateGlobal']`, `thread_config`, `protocol_shape`, `handles` | True if protocol requires process-wide global lock. Triggered by: (1) MutateGlobal with process_global scope, OR (2) handles with `thread_safety.creation: single_threaded` |
| `has_internal_handles` | `bool` | `handles[?visibility == 'internal']` | Any handle with visibility=internal |
| `public_handles` | `list[Handle]` | `handles[?visibility == 'public']` | Handles with visibility=public |
| `error_modes` | `list[FailureMode]` | `phases[?may_fail].failure_mode` | Collected failure modes across phases |

**protocol_shape derivation rule:**

Values are defined in `protocol-algebra.md` (canonical source):

| Value | Meaning |
|-------|---------|
| `query` | No handles, pure read, no side effects |
| `global_state` | No handles, mutates global state |
| `raii_type` | Public Create + Consume → wrapper struct |
| `internal_workspace` | Only internal handles → function with hidden alloc |
| `session_with_children` | Outer handle + per-call inner handles |
| `leaky_handle` | Create without Consume (caller manages lifetime) |
| `borrowed_handle` | Uses handle created elsewhere, never destroys it |

#### Protocol Shape Classification Algorithm

For a protocol entity `P` with handles `H` and phases `PH`, the derivation MUST:

1. **If** `P` has no public handles AND has internal handles:
   - Return `internal_workspace`

2. **Else if** `P` has no handles AND any phase in `PH` has `kind = mutate_global`:
   - Return `global_state`

3. **Else if** `P` has no handles:
   - Return `query`

4. **Else if** `P` has a public `Create` phase AND a public `Consume` phase AND any handle has `parent_handle` set:
   - Return `session_with_children`

5. **Else if** `P` has a public `Create` phase AND a public `Consume` phase:
   - Return `raii_type`

6. **Else if** `P` has a public `Create` phase AND no `Consume` phase:
   - Return `leaky_handle`

7. **Else if** `P` has a public `Use` phase AND no `Create` phase:
   - Return `borrowed_handle`

8. **Else**:
   - Return `query`

**Future direction (v2.0+):** Protocol shapes should eventually be derived from algebraic normal forms rather than ad-hoc pattern matching. When protocols have formal normal forms (see `protocol-algebra.md` Algebraic Laws), the classification becomes:

| Normal Form | Shape |
|-------------|-------|
| `Query` | QUERY |
| `MutateGlobal` | GLOBAL_STATE |
| `Create(H) ; Use(H)* ; Consume(H)` | RAII_TYPE |
| `Create(H_outer) ; (Create(H_inner) ; ... ; Consume(H_inner))* ; Consume(H_outer)` | SESSION_WITH_CHILDREN |

This makes template selection provably correct - protocols with equivalent normal forms will select equivalent templates. See `protocol-algebra.md` for the algebraic laws that govern protocol composition and equivalence.

**needs_wrapper_lock derivation rule:**

Wrappers in GC languages (Python, Java, Go) maintain a `_destroyed` flag. If two threads race to destroy, this causes double-free. The `needs_wrapper_lock` field determines whether to generate a mutex around lifecycle state.

#### Needs Wrapper Lock Algorithm

For a protocol entity `P` with target language `L` and thread safety `TS`, the derivation MUST:

1. **If** `P.needs_raii = false`:
   - Return `false`

2. **Else if** `L` is in `{rust, c, zig}`:
   - Return `false` (ownership semantics or manual management)

3. **Else if** `L` is in `{python, java, go}` AND `TS.usage != single_threaded`:
   - Return `true`

4. **Else**:
   - Return `false` (opt-in via annotation)

When `true`, the generated wrapper MUST include mutex protection for the `_destroyed` flag.

### Scope: Handle

**Primitives:**

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `name` | `Identifier` | No | Handle identifier |
| `c_type` | `CType` | No | FFI type (e.g., "fftw_plan") |
| `lifetime_backend` | `LifetimeBackend` enum | No | Memory location: `heap \| stack \| global` |
| `visibility` | `Visibility` enum | No | Exposure: `public \| internal` (default: `public`) |
| `thread_safety` | `object` | Yes | Backend's thread-safety contract |
| `parent` | `HandleRef` | Yes | Parent handle name (for nested handles) |
| `sharing` | `Sharing` enum | No | Sharing mode: `shared \| exclusive` (default: `exclusive`) |

**`LifetimeBackend` semantics:**

| Value | Meaning | Needs Consume? |
|-------|---------|----------------|
| `heap` | Backend allocates, caller must free | Yes |
| `stack` | Caller's stack frame, automatic cleanup | Usually no |
| `global` | Singleton/static, never freed | No |

**`Visibility` semantics:**

| Value | Meaning | Wrapper Type |
|-------|---------|--------------|
| `public` | Exposed to caller | Struct with handle field |
| `internal` | Hidden from caller | Simple function |

### Scope: Phase

**Primitives:**

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `name` | `Identifier` | No | Phase identifier |
| `type` | `PhaseType` enum | No | Semantic category: `Create \| Use \| Configure \| Consume \| Query \| MutateGlobal` |
| `handles` | `list[HandleRef]` | No | Handles this phase affects |
| `api` | `string` | No | Exposure: public, internal |
| `may_fail` | `bool` | No | Whether phase can return error |
| `ignore_errors` | `bool` | Yes | Swallow errors in RAII cleanup |
| `multiplicity` | `Multiplicity` enum | Yes | How many times callable: `once \| many \| optional` (default: `once`) |
| `failure_mode` | `FailureMode` enum | Yes | Error type when `may_fail=true` |
| `async_destroy` | `bool` | Yes | For `Consume` phases: true if destroy is asynchronous |
| `async_cleanup` | `bool` | Yes | Required when `async_destroy: true` |
| `sync_before_destroy` | `bool` | Yes | Required when `async_destroy: true` |
| `thread_config` | `object` | Yes | For `MutateGlobal` phases (see below) |

**`thread_config` structure (for `MutateGlobal` phases):**

| Field | Type | Description |
|-------|------|-------------|
| `scope` | `ThreadConfigScope` enum | `process_global \| thread_local` |
| `safe_when` | `ThreadConfigSafeWhen` enum | `before_first_use \| single_threaded \| always` |
| `locking_ownership` | `LockingOwnership` enum | `internal \| external` (default: `external`). Determines whether the wrapper generates a lock (`internal` → safe API) or expects caller to synchronize (`external` → unsafe API in Rust/Zig). |

**`PhaseType` enum semantics:**

| Type | Semantics | Handle Effect |
|------|-----------|---------------|
| `Create` | Allocates resource, returns handle | Produces owned handle |
| `Use` | Borrows handle, performs computation (read-only) | Handle unchanged |
| `Configure` | Borrows handle, modifies internal state | Handle unchanged |
| `Consume` | Takes ownership, releases resource | Handle destroyed |
| `Query` | Pure computation, returns information | No handle effect |
| `MutateGlobal` | Side effect on global/external state | No handle effect |

---

## Method Domain

Methods are the user-facing Array API (`spec/array.yml`). They bridge to BLAS/LAPACK operations via the **unified derivation registry**.

**See `facts.md` for the fact type catalog (precondition types, result kinds, etc.) and `derivation-registry.md` for the mechanism.**

### Scope: Method

Methods are defined in `spec/array.yml`. Each method maps to zero or more BLAS/LAPACK operations via a **reference** (not structural containment).

**Primitives (from spec/array.yml):**

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `name` | `Identifier` | No | Method name (e.g., "dot", "solve") |
| `operation` | `OperationRef` | Yes | Backing BLAS/LAPACK operation name (reference) |
| `description` | `string` | No | Human-readable documentation |
| `preconditions` | `list[Precondition]` | No | Required conditions (see `type-system.md` for types) |
| `params` | `list[MethodParam]` | No | Method parameters |
| `result` | `Result` | No | Return type specification |
| `category` | `string` | Yes | Method category (e.g., view, predicate, elementwise, reduction) |
| `transform` | `string` | Yes | View transform algorithm key (resolved via `schema/runtime.yml`) |
| `predicate` | `string` | Yes | Predicate key (e.g., `c_contiguous`, `dense`) |
| `elementwise_op` | `Identifier` | Yes | Elementwise operator key (e.g., `add`, `gt`) |
| `broadcast` | `bool` | No | Whether method broadcasts inputs to common shape (default: false) |
| `array_method_pattern` | `ArrayMethodPattern` enum | No | Rendering pattern for method invocation style: `copy \| reduction \| inplace \| matmul \| matvec \| outer \| solve \| factorization \| decomposition \| predicate`. Required for BLAS/LAPACK-backed methods; null for view/element-access methods. FORBIDDEN to derive from method name or result kind. |
| `reduction_spec` | `ReductionSpec` | Yes | Specification for loop-based reductions. Contains `binary_op` (add, multiply, maximum, minimum, logical_or, logical_and), `identity` (0, 1, dtype_min, dtype_max, false, true), and `result_kind` (value or index). Required when `array_method_pattern` is `reduction` and no backing BLAS operation. See `reductions.md`. |
| `dtype_constraint` | `string` | Yes | Restricts valid dtypes: `real` (excludes complex), `ordered` (excludes complex), `integer`, `float`, `same`, `promotable`. Used for operations like max/min that don't support complex numbers. |

**Method parameter structure (`MethodParam`):**

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `name` | `Identifier` | No | Parameter name |
| `kind` | `ParamKind` enum | No | Parameter kind (see `type-system.md`) |
| `dtype_constraint` | `DTypeConstraint` enum | Yes | Dtype matching rule: `same` (arrays must match) or `promotable` (scalars cast to array dtype). Default: `same`. See type-promotion.md. |
| `optional` | `bool` | No | Whether parameter is optional (default: `false`) |
| `default` | `any` | Yes | Default value when optional |

**Result structure (`Result`):**

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `kind` | `ResultKind` enum | No | Result kind (see `type-system.md`) |
| `dtype_from` | `string` | Yes | Which parameter determines result dtype |
| `dtype_override` | `DType` | Yes | Force result to specific dtype (overrides dtype_from). Used for special cases like integer division → float64. See type-promotion.md §Integer Division. |
| `expr` | `string` | Yes | Named expression result |
| `elements` | `list` | Yes | For tuple returns; each element is a dict with `name` and `shape` facts |

**dtype_override usage:**

When `dtype_override` is set, the result dtype is the specified value regardless of input dtypes. This is used for operations with non-standard promotion rules:

```yaml
# spec/array.yml
div:
  result:
    kind: array
    dtype_override: float64  # Always float64, even for int32 / int32
```

Derivations check `dtype_override` first; if null, fall back to `dtype_from`.

**Derived (by derivation registry with METHOD scope):**

| Field | Type | Inputs (JMESPath) | Rule |
|-------|------|-------------------|------|
| `preconditions_facts` | `list[dict]` | `preconditions` | Build renderable precondition facts |
| `method_params` | `list[dict]` | `params` | Build parameter facts with kinds |
| `result_facts` | `dict` | `result` | Build result facts (kind, dtype_from, etc.) |
| `blas_op` | `dict \| null` | `@resolved.operation` | Build BLAS variant mapping (see below) |
| `call_pattern` | `dict` | `name`, `@target.binding.call_style` | Determine how Array calls BLAS |
| `effective_call_pattern` | `dict` | `call_pattern`, `availability` | Availability-aware call pattern (post-availability) |
| `view_impl_facts` | `dict \| null` | `transform`, `predicate`, `category`, `result` | Implementation facts for view/predicate/element-access; `transform` resolves to a runtime algorithm key from `schema/runtime.yml` |
| `method_impl_style` | `str` | `blas_op`, `view_impl_facts` | Single dispatch key for method body rendering |
| `is_broadcast_op` | `bool` | `broadcast` | `true` if method broadcasts inputs |
| `broadcast_pattern` | `BroadcastPattern` | `params`, `broadcast` | Pattern for shape computation (see below) |
| `iteration_strategy` | `IterationStrategy` | `broadcast_pattern`, `@target` | Loop strategy for codegen (see below) |
| `result_shape_facts` | `dict` | `result`, `method_params`, `array_method_pattern`, `broadcast_pattern` | Renderable result shape facts (see below) |
| `reduction_impl` | `ReductionImpl` enum | `operation`, `reduction_spec` | Implementation strategy: `blas` (FFI call), `loop` (generated iteration), or `null` (not a reduction) |
| `reduction_iteration_strategy` | `str` | `reduction_impl`, `params[?kind == 'axis_spec']` | Iteration strategy for loop-based reductions: `reduce_all`, `reduce_axis`, `reduce_multi`, `reduce_dispatch` |
| `reduction_identity_expr` | `str` | `reduction_spec.identity`, `dtype` | Resolved identity expression for codegen (e.g., `"0"`, `"-INFINITY"`, `"INT64_MIN"`) |
| `needs_index_tracking` | `bool` | `reduction_spec.result_kind` | `true` when reduction must track element indices (index reductions) |
| `reduction_comparator` | `str \| null` | `reduction_spec.binary_op`, `reduction_spec.result_kind` | Comparison operator for index reductions (`>` for maximum, `<` for minimum); null otherwise |
| `reduction_result_dtype` | `DType` | `reduction_spec.result_kind`, `result.dtype_from` | Result dtype for reductions (`i64` for index reductions, otherwise `dtype_from`) |
| `reduction_uses_identity` | `bool` | `reduction_spec.result_kind` | `false` for index reductions (start from first element), `true` otherwise |

**See broadcasting.md §Derivation Rules for full specifications.**

#### Broadcast Pattern Algorithm

For a method entity `M` with parameters `P` and broadcast flag `B`, the derivation MUST:

1. **If** `B = false` (broadcast not enabled):
   - Return `none`

2. **Let** `array_params` = parameters in `P` where `kind` is in `{array, array_or_scalar}`

3. **If** `len(array_params) = 2`:
   - Return `binary`

4. **Else if** `len(array_params) > 2`:
   - Return `nary`

5. **Else** (0 or 1 array params):
   - Return `none` (cannot broadcast)

#### Iteration Strategy Algorithm

For a method entity `M` with derived `broadcast_pattern` value `BP` and parameters `P`, the derivation MUST:

1. **If** `BP = none`:
   - **Let** `has_scalar` = any parameter in `P` has `kind = scalar`
   - **If** `has_scalar = true`: Return `scalar`
   - **Else**: Return `same_shape`

2. **Else if** `BP = binary`:
   - Return `broadcast_binary`

3. **Else** (`BP = nary`):
   - Return `broadcast_nary`

#### Reduction Implementation Algorithm

For a method entity `M` with `operation` reference `O` and `reduction_spec` field `RS`, the derivation MUST:

1. **If** `O` is not null:
   - Return `blas` (has operation reference, use FFI call)

2. **Else if** `RS` is not null:
   - Return `loop` (has reduction spec, generate iteration)

3. **Else**:
   - Return `null` (not a reduction)

#### Reduction Iteration Strategy Algorithm

For a method entity `M` with derived `reduction_impl` value `RI` and parameters `P`, the derivation MUST:

1. **If** `RI != loop`:
   - Return `null` (not a loop-based reduction)

2. **Let** `axis_params` = parameters in `P` where `kind = axis_spec`

3. **If** `axis_params` is empty:
   - Return `reduce_all`

4. **Else**:
   - Return `reduce_dispatch` (templates emit runtime dispatch code)

**Runtime dispatch note:** When `reduction_iteration_strategy = reduce_dispatch`, templates MUST emit runtime dispatch code. The actual strategy (`reduce_all`, `reduce_axis`, `reduce_multi`) is determined at runtime by inspecting the `axis` argument. See `reductions.md` for template requirements.

**Reference resolution:** Methods reference operations by name (`operation: "dot"`). During IR normalization, this is resolved to `_resolved_operation`, enabling `@resolved.operation.*` queries. See `pipeline.md`.

**blas_op structure:**

The `blas_op` derived field contains BLAS variant mapping with the following structure:

```python
blas_op = {
    "name": str,              # Operation name (e.g., "dot")
    # Dtype keys use canonical names (f32, f64, c64, c128), not aliases
    # Values are full variant dicts, or None if dtype not supported
    "f32": {                  # Full variant object for float32
        "name": str,          # e.g., "sdot"
        "dtype": str,         # "f32"
        "c_name": str,        # e.g., "cblas_sdot"
        # ... other variant fields
    } | None,
    "f64": {...} | None,      # float64 variant or None
    "c64": {...} | None,      # complex64 variant or None
    "c128": {...} | None,     # complex128 variant or None
    "arg_map": {              # Map from FFI param name to source
        "param_name": {
            "kind": str,      # "length" | "data" | "literal" | "scalar_ptr" | "stride"
            "source": str,    # Array parameter name (for length/data/stride)
            "value": any,     # Literal value (for kind=literal)
        },
        # ... other params
    }
}
```

The `arg_map` sub-structure describes how each FFI parameter maps to method inputs:

| `kind` | Meaning | Required Fields |
|--------|---------|-----------------|
| `length` | Array length from source array | `source` (array param name) |
| `data` | Data pointer from source array | `source` (array param name) |
| `data_mut` | Data pointer for mutable array | `source` (array param name) |
| `stride` | Stride value for array | `source` (array param name) |
| `literal` | Constant value | `value` (the constant) |
| `scalar_ptr` | Scalar argument passed by pointer (dtype-aware) | derived (uses param or literal) |
| `param` | Method parameter | `name` (parameter name) |
| `rows` | Matrix row count | `source` (array param name) |
| `cols` | Matrix column count | `source` (array param name) |
| `leading_dim` | Leading dimension | `source` (array param name) |
| `layout` | Row/column major flag | `value` (enum literal) |
| `enum_literal` | Enum literal value | `value` (enum member) |
| `output_scalar` | Output scalar pointer | - |

When `blas_op` is `null`, the method has no backing BLAS operation (e.g., view/predicate methods).

**`result_shape_facts` structure:**

`result_shape_facts` is a METHOD-scope derived field that describes how to compute the
shape of any allocated result array(s). It is a **render-only** fact: templates
consume it but do not infer shapes from method names or parameter names.

**Top-level structure:**
```python
result_shape_facts = {
    "kind": str,        # "none" | "self" | "param" | "broadcast" | "axes" | "min_dim" | "conditional" | "tuple"
    # Optional fields by kind:
    "param": str,       # Parameter name (kind="param" or conditional param)
    "sources": list[dict], # e.g., [{"source": "self"}, {"source": "param", "param": "other"}] (kind="broadcast")
    "dims": list[dict], # e.g., [{"source": "self", "axis": 0}, {"source": "param", "param": "other", "axis": 1}] (kind="axes")
    "source": dict,     # {"source": "self" | "param", "param": "..."} (kind="min_dim")
    "when_true": dict,  # Shape fact (kind="conditional")
    "when_false": dict, # Shape fact (kind="conditional")
    "elements": list[dict],  # Tuple element shapes (kind="tuple")
}
```

**Shape fact kinds:**

| Kind | Meaning | Required Fields |
|------|---------|-----------------|
| `none` | No result allocation | - |
| `self` | Same shape as receiver | - |
| `param` | Same shape as a named array param | `param` |
| `broadcast` | Broadcast result over sources | `sources` |
| `axes` | Shape built from specific axes | `dims` |
| `min_dim` | Vector of length min(self.shape) or min(param.shape) | `source` |
| `conditional` | Shape selected by boolean param | `param`, `when_true`, `when_false` |
| `tuple` | Multiple result arrays | `elements` |

**Tuple element format:**
```python
{
  "name": str,
  "shape": { ...shape fact... }
}
```

**Coverage enforcement:** METHOD derivations are required to populate all five derived fields for **every** method, including view/predicate methods with no backing operation (`blas_op` becomes `null`). Missing derived fields are generation errors, not warnings.

**Key difference from Variant scope:**

| Aspect | Variant | Method |
|--------|---------|--------|
| Parent | Structural (`Operation` contains `Variant`) | None |
| Reference | None | Named reference via `operation` field |
| Access pattern | `@parent.pattern` | `@resolved.operation.tier` |

---

## Complete Field Summary

### Primitives (~36 fields)

**DType domain (~4):**
- `dtype.name`, `dtype.size`, `dtype.alignment`, `dtype.groups`

**Operation domain (~10):**
- `operation.name`, `operation.level`, `operation.pattern`, `operation.description`, `operation.matrix_shape`
- `variant.c_name`, `variant.dtype`, `variant.return_type`, `variant.matrix_shape`
- `param.name`, `param.type`, `param.role`, `param.for`

**Protocol domain (~12):**
- `protocol.name`, `protocol.description`
- `handle.name`, `handle.c_type`, `handle.lifetime_backend`, `handle.visibility`, `handle.thread_safety`, `handle.parent`
- `phase.name`, `phase.type`, `phase.handles`, `phase.api`, `phase.may_fail`, `phase.ignore_errors`, `phase.multiplicity`, `phase.failure_mode`

**Method domain (~9):**
- `method.name`, `method.operation`, `method.description`
- `method.preconditions`, `method.params`, `method.result`
- `method.array_method_pattern`, `method.reduction_spec`, `method.dtype_constraint`

### Derived (~53 fields)

**DType-level (~25):**

| Field | Stability |
|-------|-----------|
| `rust_type` | core |
| `rust_vec_type` | auxiliary |
| `rust_ptr_type` | auxiliary |
| `rust_mut_ptr_type` | auxiliary |
| `storage_variant` | core |
| `python_numpy` | core |
| `python_ctype` | core |
| `python_cffi` | core |
| `python_struct_format` | auxiliary |
| `go_type` | core |
| `go_cgo_type` | core |
| `c_type` | core |
| `zig_type` | core |
| `is_complex` | core |
| `is_float` | core |
| `is_integer` | core |
| `is_bool` | core |
| `is_signed` | core |
| `is_unsigned` | core |
| `is_ordered` | core |
| `is_numeric` | core |
| `is_real` | core |
| `blas_supported` | core |
| `dtype_min` | auxiliary |
| `dtype_max` | auxiliary |
| `zero_literal` | auxiliary |
| `one_literal` | auxiliary |

**Operation-level (6):**

| Field | Stability |
|-------|-----------|
| `tier` | core |
| `test_meta` | auxiliary |
| `bench_complexity` | core |
| `bench_dimensions` | core |
| `bench_size_progression` | auxiliary |
| `bench_flops_formula` | auxiliary |

**Variant-level (7):**

| Field | Stability |
|-------|-----------|
| `is_complex` | core |
| `is_real` | core |
| `test_shape` | core |
| `supported` | core |
| `param_groups` | auxiliary |
| `cblas_args` | auxiliary |
| `wrapper_signature` | auxiliary |

**Protocol-level (8):**

| Field | Stability |
|-------|-----------|
| `protocol_shape` | core |
| `needs_raii` | auxiliary |
| `needs_destroy_checked` | auxiliary |
| `needs_wrapper_lock` | auxiliary |
| `needs_global_lock` | auxiliary |
| `is_unsafe_fn` | auxiliary |
| `has_internal_handles` | auxiliary |
| `public_handles` | auxiliary |
| `error_modes` | auxiliary |

**Method-level (17):**

| Field | Stability | Description |
|-------|-----------|-------------|
| `preconditions_facts` | auxiliary | Renderable precondition facts |
| `method_params` | auxiliary | Parameter facts with kinds |
| `result_facts` | auxiliary | Result facts (kind, dtype_from, etc.) |
| `result_shape_facts` | auxiliary | Renderable result shape facts |
| `blas_op` | auxiliary | BLAS variant mapping |
| `call_pattern` | core | Call pattern (style, dispatcher) |
| `effective_call_pattern` | core | Availability-aware call pattern |
| `view_impl_facts` | auxiliary | View/predicate/element-access facts |
| `method_impl_style` | core | Single dispatch key for method body |
| `broadcast_pattern` | auxiliary | Broadcast pattern for shape computation |
| `reduction_impl` | core | Implementation strategy (blas/loop/null) |
| `reduction_iteration_strategy` | auxiliary | Iteration strategy for loop reductions |
| `reduction_identity_expr` | auxiliary | Resolved identity expression for codegen |
| `needs_index_tracking` | auxiliary | `true` for index reductions |
| `reduction_comparator` | auxiliary | Comparator for index reductions (`>`, `<`) |
| `reduction_result_dtype` | auxiliary | Result dtype for reductions |
| `reduction_uses_identity` | auxiliary | `false` for index reductions |

### Evaluated (~1 field)

- `fixture.expected` - computed by numpy, not pure derivation

### Availability Fields (~2 fields)

Availability fields are added during the **Availability stage** (Stage 3), not by the derivation registry. They depend on the `GenerationTarget` and determine what can be generated.

**Variant-level:**

| Field | Type | Description |
|-------|------|-------------|
| `availability.status` | `available \| unavailable \| degraded` | Whether variant can be generated for this target |
| `availability.reason` | `null \| backend_missing \| binding_limited \| platform_unsupported \| dtype_unsupported \| variant_unsupported \| manual_override` | Why variant is unavailable/degraded |
| `availability.fallback` | `string \| null` | Alternative variant name for degraded cases |

**Method-level:**

| Field | Type | Description |
|-------|------|-------------|
| `availability.status` | `available \| unavailable \| partial` | Whether method can be generated |
| `availability.available_variants` | `list[string]` | Variants that can be generated |
| `availability.unavailable_variants` | `list[{name, reason}]` | Variants that cannot be generated |
| `availability.fallback_method` | `string \| null` | Alternative method if unavailable |

**Why separate from Derived fields:**
- Availability depends on `GenerationTarget`, not just the entity's primitives
- Different targets produce different availability for the same entity
- Computed after all enrichment is complete

See `pipeline.md` Stage 3 for computation rules and template contracts.

### Derivation Stability Tiers

Derived fields have different stability guarantees. This classification guides template authors and downstream tooling on which fields are safe to depend on directly.

**Core Derived Fields (Stable)**

Semantics are frozen and MUST NOT change without a major version bump. Templates and external tooling may depend on exact values.

| Field | Scope | Description |
|-------|-------|-------------|
| `tier` | Operation | Complexity tier (vector/matrix) |
| `test_shape` | Variant | Test classification |
| `supported` | Variant | Whether variant can be generated |
| `is_complex` | Variant | True for complex dtypes (c64, c128) |
| `is_real` | Variant | True for non-complex dtypes (all except c64, c128) |
| `protocol_shape` | Protocol | Lifecycle pattern classification |
| `call_pattern` | Method | Invocation style |
| `effective_call_pattern` | Method | Availability-aware invocation style |
| `method_impl_style` | Method | Single dispatch key for method body |
| `reduction_impl` | Method | Implementation strategy (blas/loop/null) |

**Auxiliary Derived Fields (Evolvable)**

Implementation details that may change in minor versions. Templates should use these but not expose them in public APIs or make strong assumptions about their exact structure.

| Field | Scope | Description |
|-------|-------|-------------|
| `param_groups` | Variant | Parameter grouping (internal organization) |
| `cblas_args` | Variant | FFI argument ordering (internal) |
| `wrapper_signature` | Variant | May evolve as new patterns emerge |
| `blas_op` | Method | Internal linkage to BLAS variant |
| `test_meta` | Operation | Aggregated test metadata |
| `needs_raii` | Protocol | Derived from protocol_shape |
| `needs_destroy_checked` | Protocol | Derived from phase analysis |
| `needs_wrapper_lock` | Protocol | GC language thread safety |
| `needs_global_lock` | Protocol | Process-wide lock requirement |
| `is_unsafe_fn` | Protocol | Whether function requires `unsafe` marker (Rust/Zig). False when `locking_ownership: internal`. |
| `has_internal_handles` | Protocol | Handle visibility analysis |
| `public_handles` | Protocol | Handle visibility filter |
| `error_modes` | Protocol | Collected failure modes |
| `preconditions_facts` | Method | Renderable precondition facts |
| `method_params` | Method | Parameter facts with kinds |
| `result_facts` | Method | Result facts (kind, dtype_from, etc.) |
| `result_shape_facts` | Method | Renderable result shape facts |
| `view_impl_facts` | Method | View/predicate/element-access facts |
| `reduction_iteration_strategy` | Method | Iteration strategy for loop reductions |
| `reduction_identity_expr` | Method | Resolved identity expression for codegen |

**Classification Policy:** When adding new derived fields, authors MUST classify them as Core or Auxiliary. Core fields require RFC-level review before semantic changes.

---

## Derivation Principles

A derivation is **principled** if:

1. **Composes from primitives.** Inputs are stated fields, not entity names.
2. **Expresses the actual rule.** "reduction + float return → scalar_reduction" not "dot → scalar_reduction"
3. **Is predictable.** Given primitives, anyone derives the same result.
4. **Fails explicitly.** Unknown combinations → error, not silent default.

**Allowed:**
```python
# Works from level field, knows nothing about "dot"
tier = "vector" if level == 1 else "matrix"
```

**Forbidden:**
```python
# Hardcoded map using operation names
TEST_SHAPE_MAP = {"dot": "scalar_reduction", ...}
```

**Enforcement:** All derived fields (e.g., `tier`, `test_shape`, `supported`, `wrapper_signature`) MUST be computed by the derivation registry. Templates and handwritten code MUST NOT recompute or override these values.
Missing derived fields at render time are generation failures (fail-fast), not warnings. Registry queries are validated against the canonical schema before enrichment runs.

---

## Validation Rules

### Operation Validation

1. **Required primitives exist:** `level`, `pattern` must be present
2. **Derivations succeed:** All combinations must be classifiable
3. **No unknown combinations:** Derivation functions error on unhandled cases

### Protocol Validation

Protocol well-formedness rules (create-before-use, single-consume, nested cleanup) are defined in `protocol-algebra.md`. The rules are enforced during the Enrichment stage - see `pipeline.md` for timing.

### Phase Type Constraints

| Phase Type | Required | Constraints |
|------------|----------|-------------|
| `Create` | `handles`, `may_fail` | At least one handle |
| `Use` | `handles` | Handle must exist |
| `Configure` | `handles` | Handle must exist |
| `Consume` | `handles` | Handle must exist, not yet consumed |
| `Query` | - | No handle required |
| `MutateGlobal` | - | No handle required |

### Backend Validation

**Integer model validation (critical for FFI correctness):**

| Rule | Validation | Error |
|------|------------|-------|
| **Required field** | `backend.integer_model` MUST be one of: `lp64`, `ilp64`, `detect` | `E_MISSING_INTEGER_MODEL: Backend {name} does not declare integer_model` |
| **Detect resolution** | If `integer_model: detect`, detection MUST succeed at generation time (symbol probe, preprocessor probe, config file). `POLYARRAY_INTEGER_MODEL=lp64|ilp64` is a supported override. | `E_DETECTION_FAILED: Could not detect integer model for {backend}. Set explicitly.` |
| **Platform compatibility** | `ilp64` + `platform: wasm` is invalid (32-bit pointers) | `E_ILP64_WASM_CONFLICT: ILP64 backend incompatible with 32-bit WASM platform` |
| **Binding consistency** | Binding type mappings MUST use resolved `blasint` type | `E_BLASINT_MISMATCH: Binding uses int32 but backend declares ilp64` |

**Validation timing:**
- `integer_model: lp64` or `ilp64` - validated at schema load (Stage 1)
- `integer_model: detect` - resolved during Loading (Stage 1), **before** enrichment begins

**Critical:** Detection MUST happen in Stage 1 because `wrapper_signature` derivation (Stage 2) requires concrete `blasint` type sizes. See `pipeline.md` for the probe implementation.

**CLI validation command:**

```bash
# Check integer model consistency for a backend
polyarray validate --backend=openblas --check=integer_model

# Output on success:
# Backend: openblas
# Integer model: lp64
# blasint type: int32
# Platform compatibility: native (ok), wasm (ok)

# Output on mismatch:
# ERROR: Backend declares ilp64 but linked libopenblas uses LP64 symbols
# HINT: Rebuild OpenBLAS with INTERFACE64=1 or change integer_model to lp64
```

**Runtime mismatch detection (optional but recommended):**

Generated bindings SHOULD include a runtime assertion that validates `sizeof(blasint)` matches the compiled assumption. This catches misconfiguration when switching BLAS libraries.

```c
// In generated C binding
#include <assert.h>
#include <cblas.h>

// LP64 expectation
static_assert(sizeof(blasint) == 4,
    "BLAS integer model mismatch: expected LP64 (32-bit blasint)");

// Or ILP64 expectation
static_assert(sizeof(blasint) == 8,
    "BLAS integer model mismatch: expected ILP64 (64-bit blasint)");
```

---

## Extension Fields

Custom fields can be added to annotations using the `x_` prefix:

```yaml
operation:
  name: custom_gemm
  level: 3
  pattern: matrix_matrix
  x_cost_model: "O(n^3)"        # Extension field
  x_autotuning_hint: batch      # Extension field
```

**Constraints:**
- Extension fields MUST use `x_` prefix to avoid collisions with future spec fields
- Extension fields are **preserved during enrichment** and **passed to templates**
- Standard templates ignore extension fields; custom templates may consume them
- Extension fields are NOT available as derivation inputs (use derivation registry instead)
- The `x_` prefix is **validated at load time**: fields starting with `x` but not `x_` trigger a warning

**Template access:**

```jinja2
{# Extension fields are accessible in template context #}
{% if operation.x_cost_model %}
  // Cost model: {{ operation.x_cost_model }}
{% endif %}

{% for key, value in operation.items() if key.startswith('x_') %}
  // Extension: {{ key }} = {{ value }}
{% endfor %}
```

#### Extension Field Validation Algorithm

For an entity `E` with name `N` and field keys `K`, the validator MUST:

1. **Initialize** `warnings` as empty list

2. **For each** key `k` in `K`:
   - **If** `k` starts with `x` AND `k` does NOT start with `x_`:
     - Append warning: `"{N}: field '{k}' looks like extension field but missing underscore. Did you mean 'x_{k[1:]}'?"`

3. **Return** `warnings`

**Note:** This validation catches likely typos where extension fields are missing the required underscore separator (e.g., `xhint` instead of `x_hint`).

**When to use:**
- Backend-specific metadata not covered by standard fields
- Experimental features being prototyped
- Domain-specific hints (autotuning, scheduling, etc.)

---

## Cross-References

- **Type system:** See `type-system.md` for all 40 enum types, refinements, aliases, and validation rules
- **Derivation mechanism:** See `derivation-registry.md` for DAG execution, registry API, and METHOD scope
- **Protocol algebra:** See `protocol-algebra.md` for phase types, shapes, handle model
- **Interfaces:** See `interfaces.md` for interface bindings, interface matching, and multi-interface support
- **Pipeline:** See `pipeline.md` for where enrichment happens and method reference resolution
- **Facts catalog:** See `facts.md` for precondition types, result kinds, and fact rendering patterns
- **Entities:** See `entities.md` for IR structure and Method entity
- **Machine-readable types:** See `schema/types.yml` for the canonical type registry as YAML
