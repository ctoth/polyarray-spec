# Generation Pipeline

**Status:** Normative
**Version:** 0.9-candidate

This document defines the transformation stages that convert specifications into generated code.

---

## Pipeline Overview

```
┌──────────┐   ┌───────────┐   ┌──────────────┐   ┌──────────────┐   ┌─────────────┐   ┌──────────┐
│ LOADING  │ → │ENRICHMENT │ → │ AVAILABILITY │ → │RE-ENRICHMENT │ → │FORM LOWERING│ → │RENDERING │
│          │   │           │   │              │   │              │   │             │   │          │
│ YAML→IR  │   │ IR → IR+  │   │ IR+ → IR++   │   │ IR++ → IR+++ │   │IR+++→IR++++│   │IR++++→Code│
│ Stage 1  │   │  Stage 2  │   │   Stage 3    │   │   Stage 4    │   │   Stage 5   │   │ Stage 6  │
└──────────┘   └───────────┘   └──────────────┘   └──────────────┘   └─────────────┘   └──────────┘
```

Each stage has:
- **Inputs:** What it reads
- **Outputs:** What it produces
- **Invariants:** What must hold after this stage

---

## Stage 1: Loading

**Purpose:** Parse YAML specifications into internal representation.

### Inputs

| File | Contains |
|------|----------|
| `annotations/cblas_level*.yml` | BLAS operation definitions |
| `annotations/lapack_driver.yml` | LAPACK operation definitions |
| `annotations/protocols/*.yml` | Backend protocol definitions |
| `interface_bindings/<lib>/<iface>/*.yml` | Interface-specific FFI signatures |
| `packaging/native/*.yml` | NativeLibrary definitions (interfaces, integer_model, linking info) |
| `packaging/providers.yml` | Provider definitions (module coverage, native_deps, availability) |
| `spec/modules/*.yml` | Optional module/provider definitions (operation grouping, fallback chains) |
| `spec/array.yml` | Array API specification |
| `schema/runtime.yml` | Runtime algorithm specification (broadcasting, strides, view transforms) |
| `languages/<lang>/config.yml` | Language configuration |

### Loading Algorithm

For a generation target `T`, the loader MUST perform the following steps in order:

1. **Load annotations:**
   - Load BLAS level 1 operations from `annotations/cblas_level1.yml`
   - Merge BLAS level 2 operations from `annotations/cblas_level2.yml`
   - Merge BLAS level 3 operations from `annotations/cblas_level3.yml`
   - Load LAPACK operations from `annotations/lapack_driver.yml`

2. **Load protocols:**
   - For each file matching `annotations/protocols/*.yml`:
     - Parse the protocol definition
     - Index by `protocol.name` into the protocols map

3. **Load providers and native libraries:**
   - Load all providers from `T.package_spec`
   - For each provider `P`:
     - For each native dependency in `P.native_deps`:
       - Let `lib_name` = the dependency's library name
       - **If** `lib_name` not already loaded: load the native library definition

4. **Load interface bindings:**
   - Apply the Interface Binding Loading Algorithm (see below)
   - Bindings are indexed by `(library_name, interface_name, operation_name)`

5. **Load array specification:**
   - Load `spec/array.yml` containing array API definitions

6. **Load runtime algorithm spec:**
   - Load `schema/runtime.yml` containing Runtime Forms algorithms

7. **Load language configuration:**
   - Load `languages/{T.language}/config.yml`

8. **Validate against schema (fail-fast):**
   - Validate all loaded specs against type definitions
   - **If** validation fails: MUST raise `SchemaError` immediately

9. **Return** a `LoadedSpec` containing all loaded components

**Invariants:**
- Steps MUST execute in the order specified (1 through 8)
- Provider loading (step 3) MUST complete before interface binding loading (step 4)
- Validation (step 8) MUST run before returning

### Missing Language or Binding Configuration

If the requested GenerationTarget specifies a language or binding without configuration:

1. Check for `languages/{language}/config.yml` - if missing, fail with:
   ```
   Language '{language}' not configured. Expected: languages/{language}/config.yml
   ```

2. Check for `languages/{language}/templates/{binding}/` - if missing, fail with:
   ```
   Binding '{binding}' not configured for language '{language}'.
   Expected: languages/{language}/templates/{binding}/
   ```

Generation MUST NOT proceed with missing configuration.

### Interface Binding Loading

Interface bindings provide FFI signatures for operations on specific interfaces. The loader determines which interfaces are needed based on NativeLibrary declarations and loads the corresponding bindings.

#### Interface Binding Loading Algorithm

For a set of native libraries `N` and operation specifications, the loader MUST:

1. **Initialize** an empty bindings map indexed by `(library, interface, operation)`

2. **For each** native library `L` in `N`:
   - For each interface declaration `I` in `L.interfaces`:
     - Let `interface_id` = `I.id` (e.g., `"blas/cblas"`)
     - Split `interface_id` into `library` and `interface` components
     - Let `binding_dir` = `interface_bindings/{library}/{interface}/`
     - **If** `binding_dir` does not exist:
       - MUST raise `LoadError`:
         ```
         NativeLibrary '{L.name}' declares interface '{interface_id}'
         but no bindings found at {binding_dir}
         ```
     - For each `.yml` file in `binding_dir`:
       - Parse the binding definitions
       - For each operation binding `B` in the file:
         - Let `key` = `(library, interface, B.name)`
         - Store `bindings[key] = B`

3. **Return** the bindings map

**Interface binding resolution:**

During loading, operations with interface requirements are matched to interface bindings:

1. If operation has inline `variants` AND no `interface` field: use inline variants (legacy mode)
2. If operation has `interface` field: load variants from `interface_bindings/<lib>/<iface>/`
3. If a NativeLibrary declares an interface: operations requiring that interface use those bindings

**Validation:**

```
Interface binding error: Operation '{op_name}' requires interface '{interface}'
but no binding found in interface_bindings/{library}/{interface}/
```

**See:** `interfaces.md` for complete interface binding specification.

### Derived Field Override Prevention

Annotations MUST NOT declare fields that are computed by the derivation registry. If an annotation contains a derived field name, fail at load time:

```
Field override error: '{field_name}' is a derived field (computed by registry).
Remove from annotation; it will be computed during enrichment.

To add custom annotations that won't conflict with derived fields, use the 'x_' prefix:
  x_custom_flag: true
  x_vendor_specific: "foo"

Fields starting with 'x_' are reserved for extensions and will never conflict with
generated derived field names.
```

Reserved derived field names per scope are listed in `derivation-registry.md`.

**Extension field escape hatch:** Custom annotations that need to attach metadata not covered by the canonical field catalog MAY use field names prefixed with `x_` (e.g., `x_custom_flag`, `x_vendor_id`). The `x_` prefix is reserved for user extensions and will never be used for derived fields. Extension fields are preserved through enrichment but are not processed by derivations.

### Parameter Reference Validation

Parameters with `for` references (e.g., stride parameters referencing their array) MUST reference existing parameters in the same variant.

If a parameter declares `for: "x"` but no parameter named "x" exists:
```
Variant '{variant_name}': parameter '{param_name}' references non-existent
parameter '{referenced_name}' via 'for' field.
Valid parameters: {list_of_param_names}
```

This is detected during enrichment when `derive_param_groups()` runs.

### Conditional Output Validation

Parameters with `conditional_on` (for optional outputs controlled by job flags) MUST satisfy:

1. **Referenced param exists**: The `conditional_on` value must name a parameter in the same variant
2. **Referenced param is an option**: The referenced parameter must have `role: option`
3. **This param is an output**: The param with `conditional_on` should have `role: output_array` or `role: output_scalar`

Validation errors:

```
Variant '{variant_name}': parameter '{param_name}' has conditional_on: '{ref}'
but no parameter named '{ref}' exists.
Valid parameters: {list_of_param_names}
```

```
Variant '{variant_name}': parameter '{param_name}' has conditional_on: '{ref}'
but '{ref}' has role '{actual_role}', expected role: option.
```

```
Variant '{variant_name}': parameter '{param_name}' has conditional_on but
has role '{actual_role}'. conditional_on is only valid for output_array
or output_scalar roles.
```

This is detected at load time (Stage 1) during schema validation.

### Integer Model Resolution

**Critical requirement:** For NativeLibraries with `integer_model: detect`, the integer model (LP64 or ILP64) MUST be resolved **before** Stage 1 (Loading) begins, or at the absolute beginning of Stage 1 before any IR normalization.

**Rationale:** Enrichment (Stage 2) requires concrete types to correctly derive the `wrapper_signature`. For example, `blasint` must resolve to either `i32` (LP64) or `i64` (ILP64) before signature derivation runs. Late resolution will cause dependency failures.

#### Integer Model Resolution Algorithm

For a native library `L` and cache directory `C`, resolution MUST proceed as follows:

1. **Check environment override:**
   - **If** environment variable `POLYARRAY_INTEGER_MODEL` is set to `"lp64"` or `"ilp64"`:
     - Return the environment value (authoritative override)

2. **Check for concrete model:**
   - Let `model` = `L.integer_model`
   - **If** `model` is `"lp64"` or `"ilp64"`: return `model` (already concrete)

3. **Handle detection mode:**
   - **If** `model` is `"detect"`:
     - Let `cache_key` = `"{L.name}_{L.version or 'unknown'}"`
     - Let `cache_file` = `{C}/integer_model_{cache_key}.txt`
     - **If** `cache_file` exists: return its contents (cached result)
     - **Else**:
       - Run the Integer Model Probe Algorithm (see below)
       - Write result to `cache_file`
       - Return the detected model

4. **Invalid model:**
   - **If** `model` is any other value: MUST raise `ValueError`

### Integer Model Probe

The probe determines whether a BLAS library uses LP64 (32-bit integers) or ILP64 (64-bit integers).

#### Integer Model Probe Algorithm

For a native library `L`, the probe MUST:

1. **Validate library path:**
   - **If** `L.library_path` is null or missing:
     - MUST raise `IntegerModelDetectionError`:
       ```
       NativeLibrary '{L.name}' has no library_path.
       Set integer_model explicitly to 'lp64' or 'ilp64'.
       ```

2. **Inspect library symbols:**
   - Execute `nm -D {L.library_path}` with a **10 second timeout**
   - Let `symbols` = the command output

3. **Detect ILP64 indicators:**
   - Search `symbols` for patterns: `cblas_dgemm64`, `dgemm_64`, or `ilp64` (case-insensitive)
   - **If** any pattern matches: return `"ilp64"`
   - **Else**: return `"lp64"` (default)

4. **Handle errors:**
   - **If** timeout expires: MUST raise `IntegerModelDetectionError`:
     ```
     Integer model detection timed out for '{L.name}'.
     Set integer_model explicitly to 'lp64' or 'ilp64'.
     ```
   - **If** library file not found: MUST raise `IntegerModelDetectionError`:
     ```
     Library not found: {L.library_path}.
     Set integer_model explicitly to 'lp64' or 'ilp64'.
     ```

**Cache location:** `.polyarray/cache/native_libraries/integer_model_{library}_{version}.txt`

**Failure handling:** Detection failures MUST abort generation immediately with no silent fallback. There is no degraded mode - an unresolved integer model prevents all code generation.

**Pipeline position:**

```
[Integer Model Resolution] → Loading → Enrichment → Availability → Rendering
 ↑
 Happens here, before any IR normalization
```

**Contract:** By the time `LoadedSpec` is returned, every `native_library.integer_model` MUST be a concrete value (`"lp64"` or `"ilp64"`), never `"detect"`. Enrichment derivations depend on this being resolved.

### Outputs

```python
@dataclass
class LoadedSpec:
    blas: dict               # Operations with variants
    lapack: dict             # LAPACK operations
    protocols: dict          # Protocol definitions (keyed by name)
    providers: dict          # Provider definitions (keyed by name)
    native_libraries: dict   # NativeLibrary definitions (keyed by name)
    array: dict              # Array API spec
    runtime: dict            # Runtime algorithm spec
    lang_config: dict        # Language configuration
```

### Where Protocols Live in the IR

Protocols are **top-level entities**, not nested within Operations:

```python
IR = {
    "operations": {...},      # Operations keyed by name
    "protocols": {            # Protocols keyed by name
        "openblas_threading": {...},
        "mkl_threading": {...},
        "cublaslt_matmul": {...},
    },
    "methods": {...},
    "runtime": {...},
    "providers": {...},       # Providers keyed by name
    "native_libraries": {...}, # NativeLibraries keyed by name
    ...
}
```

**Protocol-Operation relationship:**
- Protocols are defined separately in `annotations/protocols/`
- An Operation may **reference** a protocol by name (e.g., `operation.protocol: "cublaslt_matmul"`); missing references are a **load-time error**, not deferred.
- Most BLAS operations don't reference any protocol (query semantics: pure read, no handles)
- The protocol reference is resolved during IR normalization, similar to Method→Operation resolution

### Unresolved Protocol Reference

If an operation declares `protocol: "foo"` but no protocol named "foo" exists:

1. Fail at load time (before enrichment)
2. Error message:
   ```
   Operation '{op_name}' references non-existent protocol '{protocol_name}'.
   Define protocol in annotations/protocols/{protocol_name}.yml
   ```

### IR Normalization

During loading, certain structures are normalized for derivation use:

| Conceptual (entities.md) | Enriched IR (derivations) | Reason |
|--------------------------|---------------------------|--------|
| `parameters: AbiParameter[]` | `params: dict[name → {...}]` | Keyed access for JMESPath queries |
| `variants: Variant[]` | `variants: dict[name → {...}]` | Keyed access by variant name |
| `method.operation: string` | `method._resolved_operation: dict` | Enable `@resolved.` prefix queries |
| `operation.protocol: string` | `operation._resolved_protocol: dict` | Normalize protocol references before enrichment |
| (from `schema/types.yml`) | `operation._pattern_metadata: dict` | Pattern metadata for benchmark derivations (Stage 2) |

**Pattern Metadata Materialization:** During Loading, benchmark configuration metadata defined in `schema/types.yml` (keyed by `pattern` value) is loaded and attached to each operation as an internal field `_pattern_metadata`. This metadata is not stated in operation annotations; it is looked up and materialized during Loading based on the operation's `pattern` primitive field. Benchmark derivations later run during Enrichment (Stage 2) and use this materialized metadata to compute fields like `bench_shape`.

**Method reference resolution:** Methods reference operations using the `operation` field with the format `"library.operation"` (e.g., `operation: "blas.dot"`). During normalization, this is resolved to a direct dict reference.

#### Method Reference Normalization Algorithm

For a methods collection `M` and operations collection `O`, normalization MUST:

1. **For each** method in `M`:
   - Let `op_ref` = `method.operation`

2. **If** `op_ref` is null:
   - Set `method._resolved_operation` = `null`
   - Continue to next method

3. **Normalize legacy format:**
   - **If** `op_ref` is an array: let `op_ref` = first element (legacy `implements:` format)

4. **Extract operation name:**
   - **If** `op_ref` contains `"."`: let `op_name` = portion after the last `"."`
   - **Else**: let `op_name` = `op_ref`

5. **Resolve reference:**
   - **If** `op_name` exists in `O`: set `method._resolved_operation` = `O[op_name]`
   - **Else**: set `method._resolved_operation` = `null`

6. **Return** the modified methods collection

**Format normalization:** If annotations use the legacy format `implements: [blas.dot]` (array of references), the loader normalizes this to `operation: "blas.dot"` (string) by taking the first element. The canonical field name is `operation`, not `implements`.

This enables METHOD-scope derivations to use `@resolved.operation.*` queries.

### Reference Resolution Contract

**Timing:** All named references are resolved during Loading (Stage 1), before Enrichment begins. Resolution produces `_resolved_*` fields containing the target object.

**Reference Types:**

| Reference | Source Field | Target | Resolved Field |
|-----------|--------------|--------|----------------|
| Method → Operation | `method.operation` | Operation object | `method._resolved_operation` |
| Operation → Protocol | `operation.protocol` | Protocol object | `operation._resolved_protocol` |
| Handle → Parent | `handle.parent` | Handle in same protocol | `handle._resolved_parent` |
| Param → Param | `param.for` | Param in same variant | `param._resolved_for` |

**Resolution Depth:** Resolution is **shallow** - only the immediate target object is attached. The target's own references are resolved in their own resolution pass. For example, `method._resolved_operation` contains the full Operation object, which has its own `_resolved_protocol` field if the operation references a protocol.

**Derived Fields on Resolved Objects:** When a derivation queries `@resolved.operation.tier`:
- OPERATION scope is enriched **before** METHOD scope (scope ordering guarantee)
- Therefore, `tier` (a derived field) is available on the resolved operation
- Querying derived fields from not-yet-enriched scopes is a **registration-time error**

**Scope Execution Order (Normative):** Enrichment proceeds in strict order:
1. PROTOCOL scope (all derivations)
2. OPERATION scope (all derivations)
3. VARIANT scope (all derivations)
4. METHOD scope (all derivations)

Derivations in later scopes MAY query derived fields from earlier scopes via `@resolved.*` or `@parent.*`. Derivations MUST NOT query fields from later scopes.

**The enrichment IR is the dict-of-dicts shape defined in `derivation-registry.md`, with fields catalogued in `annotation-fields.md`. The `entities.md` document describes a higher-level conceptual model, not the serialization format.**

### Method Entity Instantiation

**Where Methods come from:** Method entities are loaded from `spec/array.yml`, not derived from Operations or Variants.

```yaml
# spec/array.yml
methods:
  dot:
    operation: dot              # Reference to Operation (by name)
    preconditions:
      - type: lengths_equal
        arrays: [self, other]
    result:
      kind: scalar
      dtype_from: self

  solve:
    operation: gesv             # Reference to LAPACK Operation
    preconditions:
      - type: is_matrix
        array: self
    result:
      kind: new_array

  shape:                        # View method - no backing operation
    preconditions: []
    result:
      kind: expr
      expr: self.shape
```

**Key points:**

1. **Methods are declared, not computed.** The `spec/array.yml` file explicitly lists every Array method. There is no automatic generation of methods from operations.

2. **Reference, not containment.** Unlike Variants (which are structurally contained in Operations), Methods **reference** Operations by name. This is resolved to a direct dict reference during normalization.

3. **View methods have no operation.** Methods like `shape`, `T`, `reshape` are pure view operations with no backing BLAS/LAPACK operation. They have `operation: null` or no `operation` field.

4. **Enrichment order matters.** During the Enrichment stage, Operations are enriched first, then Methods. This ensures `@resolved.operation.tier` can access the enriched `tier` field.

### Invariants After Loading

- All referenced files exist and are valid YAML
- Provider dependencies are resolved (all referenced NativeLibraries loaded)
- Integer model is resolved for all NativeLibraries: `integer_model` is `"lp64"` or `"ilp64"`, never `"detect"`
- Schema validation passed; missing fields are rejected here (fail-fast)
- Parameter arrays normalized to keyed dicts
- Method→Operation and Operation→Protocol references are resolved or generation aborts

---

## Stage 2: Enrichment

**Purpose:** Apply rule-based derivations to compute fields from primitives.

**Mechanism:** Derivations are registered in the derivation registry (`derivation-registry.md`) and executed via topological sort. Inputs are specified as JMESPath queries.

### The Key Principle

Enrichment operates on **field values**, never on **operation names**.

```python
# ALLOWED: derive from primitive field
tier = 'vector' if op['level'] == 1 else 'matrix'

# NOT ALLOWED: hardcoded per-operation knowledge
if op_name == 'gemm': ...
```

Domain knowledge lives in two places:
1. Per-operation primitives in annotations
2. Generic derivation rules operating on those primitives

### Inputs

- `LoadedSpec` from Stage 1
- `GenerationTarget` (available to derivations via `@target.` queries)

### Process

Enrichment delegates to the **unified derivation registry**.

#### Enrichment Algorithm

For a `LoadedSpec` and `GenerationTarget`, enrichment MUST proceed as follows:

1. **Validate references and schema (fail-fast):**
   - Validate all cross-entity references (methods, operations, protocols)
   - **If** any reference is unresolved or invalid: MUST raise `ValidationError` immediately
   - Validation MUST complete before any derivation executes

2. **Execute registry derivations:**
   - Run all registered derivations in topological dependency order
   - Process scopes in fixed order: PROTOCOL, then OPERATION, then VARIANT, then METHOD
   - Each derivation receives its declared inputs via JMESPath query resolution

3. **Compute fixtures (effectful, outside registry):**
   - Apply the Fixture Caching Algorithm (see below)
   - Fixtures are computed separately because they involve I/O (file system, numpy evaluation)

4. **Return** an `EnrichedSpec` containing the enriched IR and computed fixtures

**Invariants:**
- Validation (step 1) MUST complete before derivation (step 2)
- Scope order (PROTOCOL, OPERATION, VARIANT, METHOD) is fixed and MUST NOT be altered
- Derivations are pure functions; fixtures are the only effectful computation

**Key insight:** All derived fields—including METHOD-scope fields like `preconditions_facts`, `blas_op`, and `call_pattern`—are computed by the same registry. The `@resolved.` prefix enables METHOD derivations to access enriched operation data.

**Validation discipline:** Registry inputs are validated against the canonical IR schema before execution. Missing required inputs or unclassifiable combinations raise `DerivationError` and abort generation; there is no "skip with warning" path.

### The Derivation Registry

All derived fields are computed by registered derivations. See `derivation-registry.md` for the full mechanism.

```python
@registry.register("tier", Scope.OPERATION,
    inputs={"level": "level"},
    doc="Derive operation tier from BLAS level")
def derive_tier(level: int) -> str:
    if level == 1:
        return "vector"
    elif level in (2, 3):
        return "matrix"
    else:
        return "special"
```

The registry expects the **canonical IR schema** defined in `annotation-fields.md`/`derivation-registry.md`. Queries are validated against that schema before execution, and enrichment always proceeds in the explicit order `PROTOCOL → OPERATION → VARIANT → METHOD`.

**Key properties:**
- Inputs are JMESPath queries (e.g., `@parent.pattern`, `params[?role == 'inout_array']`)
- Derivations are pure functions (no I/O)
- Dependencies form a DAG; cycles are detected when computing execution order (first `get_order()` call)
- Fixed enrichment order: PROTOCOL → OPERATION → VARIANT

### What Enrichment Does NOT Do

| Anti-pattern | Why It's Wrong | Where Knowledge Belongs |
|--------------|----------------|------------------------|
| `if op_name == 'gemm'` | Hardcoded domain knowledge | `annotations/cblas_level3.yml` |
| `TEST_SHAPE_MAP[op]` | Hardcoded classification | Derive from `pattern` + `return_type` |
| `is_complex_simple(variant)` | Classifying by inspection | Derive from `dtype` |

### The Test: Can a New Contributor Run Enrichment?

If someone who knows nothing about BLAS can read the enrichment code and understand what it does, enrichment is mechanical.

If they need to understand BLAS to understand enrichment, you've leaked domain knowledge.

### Principled Derivation IS Allowed

The rule is not "no derivation" but "principled derivation from primitives."

**Allowed:**
```python
# tier: derived from primitive 'level' field
@registry.register("tier", Scope.OPERATION, inputs={"level": "level"})
def derive_tier(level: int) -> str:
    if level == 1: return 'vector'
    elif level in (2, 3): return 'matrix'
    else: return 'special'
```

**Not allowed:**
```python
# WRONG: hardcoded map using operation names
TEST_SHAPE_MAP = {"dot": "scalar_reduction", "nrm2": "scalar_reduction"}
```

The derivation function knows nothing about `dot` or `nrm2`. It works from the `level` field, which is a stated primitive.

See `annotation-fields.md` for the canonical field list and `derivation-registry.md` for the registry mechanism.

### Benchmark Derivations

Benchmark configuration (e.g., `bench_shape`) is DERIVED during Enrichment (Stage 2), not stated in annotations. The derivation process:

1. **Loading** (Stage 1): Pattern metadata from `schema/types.yml` is materialized as `_pattern_metadata` on each operation (keyed by the operation's `pattern` field)
2. **Enrichment** (Stage 2): Benchmark derivations access `_pattern_metadata` and `pattern` to compute derived fields like `bench_shape`

**Example:**

```python
@registry.register("bench_shape", Scope.OPERATION,
    inputs={"pattern": "pattern", "pattern_meta": "@parent._pattern_metadata"})
def derive_bench_shape(pattern: str, pattern_meta: dict | None) -> str | None:
    """Derive benchmark shape from pattern metadata."""
    if pattern_meta is None:
        return None
    # pattern_meta contains the benchmark configuration for this pattern
    return pattern_meta.get("default_bench_shape", "default")
```

This keeps domain knowledge (pattern metadata) in `schema/types.yml` and derivation rules in the registry, maintaining the separation of concerns.

### Fixtures: Stated Expression, Mechanical Evaluation

Fixture expressions are stated in specs. Enrichment evaluates them mechanically.

**Note:** Fixture evaluation is separate from the derivation registry. Derivations are pure functions; fixture evaluation calls numpy (effectful). See `annotation-fields.md` for the Primitive/Derived/Evaluated distinction.

```yaml
# In annotations/cblas_level1.yml
dot:
  fixture:
    inputs: { x: [1.0, 2.0, 3.0], y: [4.0, 5.0, 6.0] }
    expr: "np.dot(x, y)"  # Stated: the semantic meaning
    # expected: 32.0      # Derived: mechanically evaluated
```

The expression "np.dot(x, y)" captures the **meaning** of the operation. Enrichment doesn't know what `dot` means - it just runs numpy.

### Fixture Caching

Evaluating fixtures for 400+ variants x multiple providers involves spinning up numpy for each. This is the bottleneck of generation.

**Requirement:** Fixtures MUST be cached to disk based on a hash of the operation spec.

#### Fixture Caching Algorithm

For a `LoadedSpec` and cache directory `C`, fixture retrieval MUST:

1. **Verify NumPy availability:**
   - **If** NumPy import fails: MUST raise `EnvironmentError`:
     ```
     NumPy is required for fixture evaluation.
     Install with: pip install numpy
     ```

2. **Compute cache key:**
   - Let `cache_key` = JSON encoding of:
     - `spec.blas` (operation specifications)
     - `GENERATOR_VERSION` (current generator version string)
     - `numpy.__version__` (NumPy version)
   - Sort keys for deterministic hashing

3. **Compute cache hash:**
   - Let `spec_hash` = first 16 characters of SHA-256 hash of `cache_key`
   - Let `cache_file` = `{C}/fixtures_{spec_hash}.json`

4. **Check cache:**
   - **If** `cache_file` exists: return its parsed JSON contents

5. **Compute fixtures (cache miss):**
   - Evaluate all fixture expressions via NumPy
   - Write results to `cache_file`
   - Return the computed fixtures

**Cache invalidation:** Hash includes:
- Operation primitives (spec changes → cache miss)
- Generator version (codegen changes → cache miss)
- NumPy version (float rounding changes → cache miss)

**Cache location:** Project-local at `.polyarray/cache/fixtures/`. This ensures reproducible builds - the cache travels with the project.

**Eviction policy:** None. Fixture files are small (test vectors, expected scalars). Old cache files accumulate but don't cause problems. Users may manually delete `.polyarray/cache/` to force regeneration.

**NumPy dependency:** NumPy is mandatory for fixture evaluation. There is no degraded mode or fallback. This is a hard error that aborts the entire generation pipeline. Without NumPy, fixtures cannot be evaluated, and generated tests would have no expected values. The generator MUST NOT proceed with missing, stale, or placeholder fixture data.

### Fixture Evaluation Errors

If fixture evaluation raises an exception:

1. Generation MUST fail immediately (fail-fast)
2. Error message MUST include:
   - Operation and variant names
   - The fixture expression that failed
   - The exception message from NumPy
3. Stale cache entries MUST NOT be used as fallback
4. User must fix the annotation or upgrade NumPy

Example error:
```
Fixture evaluation failed for operation 'potrf', variant 'f64':
  Expression: np.linalg.cholesky(A)
  Error: numpy.linalg.LinAlgError: Matrix is not positive definite
```

### METHOD Scope: Bridging Array API to BLAS

The **METHOD scope** in the unified derivation registry bridges:
- **Low-level:** Enriched Operations and Variants (BLAS/LAPACK functions)
- **High-level:** Array methods (user-facing API like `arr.dot()`)

Unlike other scopes that use `@parent.` for structural containment, METHOD uses `@resolved.` to access pre-resolved operation references.

**Data flow:**

```
spec/array.yml          annotations/*.yml
      │                        │
      └───────┬────────────────┘
              │
              ▼ (loading + reference resolution)
        _resolved_operation attached
              │
              ▼ (enrichment: METHOD scope)
    preconditions_facts, method_params,
    result_facts, blas_op, call_pattern
              │
              ▼
         Template context
              │
              ▼
    {% for precond in method.preconditions_facts %}
        {{ render_precondition(precond) }}
    {% endfor %}
    {{ render_call(method.call_pattern) }}
```

**How METHOD derivations access operations:**

```python
# METHOD-scope derivation using @resolved. prefix
@registry.register("blas_op", Scope.METHOD,
    inputs={"operation": "@resolved.operation"},  # Pre-resolved during loading
    doc="Build BLAS variant mapping from resolved operation")
def derive_blas_op(operation: dict | None) -> dict | None:
    if not operation:
        return None
    variants = operation.get("variants", {})
    return {
        "name": operation["name"],
        "f32": next((v for v in variants.values() if v.get("dtype") == "f32"), None),
        # ...
    }
```

**Relationship to composition model:**

METHOD-scope derived fields enable layer independence (see `composition.md`):
- Array layer uses `preconditions_facts`, `result_facts`
- Wrapper layer selection uses `call_pattern.style`
- FFI layer uses `blas_op.arg_map`

See `facts.md` for the complete fact type catalog (precondition types, result kinds, etc.).

### Outputs

```python
@dataclass
class EnrichedSpec:
    base: LoadedSpec        # Original loaded spec (with derived fields added in-place)
    fixtures: dict          # Test fixtures
    # All derived fields (PROTOCOL, OPERATION, VARIANT, METHOD scopes)
    # are added in-place to their respective entities in base.*
```

### Protocol Validation

**When:** Protocol well-formedness is validated at the **start** of the Enrichment stage, before any derived fields are computed. This is a fail-fast check.

**Why separate from derivation:** Validation is **constraint checking**, not derivation. A malformed protocol (e.g., Consume before Create) is a bug in the spec, not something derivations should handle.

#### Protocol Validation Timing

Protocol validation MUST execute as the first step of enrichment:

1. **For each** protocol `P` in `spec.protocols`:
   - Run well-formedness validation on `P`
   - **If** validation returns errors:
     - MUST raise `ProtocolValidationError` with protocol name and error list
     - Enrichment MUST NOT proceed

2. **Only after** all protocols validate successfully:
   - Begin registry derivations (PROTOCOL scope first)

**Pipeline position:**

```
Loading → [Protocol Validation] → Enrichment (PROTOCOL → OPERATION → VARIANT → METHOD) → Availability → Rendering
          ↑
          Happens here, before any scope enrichment
```

The `validate_protocol()` function (defined in `protocol-algebra.md`) checks:
- Create-before-use: `Create(H)` precedes all `Use(H)`
- Use-before-consume: All `Use(H)` precede `Consume(H)`
- Single-consume: `Consume(H)` occurs at most once per handle
- Nested cleanup: Child handles destroyed before parent handles
- MutateGlobal requires thread_config: Protocols with `MutateGlobal` phases must have `thread_config`

Validation errors are **generation-time failures**, not runtime errors. A malformed protocol spec is a bug in the annotations.

### Invariants After Enrichment

**Derivation completeness:**
- All registered derivations for each scope have executed
- Derivation execution order respects dependency DAG (topological sort)
- No derivation raised `DerivationError` (missing required input or unclassifiable combination)

**Operation scope:**
- Every Operation has `tier` (derived from `level`)
- Every Operation has `test_meta` (aggregated from variants)

**Variant scope:**
- Every Variant has `supported`, `is_complex`, `is_real` (dtype classification)
- Every Variant has `param_groups`, `cblas_args`, `wrapper_signature` (signature analysis)
- Every Variant has `test_shape` (test pattern classification)

**Protocol scope:**
- Every Protocol is well-formed (validation passed before enrichment)
- Every Protocol has `protocol_shape`, `needs_raii`, `needs_destroy_checked`
- Every Protocol has `public_handles`, `error_modes`

**Method scope:**
- Every Method with `_resolved_operation` has `preconditions_facts`, `blas_op`, `call_pattern`
- Methods without operations (view methods) have no BLAS-related derived fields
- Method `_resolved_operation` points to enriched Operation (derived fields accessible)

**Override prohibition:**
- No derived field appears in original YAML (would raise `OverrideError`)
- Primitives and derived fields have disjoint names per scope

**Purity:**
- No I/O performed during derivation (derivations are pure)
- Fixture evaluation (effectful) is separate from derivation

---

## Stage 3: Availability

**Purpose:** Determine what can be generated for a specific `GenerationTarget`, resolve module providers, and annotate the IR with availability status. This stage does NOT prune the IR; it annotates it so templates can make informed decisions.

### Inputs

- `EnrichedSpec` from Stage 2 (operations, variants, protocols, methods with all derived fields)
- `GenerationTarget`: `(PackageSpec, Language, Binding, Platform)` tuple

**PackageSpec** is the resolved dependency plan containing:
- `providers`: List of provider names to use (e.g., `["openblas-linalg"]`)
- `native_libraries`: Resolved NativeLibrary references from provider `native_deps`
- `preset`: Optional preset name that produced this PackageSpec

### Output Fields Added

Availability adds fields **in-place** to the enriched IR (following the same pattern as Enrichment). This preserves the full IR for templates that need to generate stubs, documentation, or conditional compilation.

#### Module/Provider Resolution

Module resolution determines which Provider covers each operation. Operations declare their module (e.g., `module: blas`), Providers declare what modules they cover (e.g., `modules: [blas, lapack]`), and the PackageSpec specifies which providers to use.

##### Module/Provider Resolution Algorithm

For an operation `O` and generation target `T`, resolution MUST proceed as follows:

1. **Validate operation module:**
   - Let `module` = `O.module`
   - **If** `module` is null or missing:
     - MUST raise `ModuleResolutionError`:
       ```
       Operation '{O.name}' has no module field
       ```

2. **Search providers for module coverage:**
   - For each provider name `P_name` in `T.package_spec.providers` (in declaration order):
     - Let `P` = `T.providers[P_name]`
     - **If** `module` is in `P.modules`:
       - Proceed to step 3 (find native library)
   - **If** no provider covers `module`: go to step 4 (error)

3. **Find native library with matching interface:**
   - For each dependency `D` in `P.native_deps`:
     - Let `lib` = `T.native_libraries[D.library]`
     - **If** `lib` has an interface for `module`:
       - **Return** `(P, lib)`
   - **If** no matching native library found:
     - MUST raise `ModuleResolutionError`:
       ```
       Provider '{P_name}' covers module '{module}'
       but has no NativeLibrary with matching interface
       ```

4. **No provider found:**
   - Collect all available modules from all providers in `T.package_spec`
   - MUST raise `ModuleResolutionError`:
     ```
     No provider covers module '{module}'.
     Available modules from providers: {sorted_modules}
     ```

**When resolution runs:** Module resolution runs at the start of Stage 3 (Availability), before variant availability computation. The resolved Provider and NativeLibrary for each operation's module is used during availability checks.

**Example configurations:**

```yaml
# PackageSpec with single provider (covers both BLAS and LAPACK)
providers: ["openblas-linalg"]

# PackageSpec with multiple providers (mixed configuration)
providers:
  - blis-blas       # BLIS for BLAS operations
  - openblas-lapack # OpenBLAS for LAPACK operations
```

**Provider validation:** During loading, Providers MUST declare which modules they cover:

```yaml
# packaging/providers/openblas-linalg.yml
provider:
  name: openblas-linalg
  modules: [blas, lapack]
  native_deps:
    - library: openblas

# packaging/providers/blis-blas.yml
provider:
  name: blis-blas
  modules: [blas]  # No LAPACK
  native_deps:
    - library: blis
```

Module resolution is **fail-fast**: If an operation requires a module and no provider covers it, generation aborts with a clear error message. Templates receive only successfully resolved operations.

#### Variant-Level Availability

For each **Variant**, add:

```yaml
availability:
  status: available | unavailable | degraded
  reason: null | provider_missing | interface_mismatch | binding_limited | platform_unsupported | dtype_unsupported | variant_unsupported
  fallback: null | <alternative_variant_name>  # For degraded cases only
```

**Status values:**

| Status | Meaning | Template Action |
|--------|---------|-----------------|
| `available` | Can be generated with full functionality | Render normally |
| `unavailable` | Cannot be generated for this target | Skip or render stub |
| `degraded` | Can be generated with reduced functionality | Render with fallback |

**Reason values:**

| Reason | Meaning | Example |
|--------|---------|---------|
| `null` | No issue (status is `available`) | Standard variant |
| `provider_missing` | Provider does not cover this operation/dtype | OpenBLAS provider lacks `cblas_cdotc` |
| `interface_mismatch` | NativeLibrary provides different interface than operation requires | Accelerate has Fortran LAPACK, not LAPACKE |
| `binding_limited` | Binding cannot express this variant | ctypes cannot handle complex returns |
| `platform_unsupported` | Platform constraints prevent generation | WASM lacks threading for parallel gemm |
| `dtype_unsupported` | Platform lacks hardware support for dtype | f16 on WASM |
| `variant_unsupported` | Derived `supported` field is false | For patterns not handled by templates (output_scalar patterns are handled via `needs_output_scalar_wrapper`, not marked unsupported) |

#### Method-Level Availability

For each **Method**, add:

```yaml
availability:
  status: available | unavailable | partial
  available_variants: [list of variant names that can be generated]
  unavailable_variants:
    - name: <variant_name>
      reason: <reason>
  fallback_method: null | <method_name>  # Alternative if this method is unavailable
```

**Status values:**

| Status | Meaning | Template Action |
|--------|---------|-----------------|
| `available` | All referenced variants are available | Render normally |
| `partial` | Some but not all variants available | Render with dtype restrictions |
| `unavailable` | No variants available | Skip or render stub |

### Provider-Level Availability Shorthand

When a Provider declares `availability.<module>: available` without a per-operation breakdown, this is interpreted as "all standard operations for this module are available for all dtypes."

**Resolution order:**

1. Check explicit `provider.availability[operation][dtype]` (most specific)
2. Check `provider.availability[module]` (module-level shorthand)
3. Default: unavailable

This shorthand is convenient for providers that support all standard BLAS/LAPACK operations. Providers with limitations should use explicit per-operation maps.

### Missing Availability Entries

If an operation is not found in the Provider's availability map:

1. Check if provider has module-level shorthand (`availability.<module>: available`)
2. If no entry found, the operation is **unavailable**
3. Set `status: "unavailable"` with `reason: "no_availability_entry"`

This is a fail-safe default. Providers must explicitly declare available operations.

##### Availability Lookup Algorithm

For an operation `O`, variant `V`, and provider `P`, the lookup MUST proceed as follows:

1. **Check explicit per-operation availability:**
   - Let `provider_avail` = `P.availability`
   - **If** `O.name` exists in `provider_avail`:
     - Return `provider_avail[O.name][V.dtype]` (default `false` if dtype missing)

2. **Check module-level shorthand:**
   - Let `module` = `O.module` (default `"blas"`)
   - **If** `module` exists in `provider_avail`:
     - Let `module_avail` = `provider_avail[module]`
     - **If** `module_avail` equals `"available"`: return `true` (shorthand for all operations)
     - **If** `module_avail` is a dict: return `module_avail[V.dtype]` (default `false`)

3. **Default (fail-safe):**
   - Return `false`

**Precedence order:** Explicit operation > module shorthand > default unavailable.

**Rationale:** The fail-safe default prevents accidentally generating code for operations the provider doesn't cover. Providers must explicitly list available operations in their availability map.

**Command-specific behavior:**

- **`generate` command:** Missing availability entries MUST raise `AvailabilityError` and abort generation. This is a hard error - incomplete provider configuration prevents code generation.
  ```
  AvailabilityError: Operation '{op_name}' has no availability entry in provider '{provider_name}'.
  Add availability entry or use --allow-partial to generate with unavailable variants.
  ```

- **`validate` command:** Missing availability entries MAY produce a WARNING without aborting. This allows exploratory development and incremental provider configuration.
  ```
  Warning: Operation '{op_name}' has no availability entry in provider '{provider_name}'.
  Marking all variants unavailable.
  ```

### Computation Rules

The availability computation follows a deterministic priority order. Each check is evaluated in sequence; the first failing check determines the result.

##### Variant Availability Algorithm

For a variant `V`, operation `O`, provider `P`, native library `L`, and target `T`, availability MUST be computed as follows:

1. **Check generation mode (highest priority):**
   - Let `mode` = `O.generation_mode` (default `"normal"`)
   - **If** `mode` equals `"manual"`:
     - Return `{status: "unavailable", reason: "manual_override", fallback: null}`

2. **Check interface compatibility:**
   - **If** `O.interface` is non-null:
     - Let `provided` = list of interface IDs from `L.interfaces`
     - **If** `O.interface` not in `provided`:
       - Return `{status: "unavailable", reason: "interface_mismatch", fallback: null}`

3. **Check provider coverage:**
   - Apply the Availability Lookup Algorithm for `(O, V, P)`
   - **If** lookup returns `false`:
     - Return `{status: "unavailable", reason: "provider_missing", fallback: null}`

4. **Check binding capabilities:**
   - **If** `V.is_complex` is `true` AND `T.binding.capabilities.supports_complex` is `false`:
     - Return `{status: "unavailable", reason: "binding_limited", fallback: null}`
   - **If** `V.param_groups.output_scalar` exists AND `T.binding.capabilities.supports_output_params` is `false`:
     - Return `{status: "unavailable", reason: "binding_limited", fallback: null}`

5. **Check platform hardware constraints:**
   - **If** `V.dtype` is `"f16"` or `"bf16"`:
     - Let `hw_mode` = `T.platform.hardware.{dtype}_mode` (default `"unavailable"`)
     - **If** `hw_mode` equals `"unavailable"`:
       - Return `{status: "unavailable", reason: "platform_unsupported", fallback: null}`
     - **If** `hw_mode` equals `"emulated"`:
       - Let `fallback` = f32 variant name if exists, else `null`
       - Return `{status: "degraded", reason: "dtype_unsupported", fallback: fallback}`

6. **Check variant-level supported flag:**
   - **If** `V.supported` is `false`:
     - Return `{status: "unavailable", reason: "variant_unsupported", fallback: null}`

7. **All checks passed:**
   - Return `{status: "available", reason: null, fallback: null}`

**Priority order:** The checks MUST execute in the order listed (1-7). The first failing check determines the result.

##### Method Availability Algorithm

For a method `M` and operation manifest, method availability MUST be computed as follows:

1. **Check for backing operation:**
   - Let `resolved_op` = `M._resolved_operation`
   - **If** `resolved_op` is null (view method with no backing operation):
     - Return `{status: "available", available_variants: [], unavailable_variants: [], fallback_method: null}`

2. **Aggregate variant availability:**
   - Let `op_manifest` = manifest entry for `resolved_op.name`
   - Initialize `available` = empty list
   - Initialize `unavailable` = empty list
   - For each variant `V` in `op_manifest.variants`:
     - **If** `V.status` is `"available"` or `"degraded"`: append to `available`
     - **Else**: append `{name: V.name, reason: V.reason}` to `unavailable`

3. **Determine method status:**
   - **If** `available` is empty: let `status` = `"unavailable"`
   - **Else if** `unavailable` is empty: let `status` = `"available"`
   - **Else**: let `status` = `"partial"`

4. **Return** `{status: status, available_variants: available, unavailable_variants: unavailable, fallback_method: null}`

**Status classification:**
- `"available"` - all variants available
- `"partial"` - some variants available, some unavailable
- `"unavailable"` - no variants available

### Full Availability Process

##### Availability Computation Orchestration

For an `EnrichedSpec` and `GenerationTarget`, the full availability computation MUST proceed as follows:

1. **Resolve module providers:**
   - Initialize `module_providers` = empty map
   - For each operation `O` in `spec.operations`:
     - Let `module` = `O.module`
     - **If** `module` is non-null AND not in `module_providers`:
       - Apply the Module/Provider Resolution Algorithm
       - Store result in `module_providers[module]`

2. **Compute layer plan:**
   - Let `layer_plan` = computed layer ordering from `target.layers`

3. **Compute variant availability (in-place):**
   - For each operation `O` in `spec.operations`:
     - Let `resolved` = `module_providers[O.module]`
     - **If** `resolved` is null (no provider for module):
       - For each variant `V` in `O.variants`:
         - Set `V.availability` = `{status: "unavailable", reason: "provider_missing", fallback: null}`
       - Continue to next operation
     - Let `(provider, native_library)` = `resolved`
     - For each variant `V` in `O.variants`:
       - Apply the Variant Availability Algorithm
       - Set `V.availability` = result

4. **Build manifest summary:**
   - Initialize `manifest` with:
     - `layers`: the computed layer plan
     - `modules`: map of module to `{provider, native_library}` names
     - `operations`: empty map
     - `methods`: empty map
   - For each operation `O` in `spec.operations`:
     - Add `manifest.operations[O.name]` = variant availability summary

5. **Compute method availability (in-place):**
   - For each method `M` in `spec.methods`:
     - Apply the Method Availability Algorithm
     - Set `M.availability` = result
     - Add to `manifest.methods[M.name]`

6. **Attach manifest to spec:**
   - Set `spec.manifest` = `manifest`

7. **Return** the modified spec

**Invariants:**
- Availability is added **in-place** to entities (no pruning)
- Templates filter on `availability.status`, never prune IR
- Manifest provides quick lookup for template rendering

---

## Stage 4: Re-Enrichment

**Purpose:** Compute derived fields that depend on availability status. This stage runs AFTER availability computation but BEFORE rendering, allowing derivations to refine fields based on what will actually be generated.

**Why this exists:** Some code generation decisions (like Rust trait splitting for partial availability) depend on knowing which variants are available. These decisions MUST be made in derivations, not templates ("templates don't compute"). Stage 4 derivations are marked with `phase=DerivationPhase.POST_AVAILABILITY` and run after Stage 3 availability computation.

**Example:** The `effective_call_pattern` derivation refines `call_pattern` based on availability status:
- If a method has partial availability (some dtypes unavailable) AND the target language uses monomorphization (Rust, Zig), the derivation sets `needs_trait_split: true`
- Templates then render based on this pre-computed flag, no logic required

**See:** `derivation-registry.md` section "Availability-Aware Derivations (Stage 4: Re-Enrichment)" for the full mechanism and example derivations.

**Key principle:** The Stage 2 `call_pattern` derivation computes the *base* call pattern. The Stage 4 `effective_call_pattern` derivation refines it based on availability. Templates use `effective_call_pattern`, which contains all the information needed to render correctly.

### Process

#### Re-Enrichment Algorithm

For an `EnrichedSpec` (with availability computed) and `GenerationTarget`, re-enrichment MUST:

1. **Execute POST_AVAILABILITY derivations:**
   - Filter registry for derivations with `phase = POST_AVAILABILITY`
   - Execute in topological dependency order
   - Follow scope ordering: PROTOCOL, then OPERATION, then VARIANT, then METHOD

2. **Return** the modified spec with additional derived fields

**Integration with availability computation:** Re-enrichment is invoked from within `compute_availability()`, after manifest construction but before returning:

1. Compute all availability (steps 1-6 of Availability Computation Orchestration)
2. Attach manifest to spec
3. **Run re-enrichment** (POST_AVAILABILITY derivations)
4. Return the spec

### Stage 4 Invariants

**Execution timing:**
- Runs AFTER Stage 3 (Availability) completes
- Runs BEFORE Stage 5 (Form Lowering) begins
- Called from within `compute_availability()` function, after manifest construction

**Scope ordering:**
- Stage 4 follows the same scope ordering as Stage 2: PROTOCOL → OPERATION → VARIANT → METHOD
- Currently only METHOD-scope POST_AVAILABILITY derivations are defined
- Future scopes would follow the same ordering if needed

**Input availability:**
- POST_AVAILABILITY derivations can access ALL Stage 2 derived fields (all Stage 2 enrichment has completed)
- POST_AVAILABILITY derivations can access `availability` fields added by Stage 3
- For METHOD scope: `@resolved.operation` points to fully enriched operation with availability data on variants

**Query restrictions:**
- Same as Stage 2 scope rules (see `derivation-registry.md`)
- METHOD scope: MAY use `@resolved.` (to access operation), `@target.` (generation target)
- METHOD scope: MUST NOT use `@parent.` (no structural parent)

**Contract with derivation-registry.md:**
- Derivations mark themselves with `phase=DerivationPhase.POST_AVAILABILITY` parameter
- Registry's `enrich_post_availability()` method filters and executes these derivations
- Execution uses same JMESPath query mechanism as Stage 2
- Same purity requirements: derivations are pure functions, no I/O

**Currently defined POST_AVAILABILITY derivations:**

| Field | Scope | Inputs | Purpose |
|-------|-------|--------|---------|
| `effective_call_pattern` | METHOD | `call_pattern`, `availability` | Refine call pattern with dtype coverage information for template rendering |

**Output:**
- Derived fields are added in-place to entities, same as Stage 2
- No separate IR object created
- Fields are immediately available to Stage 6 (Rendering)

### IR Handling: Annotate, Don't Prune

**Critical design decision:** Unavailable variants and methods MUST remain in the IR with `availability.status = "unavailable"`.

**Rationale:**

1. **Stubs:** Templates may generate stub functions that throw "not available" errors
2. **Documentation:** Doc generators need to list all operations, noting which are unavailable
3. **Conditional compilation:** Some languages (Rust, Zig) can use `#[cfg]` for optional features
4. **Debugging:** Developers need to see why a variant is unavailable
5. **Cross-reference integrity:** Methods reference operations; pruning breaks references

**Implementation constraint:** The renderer receives the full IR. Filtering happens in templates, not in the availability stage.

### Template Contract

Templates MUST filter on availability status. The standard pattern:

```jinja2
{# Rendering variants with availability awareness #}
{% for variant in operation.variants.values() %}
{% if variant.availability.status == "available" %}
    {{ render_variant(variant) }}
{% elif variant.availability.status == "degraded" %}
    {{ render_degraded_variant(variant, variant.availability.fallback) }}
{% else %}
    {# variant.availability.status == "unavailable" #}
    {# Options: skip, render stub, or render doc-only #}
    {% if config.render_stubs %}
    {{ render_stub_variant(variant, variant.availability.reason) }}
    {% endif %}
{% endif %}
{% endfor %}
```

**Method rendering with partial availability:**

```jinja2
{% for method in methods.values() %}
{% if method.availability.status == "available" %}
    {{ render_method(method) }}
{% elif method.availability.status == "partial" %}
    {# Method available but not for all dtypes #}
    {{ render_partial_method(method, method.availability.available_variants) }}
{% else %}
    {# method.availability.status == "unavailable" #}
    {% if config.render_stubs %}
    {{ render_stub_method(method, method.availability.unavailable_variants) }}
    {% endif %}
{% endif %}
{% endfor %}
```

### Manifest Structure

The manifest is a summary attached to the spec for quick lookups:

```python
Manifest = {
    "layers": {
        "ffi": bool,
        "wrapper": bool,
        "array": bool,
    },
    "modules": {
        "<module_name>": {
            "provider": "<resolved_provider_name>",
            "native_library": "<resolved_native_library_name>",
        }
    },
    "operations": {
        "<op_name>": {
            "variants": {
                "<variant_name>": {
                    "status": "available" | "unavailable" | "degraded",
                    "reason": str | None,
                    "fallback": str | None,
                }
            }
        }
    },
    "methods": {
        "<method_name>": {
            "status": "available" | "unavailable" | "partial",
            "available_variants": [str],
            "unavailable_variants": [{"name": str, "reason": str}],
            "fallback_method": str | None,
        }
    },
    "summary": {
        "total_variants": int,
        "available_variants": int,
        "unavailable_variants": int,
        "degraded_variants": int,
        "by_reason": {
            "provider_missing": int,
            "interface_mismatch": int,
            "binding_limited": int,
            "platform_unsupported": int,
            "dtype_unsupported": int,
            "variant_unsupported": int,
            "manual_override": int,
        }
    }
}
```

### Manifest Lifecycle

**Serialization:** The manifest is an **in-memory data structure only**. It is NOT serialized to disk as a build artifact. The manifest exists only during the generation pipeline and is discarded after rendering completes.

**Rationale:** The manifest is an intermediate artifact, not a user-facing product. Its structure may change between generator versions. Users should not depend on manifest internals.

**Inspection:** For debugging, the manifest can be inspected via CLI:

```bash
# Show manifest summary
polyarray inspect manifest --target rust/openblas

# Show specific method availability
polyarray inspect manifest --target rust/openblas --method dot
```

The `inspect manifest` command pretty-prints the in-memory manifest without persisting it.

**Versioning:** The manifest has no schema version. It is generated fresh on each run and never read from disk.

### Validation Integration

The `polyarray validate` command MUST show availability computation results:

```bash
$ polyarray validate --providers openblas-linalg --lang rust --verbose

# ... Loading and Enrichment output ...

Stage 3: Availability
  ✓ Computed availability for 188 variants

  Summary:
    Available:   172 variants (91.5%)
    Degraded:      4 variants (2.1%)
    Unavailable:  12 variants (6.4%)

  Breakdown by reason:
    provider_missing:    4 (complex variants not covered by provider)
    interface_mismatch:  0
    binding_limited:     0
    platform_unsupported: 0
    dtype_unsupported:   4 (f16 emulated → degraded to f32)
    variant_unsupported: 4 (output_scalar pattern)
    manual_override:     0

  Method availability:
    Available: 28 methods
    Partial:    2 methods (complex dtypes only)
    Unavailable: 2 methods (no available variants)
```

### Generation Mode Interaction

The `generation_mode` field (from annotations) interacts with availability:

| Mode | Availability Behavior |
|------|----------------------|
| `normal` | Standard availability computation |
| `special` | Available if provider covers; uses special templates |
| `manual` | Always unavailable; code is hand-written |

```python
def compute_variant_availability(variant, operation, provider, native_library, target):
    mode = operation.get("generation_mode", "normal")

    if mode == "manual":
        # Manual operations are never generated
        return {"status": "unavailable", "reason": "manual_override", "fallback": None}

    if mode == "special":
        # Special operations use override templates if available
        # Still check provider availability
        if not lookup_availability(operation, variant, provider):
            return {"status": "unavailable", "reason": "provider_missing", "fallback": None}
        # Mark as available but needing special handling
        return {
            "status": "available",
            "reason": None,
            "fallback": None,
            "needs_special_template": True,  # Extra field for special mode
        }

    # Normal mode: full availability check
    # ... rest of computation
```

### Invariants After Availability

**Completeness:**
- Every variant in the enriched spec has an `availability` field
- Every method in the enriched spec has an `availability` field
- The manifest summarizes all availability decisions
- Provider availability holes raise `AvailabilityError` (fail-fast, no silent defaults)

**Consistency:**
- `generation_mode: manual` → `availability.status: unavailable`
- `variant.supported: false` → `availability.status: unavailable` with `reason: variant_unsupported`
- Platform f16/bf16 `mode: emulated` → `availability.status: degraded`
- View methods (no operation) → `availability.status: available`

**Traceability:**
- Every unavailable variant has a `reason` explaining why
- Methods list which variants are available/unavailable
- The manifest summary enables quick validation

**IR Integrity:**
- All entities remain in the IR (no pruning)
- Templates filter on `availability.status`, not on entity presence

- Fields are immediately available to Stage 6 (Rendering)

---

## Stage 5: Form Lowering

**Purpose:** Transform paradigm-neutral semantic forms into paradigm-specific forms ready for stencil rendering.

### Inputs

- `EnrichedSpec` from Stage 4 (with all derived fields including `method_body` containing semantic forms)
- `GenerationTarget` (specifically `@target.paradigm`)

### Process

Form Lowering transforms the generic `sequence_form` and other paradigm-neutral forms produced by derivations into paradigm-specific forms that stencils can render directly:

| Input Form | Algol Output | Lisp Output |
|------------|--------------|-------------|
| `sequence_form` with bindings | `block_form` with `bind_form` children | `let_form` with bindings + body |
| `sequence_form` without bindings | `block_form` | `let_form` with empty bindings (renders as `do` or `progn` in Lisp) |
| `block_form` | Direct render | Lower to `let_form` with empty bindings |
| `let_form` | Lower to `block_form` | Direct render |
| Generic `yield_form` | `return` statement | Last expression (no keyword) |

**Key derivation:** `lower_body_for_paradigm` transforms method bodies based on target paradigm.

#### Form Lowering Algorithm

For a method body `B` and target paradigm, form lowering MUST proceed as follows:

1. **Check if lowering needed:**
   - **If** `B.kind` is not `"sequence_form"`: return `B` unchanged (already paradigm-specific)

2. **Lower for Algol paradigm:**
   - **If** paradigm is `"algol"`:
     - Return `{kind: "block_form", statements: B.forms, has_braces: false}`

3. **Lower for Lisp paradigm:**
   - **If** paradigm is `"lisp"`:
     - Extract bindings: filter `B.forms` where `kind == "bind_form"`
     - Extract non-bindings: filter `B.forms` where `kind != "bind_form"`
     - Let `body_form` = last element of non-bindings, or `{kind: "literal_form", value: "nil", dtype: "void"}` if empty
     - Return `{kind: "let_form", bindings: bindings, body: body_form}`

4. **Unknown paradigm:**
   - MUST raise `UnknownParadigmError`:
     ```
     UnknownParadigmError: Unknown paradigm '{paradigm}'.
     Known paradigms: algol, lisp
     Reserved for future: stack, array
     ```
   - Silent pass-through is NOT allowed - unknown paradigms indicate configuration error

**Key insight:** Stencils become pure formatting with NO structural inference. Form Lowering performs all paradigm-aware structural transformation; stencils only format the result.

**Runtime Forms note:** Runtime algorithms defined in `schema/runtime.yml` are not subject to Form Lowering. They remain in Runtime Forms and are rendered in Stage 6 via runtime stencils.

### Outputs

Semantic form trees attached to methods are replaced with paradigm-specific form trees. No new IR objects are created; forms are modified in-place.

### Pipeline Position

```
Loading → Enrichment → Availability → Re-Enrichment → [Form Lowering] → Rendering
                                                      ↑
                                                      Happens here
```

### Invariants After Form Lowering

- All `sequence_form` instances are replaced with paradigm-appropriate forms (`block_form` for Algol, `let_form` for Lisp)
- Form trees are ready for direct stencil rendering without structural inference
- The `kind` field of each form matches a stencil name in the target paradigm

**Cross-reference:** See `stencils.md` for complete semantic form schema and paradigm-aware lowering specification.

---

## Stage 6: Rendering

**Purpose:** Templates + substrates → code. Rendering is mechanical iteration over enriched data filtered by the manifest and layer plan.

### Template Search Path

Templates are resolved using a three-level search path, checked in order:

1. **Binding-specific:** `languages/{lang}/templates/{binding}/`
2. **Language-specific:** `languages/{lang}/templates/`
3. **Common:** `languages/common/templates/`

#### Template Search Algorithm

For a template name `N` and generation target `T`, template resolution MUST proceed as follows:

1. **Build search path (priority order):**
   - Path 1: `languages/{T.language}/templates/{T.binding}/`
   - Path 2: `languages/{T.language}/templates/`
   - Path 3: `languages/common/templates/`

2. **Search for template:**
   - For each path `P` in priority order:
     - Let `candidate` = `{P}/{N}`
     - **If** `candidate` exists: return `candidate`

3. **Template not found:**
   - MUST raise `TemplateNotFoundError` with all searched paths listed

**Template search path conflict resolution:** When the same template name exists in multiple search locations, the most-specific wins:
1. **Binding-specific** overrides language and common
2. **Language-specific** overrides common
3. **Common** is the fallback

This is standard override semantics - more specific configuration takes precedence. If a binding needs to customize a template, place it in `languages/{lang}/templates/{binding}/` and it will shadow the language-level template.

**Missing template:** Hard error. If a template is not found in any search path, generation fails immediately with an error listing all paths searched. This catches typos and missing implementations early.

**Common templates:** The `languages/common/templates/` directory contains shared utilities and base templates that are language-agnostic (e.g., license headers, documentation stubs). Language templates may `{% include %}` or `{% extends %}` common templates.

### Inputs

- `EnrichedSpec` from Stage 2 (with `availability` fields added by Stage 3)
- `Manifest` from Stage 3 (summary of availability decisions)
- `GenerationTarget`
- `RuntimeSpec` from Stage 1 (`schema/runtime.yml`)

### Process

```python
def render(spec: EnrichedSpec, manifest: Manifest, target: GenerationTarget) -> list[OutputFile]:
    env = create_jinja_env(target.language, target.binding)

      ctx = {
          "spec": spec.base,
          "runtime": spec.base.runtime,
          "providers": spec.base.providers,
          "native_libraries": spec.base.native_libraries,
          "config": spec.base.lang_config,
        "manifest": manifest,
        "fixtures": spec.fixtures,
        "target": target,
    }

    outputs = []
    if manifest["layers"]["ffi"]:
        outputs += render_ffi(env, ctx)
    if manifest["layers"]["wrapper"]:
        outputs += render_wrapper(env, ctx)
      if manifest["layers"]["array"]:
          outputs += render_array(env, ctx)
      return outputs
  ```

Rendering also emits runtime algorithm implementations from `schema/runtime.yml` using runtime stencils. Runtime Forms are rendered directly (no paradigm-aware lowering).

### Stencil-Based Rendering

When the stencil system is enabled, rendering uses the Doc algebra instead of direct string emission:

1. **Form dispatch:** Each semantic form in the method body is dispatched to a stencil based on `(form.kind, paradigm, target)`
2. **Stencil execution:** Stencils produce Doc elements (Text, Line, Indent, Concat, Group) rather than strings
3. **Pretty-printing:** The Doc tree is converted to text by the pretty-printer, which handles all indentation and line-breaking

**Stencil resolution order:**
1. Target-specific override: `languages/{lang}/bindings/{binding}/overrides/{form}.stencil.j2`
2. Language override: `languages/{lang}/stencils/{form}.stencil.j2`
3. Paradigm default: `paradigms/{paradigm}/stencils/{form}.stencil.j2`

**Doc algebra benefits:**
- Stencils do NOT perform whitespace math
- Indentation bugs are eliminated - the pretty-printer handles all spacing
- Formatting is a post-pass - styles can change without modifying stencils

**Cross-reference:** See `stencils.md` for complete stencil dispatch mechanism and Doc algebra specification.

### Required Template Entry Points

**All languages/bindings must provide:**
- `ffi.j2` (FFI layer)
- `wrapper.j2` (Wrapper layer)
- `render_facts.j2` (Array layer)

**Specializations:**
- For targets with `generation_mode: special`, renderer must use `languages/<lang>/special/<operation>.j2` (or documented override path).
- Manual overrides are copied from `languages/<lang>/manual/` when `generation_mode: manual`.

### Protocol Template Dispatch

Operations with lifecycle semantics (Create/Use/Consume patterns) use protocol-specific templates. The dispatch algorithm uses the derived `protocol_shape` field.

#### Protocol Template Dispatch Algorithm

For an operation `O` with protocol `P` and rendering context `ctx`, dispatch MUST proceed as follows:

1. **Get protocol shape:**
   - Let `shape` = `P.protocol_shape`

2. **Check for query shape (no wrapper needed):**
   - **If** `shape` equals `"query"`: return `null` (falls through to standard wrapper.j2)

3. **Find protocol template:**
   - Let `template_name` = `"protocols/{shape}.j2"`
   - Apply the Template Search Algorithm with `template_name` and `ctx.target`

4. **Render with protocol context:**
   - Render template with:
     - `operation`: the operation being wrapped
     - `protocol`: full protocol definition with derived fields
     - `phases`: protocol phases in order
     - `handles`: handle definitions with thread safety info
     - `needs_global_lock`: true if creation requires global lock
     - Plus all fields from `ctx`

5. **Return** the rendered output

**Protocol shape to template mapping:**
- `"query"` - no wrapper needed (direct FFI call)
- `"raii_type"` - struct/class with constructor, methods, destructor
- `"session_with_children"` - parent handle with nested child handles
- `"global_state"` - module-level functions with global lock

**Template search for protocols:** Follows standard search path (binding → language → common), looking in the `protocols/` subdirectory:
1. `languages/{lang}/templates/{binding}/protocols/{shape}.j2`
2. `languages/{lang}/templates/protocols/{shape}.j2`
3. `languages/common/templates/protocols/{shape}.j2`

**Protocol template context:**

| Field | Type | Description |
|-------|------|-------------|
| `operation` | Operation | The operation being wrapped |
| `protocol` | Protocol | Full protocol definition with derived fields |
| `phases` | list[Phase] | Protocol phases in order |
| `handles` | list[Handle] | Handle definitions with thread safety info |
| `needs_global_lock` | bool | True if creation requires global lock |
| `public_handles` | list[Handle] | Handles exposed in public API |

**RAII template output structure (Rust example):**

Templates access pre-resolved symbols from enrichment. No logic in templates - just data emission:

```jinja2
{# protocols/raii_type.j2 #}
{# variant.resolved_phase_symbols contains pre-resolved FFI symbols #}
{% for handle in protocol.public_handles %}
pub struct {{ handle.name | pascal_case }} {
    handle: {{ handle.c_type }},
}

impl {{ handle.name | pascal_case }} {
    {% for phase in protocol.phases if phase.api == 'public' %}
    {% if phase.type == 'Create' %}
    pub fn new({{ variant.wrapper_signature.params | map(attribute='name') | join(', ') }}) -> Result<Self, Error> {
        {% if needs_global_lock %}
        let _guard = PLANNING_LOCK.lock();
        {% endif %}
        let handle = unsafe { {{ variant.resolved_phase_symbols.create }}(...) };
        {% if phase.failure_mode == 'null_handle' %}
        if handle.is_null() {
            return Err(Error::PlanCreationFailed);
        }
        {% endif %}
        Ok(Self { handle })
    }
    {% elif phase.type == 'Use' %}
    pub fn {{ phase.name }}(&self, ...) {
        unsafe { {{ variant.resolved_phase_symbols[phase.name] }}(...) }
    }
    {% endif %}
    {% endfor %}
}

impl Drop for {{ handle.name | pascal_case }} {
    fn drop(&mut self) {
        unsafe { {{ variant.resolved_phase_symbols.destroy }}(self.handle) }
    }
}
{% endfor %}
```

**Phase-to-FFI symbol resolution:**

Operations using protocols define `phase_bindings` to map phase names to FFI symbols per dtype:

```yaml
# From annotations/fft.yml
fft_1d:
  protocol: fftw_plan_execute
  phase_bindings:
    create:
      symbols:
        c128: fftw_plan_dft_1d
        c64: fftwf_plan_dft_1d
    execute:
      symbols:
        c128: fftw_execute_dft
        c64: fftwf_execute_dft
    destroy:
      symbols:
        c128: fftw_destroy_plan
        c64: fftwf_destroy_plan
```

**Symbol resolution happens during enrichment, not rendering.** Stage 2 derives `resolved_phase_symbols` for each variant:

```python
@registry.register("resolved_phase_symbols", Scope.VARIANT,
    inputs={
        "dtype": "dtype",
        "phase_bindings": "@parent.phase_bindings",
    },
    doc="Resolve phase_bindings to concrete symbols for this variant's dtype")
def derive_resolved_phase_symbols(dtype: str, phase_bindings: dict | None) -> dict | None:
    """Resolve phase bindings to concrete FFI symbols for this dtype.

    Returns dict mapping phase name → symbol, or None if no protocol.
    Templates receive pre-resolved symbols, no lookup needed.
    """
    if phase_bindings is None:
        return None

    resolved = {}
    for phase_name, binding in phase_bindings.items():
        symbols = binding.get("symbols", {})
        symbol = symbols.get(dtype)
        if symbol is None:
            raise DerivationError(
                f"No symbol for phase '{phase_name}' with dtype '{dtype}'"
            )
        resolved[phase_name] = symbol
    return resolved
```

After enrichment, the variant contains:

```yaml
# Enriched variant (not in YAML, computed)
fftw_plan_dft_1d:
  dtype: c128
  resolved_phase_symbols:
    create: fftw_plan_dft_1d
    execute: fftw_execute_dft
    destroy: fftw_destroy_plan
```

Templates then simply emit the pre-resolved symbols:

```jinja2
{# No logic - just data access #}
{% set create_symbol = variant.resolved_phase_symbols.create %}
let handle = unsafe { {{ create_symbol }}(...) };
```

**Template context (minimum contract):**
- `spec.operations`, `spec.methods`, `spec.protocols` include derived fields in-place
- `runtime` exposes algorithms from `schema/runtime.yml`
- Each `variant` and `method` has an `availability` field (see Stage 3)
- `providers` contains resolved Provider definitions
- `native_libraries` contains resolved NativeLibrary definitions
- `config` is the language config (see `substrates.md` for schema)
- `manifest` is the availability manifest (summary for quick lookups)
- `fixtures` contains evaluated fixtures
- `target` exposes `language`, `binding`, `package_spec`, `platform`, and `layers`

**Template determinism:**
- No randomness or time-based values
- No network or file system I/O during rendering (except writing outputs)

### Invariants After Rendering

- Code is generated only when `manifest` marks an item available and the layer plan enables the layer.
- Missing template entry points cause fail-fast errors.
- Template search path resolution is deterministic (bindings → language → common).
- Generated outputs are byte-stable for identical inputs.

---

## Full Pipeline Execution

```python
def generate(target: GenerationTarget) -> list[OutputFile]:
    # Stage 1: Loading
    loaded = load_all(target)

    # Stage 2: Enrichment
    enriched = enrich(loaded)

    # Stage 3: Availability (includes Stage 4: Re-Enrichment internally)
    manifest = compute_availability(enriched, target)

    # Stage 5: Form Lowering (inside compute_availability)
    # Stage 6: Rendering
    outputs = render(enriched, manifest, target)

    return outputs
```

---

## Pipeline Invariants (Global)

These must hold across the entire pipeline:

1. **Determinism:** Same inputs → same outputs. No random or time-dependent behavior.

2. **Idempotence:** Running twice produces identical results.

3. **Isolation:** Generating for one target doesn't affect another.

4. **Traceability:** Every generated line can be traced to a spec + template.

---

## Error Handling

| Stage | Error Type | Behavior |
|-------|------------|----------|
| Loading | Missing file | Fail with clear message |
| Loading | Invalid YAML | Fail with parse error |
| Enrichment | Missing dependency | Fail-fast with `DerivationError` |
| Availability | Missing provider availability entry / mode mismatch | Fail-fast with `AvailabilityError` |
| Rendering | Template error | Fail with template trace |

---

## LAPACK-Specific Conventions

### Info Code Error Handling

LAPACK functions return error status via an `info` code (annotated as `return_type: lapack_int`). Generated wrappers MUST interpret this:

| Info Value | Meaning | Wrapper Behavior |
|------------|---------|------------------|
| `0` | Success | Return result |
| `< 0` | Invalid parameter | Raise `ValueError` with param number |
| `> 0` | Computation failure | Raise domain-specific error (e.g., `LinAlgError`) |

**Convention:** When `return_type: lapack_int`, templates MUST generate error checking code:

```python
# Python template pattern
info = LAPACKE_sgesvd(...)
if info < 0:
    raise ValueError(f"Parameter {-info} had an illegal value")
if info > 0:
    raise LinAlgError(f"SVD did not converge, info={info}")
```

```rust
// Rust template pattern
let info = unsafe { LAPACKE_sgesvd(...) };
if info < 0 {
    return Err(LapackError::InvalidParameter(-info as usize));
}
if info > 0 {
    return Err(LapackError::ComputationFailed(info));
}
```

### Workspace Handling

LAPACK uses two interface styles for workspace management:

1. **High-level LAPACKE** (`LAPACKE_<name>`): Auto-allocates workspace internally using `lwork=-1` query. This is the default for polyarray annotations.

2. **Expert/Work interface** (`LAPACKE_<name>_work`): Caller manages workspace. Use when fine-grained control is needed.

**Convention:** Polyarray annotations use high-level LAPACKE by default. The `c_name` field indicates which interface is used (e.g., `LAPACKE_sgesvd` vs `LAPACKE_sgesvd_work`).

---

## Extensibility Points

### Adding a New Operation

1. Add to `annotations/*.yml` (Loading stage gets it)
   - State all primitives, including `pattern`, `level` (null for LAPACK), `matrix_shape`, and param roles.
   - Benchmark configuration is DERIVED from `pattern` metadata—do not state `bench_shape` as a primitive.
   - For LAPACK operations: set `module: lapack` and `level: null`.
2. Add Array method to `spec/array.yml` with `operation`, `preconditions`, `params`, `result`, and optional `array_method_pattern`.
3. Do **not** touch code maps. Enrichment derives everything from stated fields; templates render from derived data.
4. Templates iterate over operations (Rendering includes it)

### Adding a New Language

1. Create `languages/<lang>/config.yml`
2. Create templates
3. Pipeline works automatically

### Adding a New Provider

1. Add entry to `packaging/providers.yml` with modules and native_deps
2. Create `packaging/native/<library>.yml` for any new NativeLibraries
3. Set availability in the Provider
4. Pipeline works automatically

### Adding a New Binding

1. Create `bindings/<binding>/` templates
2. Define `call_style` in language config
3. Pipeline uses binding templates

---

## Cross-References

- **Field definitions:** See `annotation-fields.md` for primitives vs derived, including METHOD scope and the `supported` derived field
- **Derivation mechanism:** See `derivation-registry.md` for DAG execution, `@resolved.` prefix
- **Entity model:** See `entities.md` for GenerationTarget definition, Platform hardware constraints, and Binding capabilities
- **Fact type catalog:** See `facts.md` for precondition types, result kinds, rendering patterns
- **Debug tooling:** See `debug-tooling.md` for the `polyarray validate --verbose` command that reports availability
- **Composition model:** See `composition.md`
- **Substrate mappings:** See `substrates.md`
