# Interfaces and Interface Bindings

**Status:** Normative
**Version:** 0.1-draft

This document defines the **Interface** abstraction and the **InterfaceBinding** entity, which decouple operation semantics from FFI signatures.

---

## Problem Statement

Operations describe *what* a computation does (semantics). But the same computation may be accessible through different ABIs:

| Library | Interface | Symbol Example | Characteristics |
|---------|-----------|----------------|-----------------|
| BLAS | `cblas` | `cblas_dgemm` | C calling convention, enum params |
| BLAS | `fortran_blas` | `dgemm_` | Trailing underscore, pass-by-pointer |
| LAPACK | `lapacke` | `LAPACKE_dgesv` | C interface, `matrix_layout` param, returns info |
| LAPACK | `fortran_lapack` | `dgesv_` | Trailing underscore, column-major only, info via pointer |
| FFT | `fftw3` | `fftw_plan_dft_1d` | FFTW3 API |
| FFT | `vdsp` | `vDSP_fft_zripD` | Apple Accelerate vDSP API |

Without interface abstraction, operations must hard-code a single ABI. This prevents:
- Apple Accelerate from providing LAPACK (it has Fortran interface, not LAPACKE)
- Using vDSP for FFT on macOS instead of FFTW
- Future GPU backends with native APIs

---

## Core Concepts

### Interface

An **Interface** is a named ABI contract for a family of operations within a library.

**Canonical identity:** An interface is uniquely identified by `<library>/<name>` (e.g., `blas/cblas`, `lapack/fortran_lapack`). This prevents collisions across libraries and enables explicit adapter paths.

```yaml
# Canonical interface definition
interface:
  id: "lapack/fortran_lapack"   # Primary key: library/name
  library: lapack
  name: fortran_lapack
  abi:                          # ABI-specific details (see "Fortran ABI Variants")
    mangling: lowercase_underscore
    integer_model: lp64         # Or ilp64, or "inherit" from native library
```

Interfaces differ along several axes:

| Axis | Description | Examples |
|------|-------------|----------|
| **Symbol naming** | How function names are formed | `cblas_dgemm` vs `dgemm_` |
| **Calling convention** | How arguments are passed | By-value vs by-pointer |
| **Parameter set** | What parameters exist | `matrix_layout` in LAPACKE, absent in Fortran |
| **Parameter order** | Sequence of arguments | May differ between interfaces |
| **Return convention** | How results are returned | Return value vs output parameter |
| **Layout handling** | Row/column major support | LAPACKE supports both, Fortran is column-only |
| **ABI details** | Mangling, integer width | `dgemm_` vs `DGEMM_` vs `dgemm` |

### Interface Binding

An **InterfaceBinding** provides FFI signatures for operations on a specific interface.

**Canonical document shape** (all InterfaceBinding YAMLs must use this envelope):

```yaml
# interface_bindings/lapack/lapacke/driver.yml
interface_binding:
  interface_id: "lapack/lapacke"  # References interface by canonical ID
  operations:
    gesv:
      variants:
        sgesv:
          c_name: LAPACKE_sgesv
          dtype: f32
          return_type: lapack_int
          params:
            matrix_layout: {type: int, role: layout}
            n: {type: lapack_int, role: dimension}
            # ...
```

**Validation:** Loaders MUST reject documents without the `interface_binding:` envelope. This ensures a single canonical shape and prevents "accept anything" drift.

**Key insight:** Operations describe *what*. Interface bindings describe *how to call*.

#### Normative Schema

**Document level:**

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `interface_binding` | Yes | object | Root envelope (required) |
| `interface_binding.interface_id` | Yes | string | Canonical interface ID (e.g., `lapack/lapacke`) |
| `interface_binding.operations` | Yes | object | Map of operation name → operation binding |

**Operation binding level** (`interface_binding.operations.<op>`):

| Field | Required | Type | Default | Description |
|-------|----------|------|---------|-------------|
| `kind` | No | `signature` | `signature` | Binding kind (only `signature` supported; lifecycle operations use protocols) |
| `variants` | Yes | object | — | Map of variant key → variant binding |

**Variant binding level** (`...operations.<op>.variants.<variant>`):

| Field | Required | Type | Default | Description |
|-------|----------|------|---------|-------------|
| `c_name` | Yes | string | — | FFI symbol name to call (e.g., `LAPACKE_sgesv`, `dgemm_`). Despite the name, applies to all ABI styles including Fortran-mangled symbols. |
| `dtype` | Yes | string | — | Data type key (e.g., `f32`, `f64`, `c64`, `c128`) |
| `params` | Yes | object | — | Map of param name → param definition |
| `return_type` | No | string | `void` | C return type |

**Param definition level** (`...variants.<variant>.params.<param>`):

| Field | Required | Type | Default | Description |
|-------|----------|------|---------|-------------|
| `type` | Yes | string | — | C type (e.g., `float*`, `lapack_int`, `char`) |
| `role` | Yes | ParamRole | — | Semantic role (see ParamRole Invariants) |
| `for` | No | string | — | Array this param describes (for dimension/stride roles) |
| `default` | No | any | — | Default value if applicable |

**Unknown keys:** Loaders SHOULD warn on unknown keys but MAY accept them for forward compatibility. Namespaced extensions (e.g., `x_custom_field`) are permitted.

### Binding Kinds

InterfaceBindings use **signature bindings** for single-call FFI:

```yaml
operations:
  gemm:
    kind: signature  # Default, can be omitted
    variants:
      sgemm: { c_name: cblas_sgemm, ... }
```

### Multi-Step Operations (Lifecycle APIs)

Operations with create/use/consume lifecycles (e.g., FFTW plans, cuFFT handles) are handled by the **protocol system**, not interface bindings. See [protocol-algebra.md](protocol-algebra.md) for:

- **Plan-Execute protocol** — models FFTW's `plan_dft_1d` → `execute` → `destroy` pattern
- **Phase-to-symbol mapping** — dtype-specific symbols per lifecycle phase
- **Resource algebra** — composable lifecycle semantics with proper cleanup

This separation keeps interface bindings focused on FFI signatures while protocols handle stateful resource management.

### Relationship to Operations

Operations declare which interface their annotations target:

```yaml
# annotations/lapack_driver.yml
library:
  name: lapack
  interface: lapacke      # This file's variants are LAPACKE-style

operations:
  gesv:
    description: "Solve Ax = B via LU factorization"
    pattern: solve
    # Variants here use LAPACKE conventions
```

Or, operations can be interface-agnostic with variants loaded from interface bindings:

```yaml
# annotations/lapack_driver.yml (interface-agnostic)
operations:
  gesv:
    description: "Solve Ax = B via LU factorization"
    pattern: solve
    # NO variants here - loaded from interface_bindings/

# interface_bindings/lapack/lapacke/driver.yml
operations:
  gesv:
    variants:
      sgesv:
        c_name: LAPACKE_sgesv
        dtype: f32
        return_type: lapack_int
        params:
          matrix_layout: {type: int, role: layout}
          # ...

# interface_bindings/lapack/fortran_lapack/driver.yml
operations:
  gesv:
    variants:
      sgesv:
        c_name: sgesv_
        dtype: f32
        return_type: void
        params:
          n: {type: lapack_int*, role: dimension}  # Pass by pointer
          # ... no matrix_layout param
          info: {type: lapack_int*, role: output_scalar}
```

### Variant Key Identity

When interface bindings supply variants for the same operation across multiple interfaces, a consistent **variant key** enables cross-linking, completeness validation, and adapter matching.

**Convention:** The variant key is the **canonical symbol name** as used in BLAS/LAPACK (e.g., `sgesv`, `dgesv`, `cgesv`, `zgesv`). This key:

- Is shared across interface bindings for the same operation
- Corresponds to the dtype-prefixed name in BLAS/LAPACK naming convention
- Enables tooling to verify that all interfaces implement the same variants

**Uniqueness invariant:** Variant keys MUST be unique within an operation within an interface binding. Across interface bindings for the same library, variant keys SHOULD align where meaningful (e.g., both `lapacke` and `fortran_lapack` bindings for `gesv` should have matching keys `sgesv`, `dgesv`, etc.).

```yaml
# Both interface bindings use the same variant keys
# interface_bindings/lapack/lapacke/driver.yml
operations:
  gesv:
    variants:
      sgesv: { c_name: LAPACKE_sgesv, dtype: f32, ... }
      dgesv: { c_name: LAPACKE_dgesv, dtype: f64, ... }

# interface_bindings/lapack/fortran_lapack/driver.yml
operations:
  gesv:
    variants:
      sgesv: { c_name: sgesv_, dtype: f32, ... }  # Same key, different c_name
      dgesv: { c_name: dgesv_, dtype: f64, ... }
```

**Validation:** Loaders SHOULD warn when interface bindings for the same library have mismatched variant keys (e.g., one has `sgesv` but another lacks it). This catches incomplete bindings early.

**Alternative conventions** (for non-BLAS/LAPACK libraries):

For libraries that don't use dtype-prefixed naming, the variant key is simply the symbol name or a semantic identifier:

```yaml
# FFT: single variants per operation, keyed by precision
operations:
  fft_1d:
    variants:
      fftw_plan_dft_1d: { dtype: c128, ... }    # Double precision
      fftwf_plan_dft_1d: { dtype: c64, ... }    # Single precision
```

---

## Interface Characteristics

### Symbol Naming Conventions

| Interface | Pattern | Example |
|-----------|---------|---------|
| `cblas` | `cblas_<prefix><op>` | `cblas_dgemm` |
| `fortran_blas` | `<prefix><op>_` | `dgemm_` |
| `lapacke` | `LAPACKE_<prefix><op>` | `LAPACKE_dgesv` |
| `fortran_lapack` | `<prefix><op>_` | `dgesv_` |
| `fftw3` | `fftw[f]_<op>` | `fftw_plan_dft_1d`, `fftwf_plan_dft_1d` |
| `vdsp` | `vDSP_<op>[D]` | `vDSP_fft_zripD` |

### Calling Conventions

**C-style interfaces** (cblas, lapacke, fftw3):
- Scalars passed by value
- Arrays passed as pointers
- Dimensions passed by value
- Return values for status/results

**Fortran-style interfaces** (fortran_blas, fortran_lapack):
- ALL parameters passed by pointer (including scalars)
- Trailing underscore on symbol names
- Status returned via output parameter, not return value
- Hidden string length parameters for CHARACTER arguments

### Fortran ABI Variants

"Fortran interface" is not a single stable contract. The actual ABI varies by compiler, build options, and library version:

| Aspect | Variants | Impact |
|--------|----------|--------|
| **Symbol case** | lowercase, UPPERCASE | `dgemm_` vs `DGEMM_` |
| **Underscore convention** | none, single, double | `dgemm` vs `dgemm_` vs `dgemm__` |
| **Integer model** | LP64 (32-bit int), ILP64 (64-bit int) | sizeof(lapack_int) differs |
| **Hidden string lengths** | trailing args, separate args | Position of CHARACTER length params |
| **Complex return** | by value, by hidden first arg | How `complex` functions return |

**Common profiles:**

| Profile | Symbol Pattern | Integer | Used By |
|---------|---------------|---------|---------|
| `gfortran_lp64` | `lowercase_underscore` | LP64 | Reference LAPACK, most distros |
| `gfortran_ilp64` | `lowercase_underscore` | ILP64 | OpenBLAS 64-bit builds |
| `ifort_lp64` | `lowercase_underscore` | LP64 | Intel MKL (default) |
| `ifort_ilp64` | `lowercase_underscore` | ILP64 | Intel MKL 64-bit |
| `accelerate` | `lowercase_underscore` | LP64 | Apple Accelerate |

**Interface ABI specification:**

```yaml
# Logical interface with ABI details
interface:
  id: "lapack/fortran_lapack"
  library: lapack
  name: fortran_lapack
  abi:
    mangling: lowercase_underscore  # lowercase | uppercase | lowercase_underscore | lowercase_double_underscore
    integer_model: inherit          # lp64 | ilp64 | inherit (from native library)
    complex_return: hidden_arg      # by_value | hidden_arg
    string_lengths: trailing        # trailing | interleaved
    string_length_type: size_t      # size_t | int | int64_t - C type for CHARACTER length args
```

**Per-interface ABI override:**

NativeLibraries can override ABI details for specific interfaces:

```yaml
# packaging/native/openblas_ilp64.yml
native_library:
  name: openblas_ilp64
  integer_model: ilp64
  interfaces:
    - id: "blas/fortran_blas"
      abi:
        integer_model: ilp64  # Override for this interface
    - id: "blas/cblas"
    - id: "lapack/fortran_lapack"
      abi:
        integer_model: ilp64
```

**Key insight:** The logical interface (`fortran_lapack`) is consistent, but ABI details may vary per native library build. The `abi` block captures these variations without fragmenting the interface space into `fortran_lapack_gfortran_lp64`, etc.

**ABI Resolution Precedence:**

When resolving ABI settings (e.g., `integer_model`, `mangling`), the following precedence applies (highest to lowest):

1. **Per-interface override in NativeLibrary:** `native_library.interfaces[].abi.<field>`
2. **NativeLibrary top-level setting:** `native_library.<field>` (e.g., `native_library.integer_model`)
3. **Interface definition default:** `interface.abi.<field>` (if not `inherit`)
4. **System default:** `lp64` for integer_model, `lowercase_underscore` for mangling

Example resolution for `integer_model`:

```yaml
# Interface definition says "inherit"
interface:
  id: "lapack/fortran_lapack"
  abi:
    integer_model: inherit  # Defers to native library

# NativeLibrary provides default
native_library:
  name: openblas
  integer_model: lp64       # Level 2: native library default
  interfaces:
    - id: "lapack/fortran_lapack"
      # No abi override -> uses native_library.integer_model (lp64)

# Another native library overrides per-interface
native_library:
  name: openblas_ilp64
  integer_model: ilp64      # Level 2
  interfaces:
    - id: "lapack/fortran_lapack"
      abi:
        integer_model: ilp64  # Level 1: explicit override (wins)
```

### Parameter Differences

Example: `gesv` (solve linear system)

**LAPACKE:**
```c
lapack_int LAPACKE_sgesv(
    int matrix_layout,      // Row or column major
    lapack_int n,           // By value
    lapack_int nrhs,        // By value
    float* a,
    lapack_int lda,         // By value
    lapack_int* ipiv,
    float* b,
    lapack_int ldb          // By value
);
// Returns: info code (0 = success)
```

**Fortran LAPACK:**
```c
void sgesv_(
    lapack_int* n,          // By pointer
    lapack_int* nrhs,       // By pointer
    float* a,
    lapack_int* lda,        // By pointer
    lapack_int* ipiv,
    float* b,
    lapack_int* ldb,        // By pointer
    lapack_int* info        // Output parameter
);
// Returns: void (info via pointer)
```

**Differences:**
1. No `matrix_layout` parameter (Fortran is column-major only)
2. All integers passed by pointer, not value
3. Status via `info` output parameter, not return value

---

## NativeLibrary Interface Declaration

NativeLibraries declare which interface(s) they provide per library. A NativeLibrary MAY provide multiple interfaces for the same library (e.g., OpenBLAS provides both CBLAS and Fortran BLAS).

### Single Interface (Simple Case)

```yaml
# packaging/native/accelerate.yml
native_library:
  name: accelerate
  interfaces:
    - id: "blas/cblas"
      headers: ["cblas.h"]
    - id: "lapack/fortran_lapack"  # Fortran LAPACK, not LAPACKE
      headers: []
    - id: "fft/vdsp"
      headers: ["Accelerate/Accelerate.h"]
  integer_model: lp64
```

### Multiple Interfaces

When a NativeLibrary provides multiple interfaces for the same logical library (e.g., both CBLAS and Fortran BLAS for BLAS), list them all:

```yaml
# packaging/native/openblas.yml
native_library:
  name: openblas
  interfaces:
    - id: "blas/cblas"
      headers: ["cblas.h"]
      primary: true           # Preferred interface for this library
    - id: "blas/fortran_blas"
      headers: []             # No separate header needed
    - id: "lapack/lapacke"
      headers: ["lapacke.h"]
      primary: true
    - id: "lapack/fortran_lapack"
      headers: []
  integer_model: lp64

# packaging/native/mkl.yml
native_library:
  name: mkl
  integer_model: lp64  # Default; mkl_ilp64 variant has ilp64
  interfaces:
    - id: "blas/cblas"
      primary: true
    - id: "blas/fortran_blas"
    - id: "lapack/lapacke"
      primary: true
    - id: "lapack/fortran_lapack"
    - id: "fft/mkl_fft"
```

**Schema:**
- `interfaces: [{id, headers?, primary?, abi?}]` - List of provided interfaces

**Validation constraints:**
- The `id` field MUST be a fully-qualified canonical ID (e.g., `blas/cblas`, not `cblas`).
- Each interface ID should only appear once per NativeLibrary.

**Resolution:** The `primary` flag indicates which interface to prefer when an operation doesn't specify a required interface (defaults to first in list for each library prefix).

---

## Interface Matching

During availability computation (Stage 3), the pipeline matches operation interface requirements to NativeLibrary-provided interfaces. Matching supports three modes:

1. **Direct match** - NativeLibrary provides exactly the required interface
2. **Adapted match** - NativeLibrary provides a different interface, but an adapter can bridge them
3. **No match** - No compatible interface available

### Interface Adapters

An **InterfaceAdapter** transforms calls from one interface to another. This is the key payoff of decoupling semantics from ABI: operations authored for LAPACKE can run on Fortran LAPACK via an autogenerated shim.

**Adapter direction convention:**
- `from` = **required interface** (what the operation/annotation expects)
- `to` = **provided interface** (what the NativeLibrary actually exposes)

Think of it as: "adapt FROM what we need TO what we have."

**Adapter identity:** Adapters are identified by the canonical path `<from>-><to>` (e.g., `lapack/lapacke->lapack/fortran_lapack`). This is deterministic and unique within the adapter registry.

**Naming convention:** Adapter YAML files MAY use a friendly filename (e.g., `lapacke_to_fortran.yml`) for human readability, but the **identity** used in availability reports, reason strings, and programmatic references MUST be the canonical `<from>-><to>` form. An optional `name:` field in the adapter document provides a human-readable label but is never used as an identifier.

**Validation:** Adapter documents MUST use the `interface_adapter:` envelope with required `from` and `to` fields. Loaders MUST reject documents without this envelope. Unknown keys within the adapter are accepted for forward compatibility but SHOULD trigger warnings.

### Adapter Transform Schema

Transforms are typed objects that describe how to bridge interface differences. Each transform has a `kind` and a kind-specific `config`.

#### Transform Types

| Kind | Purpose | Applies To |
|------|---------|------------|
| `passing_convention` | Convert value↔pointer passing | dimension, scalar, stride roles |
| `return_mapping` | Map return value to output param | signature level |
| `layout_constraint` | Reject or require specific layout | layout role |
| `param_injection` | Add a parameter not in source | signature level |
| `param_removal` | Remove a parameter from source | layout, dimension roles |
| `string_length_injection` | Add Fortran CHARACTER lengths | option, uplo, diag, side, transpose roles |
| `type_coercion` | Change C type pattern | scalar roles |
| `enum_value_mapping` | Map CBLAS enum to Fortran char | transpose, uplo, diag, side roles |

**Key principle:** Transforms reference parameters by **role** (not name) for portability across variants.

#### ParamRole Invariants

For role-based transforms to work reliably, the following invariants MUST hold:

**Single role per param:** Each parameter has exactly one `role` value. If a parameter conceptually serves multiple purposes, the primary purpose determines the role.

**Singleton roles:** The following roles MUST appear at most once per signature:
- `layout` - Row/column major flag
- `handle` - Library context handle (GPU backends)
- `workspace` - Workspace buffer pointer
- `output_scalar` (for `info`-type status) - Error/status output

**Multi-instance roles:** The following roles MAY appear multiple times per signature:
- `dimension` - Array dimensions (m, n, k, etc.)
- `stride` / `leading_dim` - Memory strides
- `input_array` / `output_array` / `inout_array` - Data buffers
- `input_scalar` - Scalar coefficients (alpha, beta)
- `transpose` / `uplo` / `diag` / `side` - Per-operand flags

**Dimension disambiguation:** When transforms target `dimension` roles and multiple dimension params exist, the transform applies to ALL matching params. For selective targeting, use the `for` field to specify which array the dimension describes, or use explicit param names in adapter-specific overrides.

**Validation:** Loaders SHOULD warn if singleton roles appear more than once in a variant's param list.

#### Transform Configs

**`passing_convention`** - Convert between by-value and by-pointer:
```yaml
config:
  target_roles: [dimension, stride, leading_dim]  # ParamRole values
  from: by_value      # PassingConvention enum
  to: by_pointer
```

**`return_mapping`** - Map return value to output parameter:
```yaml
config:
  source_return: lapack_int           # Return type in source interface
  target_param:
    name: info                        # Name for injected param
    role: output_scalar               # ParamRole
    type: "lapack_int*"               # C type
  target_return: void                 # Return type in target interface
  position: before_string_lengths     # Where to inject: first | last | before_string_lengths
```

**`layout_constraint`** - Reject or require layout:
```yaml
config:
  mode: reject              # LayoutConstraintMode: reject | require
  layout: row_major         # Layout to reject/require
  error: "Fortran LAPACK requires column-major arrays"
```

**`param_injection`** - Add a new parameter:
```yaml
config:
  name: info
  role: output_scalar
  type: "lapack_int*"
  position: before_string_lengths
  visibility: hidden        # hidden | exposed (in wrapper signature)
```

**`param_removal`** - Remove a parameter:
```yaml
config:
  target_role: layout       # Role of param to remove
```

**`string_length_injection`** - Populate Fortran CHARACTER hidden length parameters:
```yaml
config:
  target_roles: [option, uplo, diag, side, transpose]
  length_value: 1           # Always 1 for CHARACTER(1)
```

**Note:** This transform does NOT add new parameters. Fortran interface bindings MUST explicitly include hidden length parameters in their `params` list. This transform tells the adapter how to populate those parameters (with constant values) when the source interface lacks them. The `length_type` is determined by the target binding's param definition, not specified in the adapter.

**`type_coercion`** - Change C type representation:
```yaml
config:
  target_roles: [option, uplo, diag, side, transpose]
  from_type: char
  to_type: "char*"
```

**`enum_value_mapping`** - Map CBLAS enum values to Fortran characters:
```yaml
config:
  mappings:
    transpose:              # Role name
      CblasNoTrans: 'N'
      CblasTrans: 'T'
      CblasConjTrans: 'C'
    uplo:
      CblasUpper: 'U'
      CblasLower: 'L'
    diag:
      CblasNonUnit: 'N'
      CblasUnit: 'U'
    side:
      CblasLeft: 'L'
      CblasRight: 'R'
```

#### Complete Adapter Examples

**LAPACKE → Fortran LAPACK:**
```yaml
# interface_adapters/lapack/lapacke_to_fortran.yml
interface_adapter:
  from: "lapack/lapacke"
  to: "lapack/fortran_lapack"

  capabilities:
    - column_major_only
    - hidden_string_lengths

  transforms:
    - kind: param_removal
      config:
        target_role: layout

    - kind: layout_constraint
      config:
        mode: reject
        layout: row_major
        error: "Fortran LAPACK requires column-major (F-contiguous) arrays"

    - kind: passing_convention
      config:
        target_roles: [dimension, stride, leading_dim]
        from: by_value
        to: by_pointer

    - kind: return_mapping
      config:
        source_return: lapack_int
        target_param:
          name: info
          role: output_scalar
          type: "lapack_int*"
        target_return: void
        position: before_string_lengths

    - kind: type_coercion
      config:
        target_roles: [option, uplo, diag, side, transpose]
        from_type: char
        to_type: "char*"

    - kind: string_length_injection
      config:
        target_roles: [option, uplo, diag, side, transpose]
        length_value: 1
```

**CBLAS → Fortran BLAS:**
```yaml
# interface_adapters/blas/cblas_to_fortran.yml
interface_adapter:
  from: "blas/cblas"
  to: "blas/fortran_blas"

  capabilities:
    - column_major_only
    - hidden_string_lengths

  transforms:
    - kind: param_removal
      config:
        target_role: layout

    - kind: layout_constraint
      config:
        mode: reject
        layout: row_major
        error: "Fortran BLAS requires column-major arrays"

    - kind: enum_value_mapping
      config:
        mappings:
          transpose:
            CblasNoTrans: 'N'
            CblasTrans: 'T'
            CblasConjTrans: 'C'
          uplo:
            CblasUpper: 'U'
            CblasLower: 'L'
          diag:
            CblasNonUnit: 'N'
            CblasUnit: 'U'
          side:
            CblasLeft: 'L'
            CblasRight: 'R'

    - kind: passing_convention
      config:
        target_roles: [dimension, stride, leading_dim, input_scalar]
        from: by_value
        to: by_pointer

    - kind: string_length_injection
      config:
        target_roles: [transpose, uplo, diag, side]
        length_value: 1
```

#### Validation Rules

**Transform ordering:**
- `param_removal` MUST come before `passing_convention` (can't convert removed param)
- `layout_constraint` SHOULD come early (fail fast on unsupported layouts)
- `string_length_injection` MUST be last (lengths go at end of signature)

**Config validation:**
- `target_roles` must contain valid `ParamRole` values
- `enum_value_mapping.mappings` keys must match role names in operation
- `passing_convention.from` and `to` must differ

**Capability consistency:**
- If transforms include `layout_constraint` with `mode: reject`, capabilities MUST include `column_major_only`
- If transforms include `string_length_injection`, capabilities MUST include `hidden_string_lengths`

#### Adapter Capabilities

Capabilities declare what constraints apply when using this adapter:

| Capability | Meaning |
|------------|---------|
| `column_major_only` | Cannot handle row-major layouts |
| `hidden_string_lengths` | Appends CHARACTER length args |
| `workspace_manual` | Caller must manage workspace arrays |
| `error_via_outparam` | Errors returned via info parameter |

### Matching Algorithm

```python
def check_interface_compatibility(
    operation: dict,
    native_library: dict,
    adapters: dict[tuple[str, str], Adapter]
) -> tuple[str, str | None, Adapter | None]:
    """Check if native library provides compatible interface for operation.

    Args:
        operation: Operation dict with optional "library" and "interface" fields
        native_library: NativeLibrary dict with "interfaces" configuration
        adapters: Dict keyed by (from_id, to_id) tuples

    Returns:
        (match_type, reason, adapter)
        - match_type: "direct" | "adapted" | "unavailable"
        - reason: None for direct, adapter_id for adapted, error for unavailable
        - adapter: Adapter object if adapted, else None
    """
    library = operation.get("library")
    if not library:
        return ("direct", None, None)  # No library = no interface requirement

    required_id = operation.get("interface")

    # Get native library's provided interface(s) for this library prefix
    provided_ids = _get_provided_interfaces(native_library, library)
    # _get_provided_interfaces filters native_library.interfaces by library prefix:
    #   interfaces: [{id: "blas/cblas"}, {id: "lapack/lapacke"}]
    #   library="blas" -> ["blas/cblas"]

    if not provided_ids:
        return ("unavailable", "native_library_no_interface", None)

    # 0. No interface requirement: use native library's primary interface
    if not required_id:
        primary_id = _get_primary_interface(native_library, library)  # Returns first or primary=true
        return ("direct", f"using {primary_id}", None)

    # 1. Check for direct match
    if required_id in provided_ids:
        return ("direct", None, None)

    # 2. Check for adapted match
    # Adapter key is (from, to) = (required, provided) per direction convention
    for provided_id in provided_ids:
        adapter_key = (required_id, provided_id)  # (from, to)
        if adapter_key in adapters:
            adapter = adapters[adapter_key]
            # Check adapter constraints against operation requirements
            if _adapter_satisfies_requirements(adapter, operation):
                # Adapter identity is "<from>-><to>"
                adapter_id = f"{required_id}->{provided_id}"
                return ("adapted", f"via {adapter_id}", adapter)

    # 3. No match
    return ("unavailable", "interface_mismatch", None)
```

### Availability Reasons

| Reason | Match Type | Meaning |
|--------|------------|---------|
| `null` | direct | NativeLibrary provides required interface directly |
| `using <interface_id>` | direct | Operation has no interface requirement; using NativeLibrary's primary interface |
| `via <adapter>` | adapted | Interface bridged via named adapter |
| `interface_mismatch` | unavailable | No direct or adapted path available |
| `native_library_no_interface` | unavailable | NativeLibrary declares no interface for library |
| `adapter_constraint_<name>` | unavailable | Adapter exists but constraint not met |

**Example availability report:**
```
Operation: gesv
  NativeLibrary: accelerate
  Required: lapack/lapacke
  Provided: lapack/fortran_lapack
  Match: adapted via lapack/lapacke->lapack/fortran_lapack
  Constraints: column_major_only
```

### Adapter Generation (Future)

Adapters can be:
1. **Hand-written** - Complex transformations (format conversions, etc.)
2. **Auto-generated** - Mechanical transformations (value↔pointer, return↔outparam)

Auto-generation is planned for:
- LAPACKE ↔ Fortran LAPACK (column-major subset)
- CBLAS ↔ Fortran BLAS

**Note:** Initial implementation uses direct matching only. Adapters are reserved for future phases.

---

## File Organization

```
polyarray/
├── _resources/
│   ├── annotations/
│   │   ├── cblas_level1.yml      # BLAS ops (interface-agnostic or cblas)
│   │   ├── lapack_driver.yml     # LAPACK ops (may be interface-agnostic)
│   │   └── ...
│   ├── interface_bindings/       # Interface-specific FFI signatures
│   │   ├── blas/
│   │   │   ├── cblas/
│   │   │   │   └── level1.yml    # CBLAS signatures
│   │   │   └── fortran_blas/
│   │   │       └── level1.yml    # Fortran BLAS signatures
│   │   ├── lapack/
│   │   │   ├── lapacke/
│   │   │   │   ├── driver.yml
│   │   │   │   └── computational.yml
│   │   │   └── fortran_lapack/
│   │   │       ├── driver.yml
│   │   │       └── computational.yml
│   │   └── fft/
│   │       ├── fftw3/
│   │       │   └── transforms.yml
│   │       └── vdsp/
│   │           └── transforms.yml
├── packaging/
│   └── native/
│       ├── openblas.yml
│       ├── accelerate.yml
│       └── mkl.yml
```

---

## Adding a New Interface

To add support for a new interface (e.g., `rocblas` for AMD GPUs):

### 1. Define Interface Characteristics

Document in this spec or a library-specific document:
- Symbol naming pattern
- Calling convention
- Parameter differences from existing interfaces

### 2. Register Interface Name

There are two identity systems that must stay synchronized:

**Interface enums** (schema validation, per-library):
```yaml
# schema/types.yml - for local validation
BlasInterface:
  values:
    - cblas
    - fortran_blas
    - rocblas       # NEW: local name within blas library
```

**Interface IDs** (canonical references everywhere):
- Format: `<library>/<name>` (e.g., `blas/rocblas`)
- Used in: `interface_id` fields, adapter `from`/`to`, `native_library.interfaces[].id`

The enum provides local validation (is `rocblas` a valid BLAS interface name?). The `interface_id` provides global identity (reference the interface unambiguously from any context).

**Invariant:** Every interface enum value `<name>` in library `<lib>` corresponds to an `interface_id` of `<lib>/<name>`. Loaders SHOULD validate this correspondence.

### 3. Create Interface Bindings

```yaml
# interface_bindings/blas/rocblas/level3.yml
interface_binding:
  interface_id: "blas/rocblas"
  operations:
    gemm:
      kind: signature
      variants:
        sgemm:
          c_name: rocblas_sgemm
          dtype: f32
          return_type: rocblas_status
          params:
            handle: {type: rocblas_handle, role: handle}
            transA: {type: rocblas_operation, role: transpose}
            # ...
```

Note: All InterfaceBinding documents MUST use the `interface_binding:` envelope as shown. Loaders reject documents without this envelope.

### 4. Configure NativeLibrary

```yaml
# packaging/native/rocblas.yml
native_library:
  name: rocblas
  interfaces:
    - id: "blas/rocblas"
      headers: ["rocblas.h"]
  integer_model: lp64
```

### 5. Add Templates (if needed)

If the interface has unique code generation needs (e.g., handle management for GPU), add interface-specific templates:

```
languages/<lang>/templates/<binding>/interfaces/rocblas/
```

---

## Migration: Inline Variants to Interface Bindings

Current annotations embed variants directly. Migration path:

### Phase 1: Add Interface Declaration (Non-breaking)

```yaml
# Before
operations:
  gesv:
    variants:
      sgesv:
        c_name: LAPACKE_sgesv
        # ...

# After (Phase 1)
library:
  interface: lapacke  # Declare at file level

operations:
  gesv:
    variants:
      sgesv:
        c_name: LAPACKE_sgesv
        # ...
```

### Phase 2: Interface-Agnostic Operations (Optional)

For operations that need multiple interfaces:

```yaml
# annotations/lapack_driver.yml (interface-agnostic)
operations:
  gesv:
    description: "Solve Ax = B"
    pattern: solve
    # No variants - loaded from interface_bindings/
```

### Phase 3: Full Separation (Future)

Remove inline variants from annotations entirely. All FFI signatures live in `interface_bindings/`.

---

## Interface-Specific Derivations

Some derived fields may differ by interface. The derivation registry can use interface context:

```python
@registry.register("wrapper_signature", Scope.VARIANT,
    inputs={
        "params": "params",
        "interface": "@parent.interface",
        # ...
    })
def derive_wrapper_signature(params, interface, ...):
    # May adjust signature based on interface
    if interface == "fortran_lapack":
        # Handle pass-by-pointer scalars
        ...
```

---

## Known Interfaces

### BLAS Interfaces

| Interface | Symbol Pattern | Notes |
|-----------|---------------|-------|
| `cblas` | `cblas_<prefix><op>` | Standard C interface, enum params |
| `fortran_blas` | `<prefix><op>_` | Fortran interface, all by-pointer |

### LAPACK Interfaces

| Interface | Symbol Pattern | Notes |
|-----------|---------------|-------|
| `lapacke` | `LAPACKE_<prefix><op>` | C interface with `matrix_layout` param |
| `fortran_lapack` | `<prefix><op>_` | Fortran interface, column-major only |
| `clapack` | `clapack_<prefix><op>` | Older ATLAS-style C interface (rare) |

### FFT Interfaces

| Interface | Symbol Pattern | Notes |
|-----------|---------------|-------|
| `fftw3` | `fftw[f]_<op>` | FFTW3 plan-execute model |
| `mkl_fft` | `Dfti*` | MKL DFTI interface |
| `vdsp` | `vDSP_<op>` | Apple Accelerate vDSP |

---

## Edge Cases and Type Model Issues

This section documents known edge cases that affect FFI correctness. Implementations MUST handle these.

### Type Model Drift

`lapack_int` differs across builds:

| Build | `lapack_int` size | Typedef |
|-------|------------------|---------|
| LP64 | 32-bit | `int32_t` |
| ILP64 | 64-bit | `int64_t` |

**Problem:** If bindings use `return_type: lapack_int` but the typedef is resolved at generation time, switching native libraries silently produces incorrect code.

**Solution:** The `integer_model` field on NativeLibraries and interface ABI blocks MUST be used to resolve `lapack_int` to a concrete type. Generate a runtime assertion:

```c
static_assert(sizeof(lapack_int) == EXPECTED_SIZE,
    "BLAS integer model mismatch");
```

### Complex Number ABI

Complex return conventions vary:

| Convention | Used By | Mechanism |
|------------|---------|-----------|
| Register pair | GCC/Clang on x86-64 | Return in xmm0:xmm1 |
| Hidden first arg | MSVC, some Fortran | Write to pointer passed as first param |
| Struct return | ARM, some ABIs | Return struct by value |

**Problem:** CBLAS already handles this via `output_scalar` role params for `cdotu_sub` etc. Fortran interfaces vary by compiler.

**Solution:** The `complex_return` field in ABI blocks (`by_value` | `hidden_arg`) specifies which convention. Templates must generate correct calling code for each.

### Enum Domain Mapping

CBLAS enums are not portable integers:

```c
// Header may define as:
enum CBLAS_ORDER { CblasRowMajor=101, CblasColMajor=102 };  // Most common
// or
#define CblasRowMajor 101  // Some headers
```

**Problem:** Generated code should use enum names, not magic numbers, but values may differ across headers.

**Solution:** Interface bindings should reference enum names symbolically. Substrates define the mapping:

```yaml
# languages/python/substrates/ctypes.yml
cblas_enums:
  CblasRowMajor: 101
  CblasColMajor: 102
```

### Layout Conversions

When adapting row-major semantics to column-major-only interfaces:

| Strategy | Cost | Correctness |
|----------|------|-------------|
| Reject | None | Safe but limits usability |
| Copy/transpose | O(n²) | Correct, may surprise users |
| Transpose trick | None | Works for some ops (gemm), not all |

**Problem:** Silent copy for "zero-copy" APIs violates user expectations.

**Solution:** Adapter capabilities MUST include `column_major_only` for column-major-only interfaces. Availability reports MUST surface this constraint. Whether to auto-copy is a user/profile configuration, not an implicit behavior.

### Hidden String Length Arguments

Fortran CHARACTER arguments have hidden length parameters:

```fortran
! Fortran declaration
SUBROUTINE SYEV(JOBZ, UPLO, ...)
CHARACTER JOBZ, UPLO
```

```c
// C calling convention (common)
void dsyev_(char* jobz, char* uplo, ...,
            int jobz_len, int uplo_len);  // Hidden at end
```

**Problem:** Position and type of hidden lengths varies by compiler.

**Solution:** Two-layer approach:

1. **ABI blocks** specify the convention:
   - `string_lengths: trailing | interleaved` - where hidden lengths appear
   - `string_length_type: size_t | int | int64_t` - C type for length params

2. **Interface bindings** for Fortran interfaces MUST include hidden length parameters explicitly in their `params` list. This makes bindings self-contained and enables direct FFI without implicit parameter injection.

3. **Adapters** use `string_length_injection` transforms to specify how to *populate* these parameters (e.g., `length_value: 1` for CHARACTER(1)), not to add them. The transform matches source interface params to target interface params by role.

**Layering invariant:** Bindings declare WHAT params exist. Adapters declare HOW to populate params that exist in the target but not the source.

---

## Cross-References

- **Entity model:** See `entities.md` for Interface and InterfaceBinding entity definitions
- **Pipeline:** See `pipeline.md` Stage 1 (Loading) and Stage 3 (Availability) for interface handling
- **Type system:** See `type-system.md` for interface enum definitions
- **Annotation fields:** See `annotation-fields.md` for `operation.interface` and NativeLibrary interface fields
- **Integer model:** See `entities.md` NativeLibrary section for LP64/ILP64 handling
