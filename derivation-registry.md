# Derivation Registry

**Status:** Normative
**Version:** 0.9-candidate

This document defines the **mechanism** for computing derived fields - the registry API, JMESPath-based queries, and scope model.

For the **canonical list** of fields (primitives, derived, their dependencies), see `annotation-fields.md`.

---

## Purpose

The Derivation Registry:
1. Holds all derivation functions
2. Resolves dependencies via topological sort
3. Executes derivations in correct order
4. Uses JMESPath for structured data queries
5. Provides traceability ("why does this field have this value?")
6. Validates queries against the canonical IR schema (fail-fast; no "skip with warning")

Without a registry, derivations scatter through codegen - some in `enrich_spec()`, some inline in templates, some in hardcoded maps. The registry centralizes them.

### Registry Architecture

The derivation registry is a **module-level singleton** populated via decorators at import time:

```python
# polyarray/derivations/registry.py
from polyarray.derivations.core import DerivationRegistry

# Global singleton - populated by @register decorators
registry = DerivationRegistry()

# Decorator for registration
def register(name: str, scope: Scope, **kwargs):
    def decorator(fn):
        registry.add(Derivation(name=name, scope=scope, compute=fn, **kwargs))
        return fn
    return decorator
```

```python
# polyarray/derivations/operation.py
from polyarray.derivations.registry import register, Scope

@register("tier", Scope.OPERATION,
    inputs={"level": "level", "module": "module"},
    doc="Derive tier from BLAS level and module")
def derive_tier(level: int | None, module: str | None) -> str:
    if level is None:
        # Non-BLAS operations: use module to distinguish
        if module == "fft":
            return "fft"
        return "lapack"  # LAPACK or unspecified module
    if level == 1: return "vector"
    if level in (2, 3): return "matrix"
    raise DerivationError(f"Unknown level: {level}")
```

**Rationale:** Singleton pattern is standard for registries (pytest fixtures, Flask routes). Derivations are static metadata - they don't change at runtime. Decorator-based registration is explicit and debuggable.

**Import order:** The main entry point imports all derivation modules, ensuring the registry is fully populated before enrichment begins:

```python
# polyarray/derivations/__init__.py
from .registry import registry
from . import protocol    # Registers PROTOCOL derivations
from . import operation   # Registers OPERATION derivations
from . import variant     # Registers VARIANT derivations
from . import method      # Registers METHOD derivations
```

---

## Core Concepts

### Derivation

A **Derivation** is a pure function that computes a field from queried inputs.

```python
@dataclass
class Derivation:
    name: str                      # Output field name
    scope: Scope                   # Where this runs
    inputs: dict[str, str]         # {arg_name: jmespath_query}
    depends_on: tuple[str, ...] = ()  # Explicit same-scope dependencies (optional but recommended)
    compute: Callable[..., Any]    # Pure function
    doc: str                       # What this derivation does
    phase: DerivationPhase = DerivationPhase.CORE  # When this runs (CORE or POST_AVAILABILITY)
```

**Invariants:**
- `compute` is pure (no side effects, no I/O)
- `compute` receives exactly the args named in `inputs` keys
- Output type is deterministic from input types
- `depends_on` declares explicit same-scope dependencies that the registry MUST honor in addition to any dependencies discoverable from input queries

### Scope

Derivations run at specific scope levels:

class Scope(Enum):
    DTYPE = "dtype"              # Once per dtype (per target)
    PROTOCOL = "protocol"        # Once per protocol
    OPERATION = "operation"      # Once per operation
    VARIANT = "variant"          # Once per variant
    METHOD = "method"            # Once per Array method

class DerivationPhase(Enum):
    CORE = "core"                      # Stage 2: Enrichment
    POST_AVAILABILITY = "post_avail"   # Stage 4: Re-Enrichment
    FORM_LOWERING = "form_lowering"    # Stage 4.5: Form Lowering

**Scope execution order:**

```
DTYPE → PROTOCOL → OPERATION → VARIANT → METHOD
```

**Why DTYPE comes first:** Language-specific type mappings are target-dependent. DTYPE enrichment runs once per (Language, Binding, Platform) tuple and computes all derived fields before OPERATION/VARIANT/METHOD enrichment needs them. This enables variants and methods to query dtype properties via `@dtype.<field>` without hardcoding type mappings in templates.

**Key differences:**
- **DTYPE:** Enriched per target (language/binding/platform). Accessed via `@dtype.` from VARIANT and METHOD scopes. No parent entity.
- **VARIANT:** Has a **structural parent** (OPERATION contains VARIANTs) → uses `@parent.`. References DType via `variant.dtype` field → uses `@dtype.`.
- **METHOD:** Has a **reference** to an operation (method.operation = "dot") → uses `@resolved.`. May reference DType for result dtype → uses `@dtype.`.

**Note:** The PARAM scope is active and usable for parameter-level derivations. It provides access to individual parameter data (name, role, dtype, etc.) and can reference parent variant context via `@parent.`. HANDLE and PHASE scopes are reserved for future use. Data from these entities is currently accessed via JMESPath queries from their parent scope (e.g., `params[*].role` from VARIANT scope).

### DType Primitives

DType primitives are declared in `_resources/dtypes/core.yml` and loaded during the initial loading phase (Stage 1). **This is an exception to the general primitive location policy** - while operation primitives live in `annotations/*.yml`, dtype primitives have their own dedicated location because:

1. **DTypes are a fundamental schema-level concept** - they define the type system for the entire metacompiler
2. **DTypes are referenced by all domains** - operations, methods, and protocols all reference dtypes
3. **DTypes require per-target enrichment** - unlike operations, each dtype gets ~25 language-specific derived fields

**Dtype overlays vs derivations:** There are two complementary mechanisms for dtype-specific data:

1. **YAML overlays** provide language-specific **type names** - arbitrary strings that differ per language:
   - Loaded from `_resources/dtypes/languages/{lang}.yml` (e.g., `rust.yml`, `python.yml`, `go.yml`)
   - Examples: `rust_type: "f32"`, `go_type: "float32"`, `python_ctype: "c_float"`
   - These are facts stated in YAML because they are arbitrary language-specific strings

2. **Derivations** compute **properties** from core dtype facts:
   - Examples: `is_complex` (from groups), `storage_variant` (computed), `blas_prefix` (computed)
   - These are derived because they can be computed from primitive fields like `size`, `alignment`, `groups`

Both mechanisms are correct - they serve different purposes. Overlays handle arbitrary language conventions; derivations compute logical properties.

**Primitive fields declared in `_resources/dtypes/core.yml`:**
- `name` - Canonical dtype name (bool, i8-i64, u8-u64, f32, f64, c64, c128)
- `size` - Size in bytes
- `alignment` - Memory alignment requirement
- `groups` - Group memberships (float, integer, real, ordered, etc.)

**Overlay fields declared in `_resources/dtypes/languages/{lang}.yml`:**
- Language-specific type names (rust_type, go_type, python_ctype, etc.)
- These vary per language and cannot be computed - they must be stated

**Derived fields computed by DTYPE-scope derivations:**
- Computed properties like `is_complex`, `storage_variant`, `blas_prefix`
- These are calculated from primitive fields during enrichment

### IR Shape Definition

The Intermediate Representation (IR) is the dict-of-dicts structure used throughout enrichment and rendering. This is the **canonical serialization format** - the `entities.md` document describes a higher-level conceptual model, not the IR shape.

**Canonical source:** The machine-readable field definitions live in `schema/types.yml` under the `entities:` section. That file defines which fields are primitive vs derived for each entity type. The shapes below are a human-readable summary; `schema/types.yml` is authoritative.

#### Overall Structure

```python
IR = {
    "dtypes": dict[str, DType],              # Keyed by canonical dtype name (f32, f64, c64, c128, etc.)
    "operations": dict[str, Operation],      # Keyed by operation name
    "protocols": dict[str, Protocol],        # Keyed by protocol name
    "methods": dict[str, Method],            # Keyed by method name
    "backend": Backend,                      # Single backend config
    "lang_config": LangConfig,               # Single language config
}
```

#### Entity Shapes

All entities are plain `dict` objects loaded from YAML. No dataclasses or custom objects.

```python
# Entity is always a dict
entity: dict[str, Any]

# Children are dict-of-dicts (keyed by name) or list-of-dicts
entity["variants"]: dict[str, dict]  # Keyed: variants["sdot"] = {...}
entity["params"]: dict[str, dict]    # Keyed: params["x"] = {...}
entity["phases"]: list[dict]          # Ordered: phases[0] = {...}
entity["handles"]: list[dict]         # Ordered: handles[0] = {...}
```

This simplifies JMESPath queries - no `getattr` complexity.

**Reference normalization (mandatory prerequisite phase):** Named references (`method.operation`, `operation.protocol`) are resolved during loading, BEFORE the derivation phase begins. This is NOT a derivation - it's part of IR normalization. Enrichment fails fast if a reference cannot be resolved; derivations never receive dangling pointers or string references. See "Reference Resolution Depth" section below for the complete resolution contract.

#### DType Shape

```python
DType = {
    # Primitive fields (from schema/types.yml):
    "name": str,                             # Canonical name: "f32", "f64", "c64", "c128", etc.
    "size": int,                             # Size in bytes (4, 8, 16)
    "alignment": int,                        # Memory alignment requirement
    "groups": list[str],                     # Group memberships: ["float", "real", "ordered", "numeric"]

    # Derived fields (added by DTYPE-scope enrichment):
    # Language-specific type mappings (present only when @target.language matches):
    "rust_type": str,                        # when target.language == "rust"
    "rust_vec_type": str,                    # when target.language == "rust"
    "rust_ptr_type": str,                    # when target.language == "rust"
    "rust_mut_ptr_type": str,                # when target.language == "rust"
    "storage_variant": str,                  # when target.language == "rust"

    "python_numpy": str,                     # when target.language == "python"
    "python_ctype": str,                     # when target.language == "python"
    "python_cffi": str,                      # when target.language == "python"
    "python_struct_format": str,             # when target.language == "python"

    "go_type": str,                          # when target.language == "go"
    "go_cgo_type": str,                      # when target.language == "go"

    "c_type": str,                           # when target.language in ["c", "zig"] or any language using C types
    "zig_type": str,                         # when target.language == "zig"

    # Boolean properties (derived)
    "is_complex": bool,                      # dtype in (c64, c128)
    "is_float": bool,                        # dtype in (f32, f64)
    "is_integer": bool,                      # dtype in integer group
    "is_bool": bool,                         # dtype == bool
    "is_signed": bool,                       # dtype in signed_int group
    "is_unsigned": bool,                     # dtype in unsigned_int group
    "is_ordered": bool,                      # dtype in ordered group
    "is_numeric": bool,                      # dtype in numeric group
    "is_real": bool,                         # dtype in real group
    "blas_supported": bool,                  # dtype in (f32, f64, c64, c128)

    # Identity values for reductions (derived, language-specific)
    "dtype_min": str | None,                 # Minimum representable value expression (null for complex dtypes)
    "dtype_max": str | None,                 # Maximum representable value expression (null for complex dtypes)
    "zero_literal": str,                     # Language-specific zero literal
    "one_literal": str,                      # Language-specific one literal
}
```

**DType enrichment contract:**

1. **Timing:** DTYPE enrichment runs **first**, before any other scope, once per generation target.
2. **Materialization:** All 12 canonical dtypes (bool, i8-i64, u8-u64, f32, f64, c64, c128) are materialized as DType entities during loading. Each is enriched with ~25 derived fields based on the (Language, Binding, Platform) tuple.
3. **Access pattern:** VARIANT and METHOD scopes access dtype properties via `@dtype.<field>` queries. The `@dtype.` prefix resolves to the DType entity referenced by `variant.dtype` or the result dtype.
4. **No self-reference:** DTYPE scope does NOT support `@dtype.` prefix - dtypes cannot query themselves. This prevents circular dependencies.

**Example:** A VARIANT with `dtype: f32` can query `@dtype.rust_type` → `"f32"`, `@dtype.is_complex` → `false`, `@dtype.storage_variant` → `"F32"`.

#### Operation Shape

```python
Operation = {
    "name": str,                             # "dot", "gemm"
    "level": int,                            # BLAS level (1, 2, 3)
    "pattern": str,                          # "reduction", "transform", "matrix_matrix"
    "protocol": Protocol | None,             # Resolved protocol object (resolved during loading, before derivation)
    "phase_bindings": dict | None,           # Protocol phase symbol bindings
    "variants": dict[str, Variant],          # Keyed by variant name
    # Derived fields (added by enrichment):
    "tier": str,                             # "vector", "matrix", "lapack", "fft"
    "test_meta": dict,                       # Aggregated test metadata
}
```

#### Variant Shape

```python
Variant = {
    "name": str,                             # "cblas_sdot"
    "c_name": str,                           # C symbol name
    "dtype": str,                            # "f32", "f64", "c64", "c128"
    "return_type": str,                      # "float", "void", etc.
    "params": dict[str, Param],              # Keyed by parameter name
    "layout": dict | None,                   # Optional layout overrides
    # Derived fields (added by enrichment):
    "supported": bool,                       # Can standard templates handle this?
    "needs_output_scalar_wrapper": bool,     # Complex-return-via-pointer pattern
    "is_complex": bool,                      # Whether dtype is complex
    "is_real": bool,                         # Whether dtype is real
    "test_shape": str,                       # "scalar_reduction", etc.
    "param_groups": dict[str, list[str]],    # Parameters grouped by role
    "cblas_args": list[dict],                # Ordered FFI arguments
    "wrapper_signature": dict,               # Simplified wrapper signature
    "layout_support": str,                   # "any" (Level 2/3) or "vector" (Level 1)
    "contiguity_requirement": str,           # "major_dimension" (Level 2/3) or "none" (Level 1)
    "needs_layout_parameter": bool,          # True if CBLAS_ORDER should be in cblas_args
    "layout_requirement": str | None,        # "c_contiguous", "any", or null
    "layout_arrays": list[str],              # Params needing layout checks
    "layout_policy": str,                    # "strict", "copy_on_demand", "auto"
    "needs_copy_support": bool,              # True when copy logic is needed
    "resolved_options": dict,                # Resolved option params mapping
    "resolved_phase_symbols": dict | None,   # Protocol phase symbols per dtype
}
```

#### Protocol Shape

```python
Protocol = {
    "name": str,                             # "openblas_threading"
    "handles": list[Handle],                 # Ordered handle definitions
    "phases": list[Phase],                   # Ordered lifecycle phases
    "thread_config": dict | None,            # Thread safety config for MutateGlobal
    # Derived fields (added by enrichment):
    "protocol_shape": str,                   # "query", "global_state", "raii_type", etc.
    "needs_raii": bool,                      # Requires RAII wrapper
    "needs_destroy_checked": bool,           # Has fallible consume
    "needs_wrapper_lock": bool,              # Wrapper needs mutex for lifecycle state
    "needs_global_lock": bool,               # Requires process-wide global lock
    "is_unsafe_fn": bool,                    # Should be marked unsafe (Rust/Zig)
    "has_internal_handles": bool,            # Has internal (hidden) handles
    "public_handles": list[Handle],          # Public API handles
    "error_modes": list[str],                # Failure modes
}
```

#### Method Shape

```python
Method = {
    "name": str,                             # "dot", "solve"
    "operation": str | None,                 # Reference to operation name
    "array_method_pattern": str | None,      # Rendering pattern for method invocation style
    "preconditions": list[dict],             # Declared preconditions
    "params": list[dict],                    # Method parameters
    "result": dict,                          # Return specification
    # Internal (added during normalization):
    "_resolved_operation": Operation | None, # Pre-resolved operation reference
    "availability": dict,                    # Availability data (Stage 3)
    # Derived fields (added by enrichment):
    "preconditions_facts": list[dict],       # Renderable precondition facts
    "method_params": list[dict],             # Parameter facts
    "result_facts": dict,                    # Result facts
    "result_shape_facts": dict,              # Result shape facts
    "blas_op": dict | None,                  # BLAS variant mapping
    "call_pattern": dict,                    # How Array calls BLAS layer
    "effective_call_pattern": dict,          # Availability-aware call pattern
}
```

#### Handle Shape

```python
Handle = {
    "name": str,                             # "context", "stream"
    "visibility": str,                       # "public" | "internal"
    "parent": str | None,                    # Reference to parent handle name
    "thread_safety": dict,                   # Thread safety specification
    # Internal (added during normalization):
    "_resolved_parent": Handle | None,       # Pre-resolved parent handle
}
```

#### Phase Shape

```python
Phase = {
    "type": str,                             # "Create" | "Use" | "Consume" | "MutateGlobal"
    "handles": list[str],                    # Handle names required for this phase
    "may_fail": bool | None,                 # Whether phase can fail
    "failure_mode": str | None,              # How failure is communicated
    "ignore_errors": bool | None,            # Whether errors should be ignored
    # Internal (added during normalization):
    "_resolved_handles": list[Handle],       # Pre-resolved handle objects
}
```

#### Parameter Shape

```python
Param = {
    "name": str,                             # "x", "incx", "n"
    "type": str,                             # C type: "float*", "int"
    "role": str,                             # "input_array", "stride", "dimension"
    "for": str | None,                       # Which array this relates to
}
```

#### Key Design Decisions

1. **Keyed by name:** Operations, variants, params are dicts keyed by name. This enables efficient lookup and JMESPath queries like `variants.sdot` or `params.x`.

2. **Lists for ordered items:** Phases and handles are lists because order matters for lifecycle semantics.

3. **Flat structure:** No nested custom classes. Everything is `dict` or `list` of `dict`.

4. **Derived fields in-place:** Enrichment adds derived fields directly to entity dicts rather than creating wrapper objects.

### Reference Resolution Depth

**Resolution happens during IR normalization in Stage 1 (Loading), before any derivations run.** This section defines exactly which entity references are resolved into full object structures (enabling deep traversal in derivations) versus remaining as string identifiers.

#### Resolution Contract

The following named references are **resolved to full objects** during IR normalization:

| Reference Type | Source Field (YAML) | Resolved Field (Runtime) | Accessible From | Resolution Timing |
|---------------|---------------------|--------------------------|-----------------|-------------------|
| Method → Operation | `method.operation` (string) | `method._resolved_operation` (Operation object) | METHOD derivations via `@resolved.operation` | Loading (prerequisite phase) |
| Operation → Protocol | `operation.protocol` (string) | `operation.protocol` (Protocol object, in-place replacement) | OPERATION derivations via `protocol`; METHOD derivations via `@resolved.operation.protocol` | Loading (prerequisite phase, before derivation) |
| Handle → Parent Handle | `handle.parent` (string) | `handle._resolved_parent` (Handle object) | PROTOCOL derivations via traversal of `handles[*]._resolved_parent` | Loading (prerequisite phase) |
| Phase → Handles | `phase.handles` (list of strings) | `phase._resolved_handles` (list of Handle objects) | PROTOCOL derivations via `phases[*]._resolved_handles` | Loading (prerequisite phase) |

The following fields **remain as strings** (enum values or literals, not references):

| Field | Type | Reason |
|-------|------|--------|
| `variant.dtype` | String (enum value) | Not a reference; one of {"f32", "f64", "c64", "c128"} |
| `operation.pattern` | String (enum value) | Not a reference; one of {"reduction", "transform", "matrix_matrix", ...} |
| `handle.visibility` | String (enum value) | Not a reference; one of {"public", "internal"} |
| `param.role` | String (enum value) | Not a reference; one of {"input_array", "stride", ...} |
| `param.for` | String (identifier) | References a parameter name within same variant (not resolved to object) |

#### Deep Traversal Guarantee

**Derivations can traverse resolved references to access nested fields.** The registry guarantees that:

1. **All references are resolved during loading (prerequisite phase)** - Reference resolution is NOT a derivation; it runs BEFORE the derivation phase begins
2. **No derivation will encounter a string reference** - By the time any derivation executes, `operation.protocol` is always a Protocol object (or null), never a string
3. **Nested access is valid** - Queries like `@resolved.operation.protocol.protocol_shape` work because both `operation` and `protocol` are resolved objects
4. **Resolution is transitive** - If A references B and B references C, derivations at A can access C via `@resolved.b.c`

**Examples of valid deep traversal:**

```python
# METHOD scope - access operation's protocol
inputs={
    "protocol_shape": "@resolved.operation.protocol.protocol_shape",
    "needs_raii": "@resolved.operation.protocol.needs_raii",
}

# METHOD scope - access operation's parent fields and nested data
inputs={
    "tier": "@resolved.operation.tier",              # Operation derived field
    "pattern": "@resolved.operation.pattern",        # Operation primitive field
    "variants": "@resolved.operation.variants",      # Entire variants dict
    "f32_variant": "@resolved.operation.variants.sdot",  # Specific variant
}

# OPERATION scope - access protocol fields directly (protocol is already resolved)
inputs={
    "public_handles": "protocol.handles[?visibility == 'public']",  # protocol is always the resolved object
    "handle_names": "protocol.handles[*].name",
    "protocol_shape": "protocol.protocol_shape",  # Can access protocol's derived fields too
}

# PROTOCOL scope - traverse parent-child handle relationships
inputs={
    "child_handles": "handles[?parent]",                    # Handles with parent field
    "parent_names": "handles[?parent]._resolved_parent.name",  # Access parent's name
}
```

#### Reference Resolution Algorithm

Reference resolution transforms named string references into resolved object pointers. The algorithm MUST collect all errors before failing, rather than stopping at the first unresolved reference.

For a spec `S`, the resolver MUST perform the following steps in order:

1. **Initialize** an empty error list `E`

2. **Resolve method.operation references:**
   - For each method `M` in `S.methods`:
     - Let `op_name = M.operation`
     - **If** `op_name` is non-null:
       - Set `M._resolved_operation = S.operations[op_name]`
       - **If** `M._resolved_operation` is null: append error to `E`
     - **Else**: Set `M._resolved_operation = null`

3. **Resolve operation.protocol references (in-place replacement):**
   - For each operation `O` in `S.operations`:
     - Let `proto_name = O.protocol`
     - **If** `proto_name` is a string:
       - Let `resolved = S.protocols[proto_name]`
       - **If** `resolved` is null: append error to `E`
       - **Else**: Set `O.protocol = resolved` (in-place replacement)
     - (If `proto_name` is null, `O.protocol` remains null)

4. **Resolve handle.parent references (within each protocol):**
   - For each protocol `P` in `S.protocols`:
     - Build lookup `handles_by_name` from `P.handles`
     - For each handle `H` in `P.handles`:
       - Let `parent_name = H.parent`
       - **If** `parent_name` is non-null:
         - Set `H._resolved_parent = handles_by_name[parent_name]`
         - **If** `H._resolved_parent` is null: append error to `E`

5. **Resolve phase.handles references (within each protocol):**
   - For each protocol `P` in `S.protocols`:
     - Build lookup `handles_by_name` from `P.handles`
     - For each phase `Ph` in `P.phases`:
       - Initialize `Ph._resolved_handles = []`
       - For each `name` in `Ph.handles`:
         - Let `h = handles_by_name[name]`
         - **If** `h` is null: append error to `E`
         - **Else**: append `h` to `Ph._resolved_handles`

6. **If** `E` is non-empty:
   - MUST raise `LoadError` with all accumulated errors
   - Error message MUST include count and list of all failures

7. **Return** the modified spec `S`

**Invariants:**

- After resolution, `operation.protocol` is NEVER a string - it is either a Protocol object or null
- Resolution runs ONCE after YAML parsing and BEFORE any enrichment
- Derivations receive fully-resolved IR and never encounter string references

**Rationale:** Aggregate errors provide better UX. Users see all problems at once rather than fix-one-rerun cycles.

**Critical timing guarantee:** Reference resolution is a **PREREQUISITE PHASE** that runs during loading, BEFORE the derivation phase begins. This means:

1. Protocol resolution is NOT a derivation - it's part of IR normalization
2. By the time any derivation executes, `operation.protocol` is always a Protocol object (or null)
3. Derivations never encounter string references - they work with fully resolved object graphs
4. The pattern `operation.protocol.protocol_shape` is always valid (if protocol is non-null)

#### Optional vs Required References

Some references are **optional** (may be `None` legitimately):

| Reference | Optional? | Semantics |
|-----------|-----------|-----------|
| `method.operation` | Yes | Methods without BLAS backing (e.g., `shape()`, `copy()`) have `operation: null` |
| `operation.protocol` | Yes | Operations may not require protocol support (e.g., simple BLAS-1 functions) |
| `handle.parent` | Yes | Top-level handles have no parent |

**When a reference is `null` in YAML, the resolved field is also `null`:**

```python
# method.operation is null
method["_resolved_operation"] = None

# Derivation must handle None
@registry.register("blas_op", Scope.METHOD,
    inputs={"operation": "@resolved.operation"})
def derive_blas_op(operation: dict | None) -> dict | None:
    if operation is None:
        return None  # Valid: method has no BLAS backing
    return {"name": operation["name"], ...}
```

#### Implementation Note

Reference resolution is implemented during the loading stage (see `pipeline.md`) following the Reference Resolution Algorithm defined above. The algorithm runs **once** after YAML parsing and **before** any enrichment. Derivations receive fully-resolved IR.

### Enrichment Order

Scopes are enriched in a fixed order:

```
DTYPE → PROTOCOL → OPERATION → VARIANT → METHOD
```

This ordering is explicit, not derived from cross-scope dependencies:
- A VARIANT derivation can reference `@parent.tier` because OPERATION enrichment runs first
- A VARIANT derivation can reference `@dtype.is_complex` because DTYPE enrichment runs first
- A METHOD derivation can reference `@resolved.operation.tier` because OPERATION enrichment runs first
- A METHOD derivation can reference `@dtype.rust_type` because DTYPE enrichment runs first

**DTYPE enrichment timing:** DTYPE scope runs **once per generation target** before any other scopes. All 12 canonical dtypes (bool, i8-i64, u8-u64, f32, f64, c64, c128) are enriched with language-specific derived fields (rust_type, python_numpy, go_type, etc.) based on the target's (Language, Binding, Platform) tuple. These enriched dtype entities are then accessible to all subsequent scopes via `@dtype.` queries

**Reference resolution:** Before METHOD enrichment, references are resolved during IR normalization (loading stage). See `pipeline.md` for details.

### Scope Ordering Invariants

The fixed execution order creates **query restrictions** that derivations MUST obey. These restrictions are enforced at three levels: documentation (this section), registration-time validation, and runtime assertions.

#### Query Restrictions by Scope

| Scope | MAY Query | MUST NOT Query |
|-------|-----------|----------------|
| DTYPE | Own primitives, own derived (with depends_on), `@target.*` | `@parent.*`, `@resolved.*`, `@dtype.*`, child scopes |
| PROTOCOL | Own primitives, own derived (with depends_on), `@target.*` | `@parent.*`, `@resolved.*`, `@dtype.*`, child scopes |
| OPERATION | Own primitives, own derived (with depends_on), `@target.*` | `@parent.*`, `@resolved.*`, `@dtype.*`, child scopes |
| VARIANT | Own primitives, own derived, `@parent.*` (OPERATION), `@dtype.*`, `@target.*` | `@resolved.*`, child scopes |
| METHOD | Own primitives, own derived, `@resolved.*` (OPERATION), `@dtype.*`, `@target.*` | `@parent.*`, child scopes |

**Rationale:**
- `@dtype.` valid for VARIANT and METHOD because they reference dtypes (via `variant.dtype` or result dtypes). NOT valid for DTYPE scope itself (no self-reference) or scopes that run before DTYPE enrichment completes.
- `@parent.` only valid for VARIANT because only VARIANT has a structural parent (OPERATION contains VARIANTs)
- `@resolved.` only valid for METHOD because only METHOD has reference resolution (method.operation → Operation)
- `@target.` is global context (language, backend, platform), always available
- No scope can query "child" or "sibling" entities - derivations see one entity at a time

#### Valid Prefix Table

This table defines which JMESPath prefixes are legal for each scope:

```python
VALID_PREFIXES_BY_SCOPE = {
    Scope.DTYPE:     {"@target.", "@annotation."},
    Scope.PROTOCOL:  {"@target.", "@annotation."},
    Scope.OPERATION: {"@target.", "@annotation."},
    Scope.VARIANT:   {"@target.", "@parent.", "@dtype.", "@annotation."},
    Scope.METHOD:    {"@target.", "@resolved.", "@dtype.", "@annotation."},
    Scope.PARAM:     {"@target.", "@parent.", "@annotation."},
}
```

Any derivation using a prefix not in its scope's set is **invalid** and MUST be rejected at registration time.

#### Registration-Time Validation

When a derivation is registered, the registry MUST validate that all input queries use only valid prefixes for the derivation's scope. See "Query Validation at Registration" section in the Registry Class documentation for the full algorithm.

**Error example:**
```
RegistrationError: Derivation 'bad_derivation' (protocol scope) uses invalid prefix '@parent.'.
Valid prefixes for protocol: {'@target.'}. Query was: '@parent.tier'
```

#### Runtime Assertions

Even after registration validation, the query resolver SHOULD assert prefix validity at runtime as defense-in-depth. This catches bugs where registration validation is bypassed or the scope context is incorrect.

For each prefix, the runtime resolver SHOULD assert:

| Prefix | Runtime Assertion |
|--------|-------------------|
| `@parent.` | scope MUST be VARIANT |
| `@resolved.` | scope MUST be METHOD |
| `@dtype.` | scope MUST be VARIANT or METHOD |
| `@annotation.` | (no restriction - always valid) |
| `@target.` | (no restriction - always valid) |

**Assertion failure indicates a bug in the registry itself**, not a user error. If registration validation works correctly, these assertions SHOULD never fire.

#### Why Three Layers?

| Layer | Catches | When | Cost |
|-------|---------|------|------|
| Documentation | Developer mistakes before coding | Design time | Zero |
| Registration validation | Invalid derivation definitions | Import/startup | Once per derivation |
| Runtime assertions | Registry implementation bugs | Every query | Minimal (assert is cheap) |

Defense in depth. Each layer catches errors the previous layer might miss:
- Documentation might be ignored
- Registration validation might have bugs
- Runtime assertions are the last line of defense

---

## JMESPath Queries

Inputs are specified as JMESPath queries (see [JMESPath specification](https://jmespath.org/)).

### Why JMESPath?

- **Standard spec** with defined edge cases
- **Libraries exist** in Python, Rust, Go, etc.
- **Clean syntax** without noise (`params[*].role` not `$.params[*].role`)
- **Built-in filtering** (`[?condition]`)
- **Returns `None`** for missing paths (no custom error handling needed)

### Query Syntax

| Query | Meaning | Result |
|-------|---------|--------|
| `level` | Field on current entity | `1` |
| `params[*].role` | Extract field from each item | `["input_array", "stride", ...]` |
| `handles[0].thread_safety.usage` | Nested field access | `"thread_safe"` |
| `phases[?type == 'Consume']` | Filter by condition | `[{...}, ...]` |
| `length(handles)` | Built-in function | `2` |

### Scope Prefixes (Our Extension)

We extend JMESPath with scope prefixes. **This is our dialect - standard JMESPath does not have these.**

| Prefix | Meaning | Scope | Example |
|--------|---------|-------|---------|
| (none) | Current entity | Any | `level` |
| `@parent.` | Structural parent | VARIANT | `@parent.pattern` |
| `@dtype.` | Referenced dtype entity | VARIANT, METHOD | `@dtype.is_complex` |
| `@target.` | Generation target | Any | `@target.language` |
| `@resolved.` | Pre-resolved reference | METHOD | `@resolved.operation.tier` |
| `@annotation.` | Annotation-level fields | Any | `@annotation.option_types` |

```python
# VARIANT scope - structural parent and dtype reference
inputs={
    "pattern": "@parent.pattern",     # From parent operation
    "return_type": "return_type",     # From current variant
    "is_complex": "@dtype.is_complex", # From referenced dtype entity
    "rust_type": "@dtype.rust_type",  # Language-specific type mapping
    "language": "@target.language",   # From generation target
}

# METHOD scope - resolved reference and dtype
inputs={
    "operation": "@resolved.operation",           # Pre-resolved during loading
    "tier": "@resolved.operation.tier",           # Nested access
    "variants": "@resolved.operation.variants",   # Access operation's variants
    "result_dtype_name": "@dtype.name",           # Result dtype properties
    "result_rust_type": "@dtype.rust_type",       # Language-specific result type
}

# DTYPE scope - target context only
inputs={
    "language": "@target.language",   # Which language to generate for
    "binding": "@target.binding",     # Which binding mechanism
}
```

**When to use which:**
- `@dtype.` — Reference to enriched dtype entity (via `variant.dtype` or result dtype). Enables querying language-specific type mappings and boolean properties (is_complex, is_float, etc.) without hardcoding type switches in templates.
- `@parent.` — Structural containment (Operation → Variant, Protocol → Handle)
- `@resolved.` — Named reference (Method → Operation via `method.operation` field)
- `@annotation.` — Annotation-level shared configuration (fields defined at the annotation file root, not per-operation)
- `@target.` — Generation target context (language, backend, platform)

**Critical: DTYPE scope does NOT support `@dtype.` prefix** - dtypes cannot self-reference. This prevents circular dependencies in dtype derivations.

**Dialect boundaries (what we will NOT add):**
- No `@grandparent.` - if you need it, your scope model is wrong
- No `@sibling.` - derivations don't see other entities at same level
- No `@root.` - use `@annotation.` for annotation-level fields or `@target.` for global context
- No custom functions - use standard JMESPath functions only

If a query can't be expressed with these prefixes + standard JMESPath, add a primitive field instead.

### Query Resolution Algorithm

For a query `Q`, entity `E`, and enrichment context `C`, the resolver MUST:

1. **If** `Q` starts with `@parent.`:
   - Assert: Scope MUST be VARIANT (see Valid Prefix Table)
   - Strip the 8-character prefix, yielding query `Q'`
   - If `C.parent` is null: return `null`
   - Evaluate `Q'` as JMESPath against `C.parent`
   - Return the result

2. **If** `Q` starts with `@dtype.`:
   - Assert: Scope MUST be VARIANT or METHOD
   - Strip the 7-character prefix, yielding query `Q'`
   - Determine `dtype_key`:
     - If `E.dtype` exists: `dtype_key = E.dtype`
     - Else if `E.result.dtype_override` exists: `dtype_key = E.result.dtype_override`
     - Else if `E.result.dtype_from` exists: `dtype_key = E.result.dtype_from`
     - Else: return `null`
   - Let `dtype_entity = C.spec.dtypes[dtype_key]`
   - If `dtype_entity` is null: return `null`
   - Evaluate `Q'` as JMESPath against `dtype_entity`
   - Return the result

3. **If** `Q` starts with `@annotation.`:
   - (No scope restriction)
   - Strip the 12-character prefix, yielding query `Q'`
   - If `C.annotation` is null: return `null`
   - Evaluate `Q'` as JMESPath against `C.annotation`
   - Return the result

4. **If** `Q` starts with `@target.`:
   - (No scope restriction)
   - Strip the 8-character prefix, yielding query `Q'`
   - Evaluate `Q'` as JMESPath against `C.target`
   - Return the result

5. **If** `Q` starts with `@resolved.`:
   - Assert: Scope MUST be METHOD
   - Strip the 10-character prefix, yielding query `Q'`
   - If `C.resolved` is null: return `null`
   - Evaluate `Q'` as JMESPath against `C.resolved`
   - Return the result

6. **Otherwise** (no prefix):
   - Evaluate `Q` as JMESPath against `E` (current entity)
   - Return the result

**Prefix stripping reference:**

| Prefix | Length | Example Input | Stripped Output |
|--------|--------|---------------|-----------------|
| `@parent.` | 8 | `@parent.level` | `level` |
| `@dtype.` | 7 | `@dtype.is_complex` | `is_complex` |
| `@annotation.` | 12 | `@annotation.option_types` | `option_types` |
| `@target.` | 8 | `@target.language` | `language` |
| `@resolved.` | 10 | `@resolved.operation.tier` | `operation.tier` |

### Missing Path Semantics

JMESPath returns `None` for missing paths. This is **intentional** behavior, not an error.

**Semantics:**
- Missing field: `None`
- Missing nested path: `None`
- Empty filter result: `[]` (empty list, not `None`)
- Missing prefix context (e.g., `@parent.` when parent is None): `None`

**Required vs Optional inputs:**

Derivations must handle `None` inputs explicitly:

```python
# NULLABLE input with semantic meaning - None maps to a valid output
@registry.register("tier", Scope.OPERATION, inputs={"level": "level", "module": "module"})
def derive_tier(level: int | None, module: str | None) -> str:
    if level is None:
        if module == "fft": return "fft"  # FFT ops have no BLAS level
        return "lapack"  # LAPACK ops have no BLAS level
    if level == 1: return "vector"
    if level in (2, 3): return "matrix"
    raise DerivationError(f"Unknown level: {level}")

# OPTIONAL input - has default behavior
@registry.register("test_shape", Scope.VARIANT,
    inputs={"has_inout": "params[?role == 'inout_array'] | [0]"})
def derive_test_shape(has_inout) -> str:
    # None means "no inout param" - valid, not an error
    if has_inout is not None:
        return "inplace_vector"
    return "vector_copy"
```

**Invariant:** When a derivation receives `None`, it must handle it explicitly - either as a semantic value (like `level: null` for LAPACK) or by raising `DerivationError`. Silent `None` propagation is a bug.

**Schema validation:** Use `validate_against_schema()` at startup to catch typos in query paths. This doesn't catch all missing-path scenarios (optional fields may legitimately be missing), but does catch "field name doesn't exist in schema."

### Filtering and Projection

JMESPath filters eliminate complex logic in derivation functions:

```python
# Old way: logic in function
inputs={"phases": "phases[*]"}
def derive(phases):
    for p in phases:
        if p["type"] == "Consume" and p.get("may_fail") and not p.get("ignore_errors"):
            return True
    return False

# New way: logic in query
inputs={"fallible_consume": "phases[?type == 'Consume' && may_fail && !ignore_errors] | [0]"}
def derive(fallible_consume):
    return fallible_consume is not None
```

---

## Registry Implementation

### Data Structures

```python
from dataclasses import dataclass
from typing import Callable, Any
from enum import Enum
import jmespath

class Scope(Enum):
    PROTOCOL = "protocol"
    OPERATION = "operation"
    VARIANT = "variant"
    METHOD = "method"

@dataclass
class Derivation:
    name: str
    scope: Scope
    inputs: dict[str, str]  # {arg_name: jmespath_query}
    compute: Callable[..., Any]
    doc: str = ""
    phase: DerivationPhase = DerivationPhase.CORE

@dataclass
class EnrichContext:
    """Context passed during enrichment."""
    parent: dict | None          # Structural parent (op for variant)
    target: dict                 # Generation target {language, backend, platform}
    resolved: dict | None = None # Pre-resolved references (operation for method)
```

### Registry Class

The registry maintains three internal data structures:

```python
class DerivationRegistry:
    _derivations: dict[str, Derivation]           # name → derivation
    _by_scope: dict[Scope, list[str]]             # scope → [derivation names]
    _primitive_fields: dict[Scope, set[str]]      # scope → {primitive field names}
```

#### Schema-Driven Primitive Field Loading

At initialization, the registry MUST load primitive field names from the schema file. This distinction is critical for dependency analysis:
- Queries referencing primitive fields do NOT create dependencies (they exist before enrichment)
- Queries referencing derived fields DO create dependencies

The algorithm MUST:

1. **Define** the scope-to-entity mapping:

   | Scope | Entity Name |
   |-------|-------------|
   | PROTOCOL | `protocol` |
   | OPERATION | `operation` |
   | VARIANT | `variant` |
   | METHOD | `method` |
   | DTYPE | (no entity definition) |

2. **Load** the schema file (default: `schema/types.yml`)
   - If file does not exist: MUST raise `FileNotFoundError`

3. **Extract** primitive fields for each scope:
   - For each scope `S` in the Scope enum:
     - Let `entity_name` = mapping for `S` (or null if not mapped)
     - **If** `entity_name` is null: set `primitives[S] = {}` (empty set)
     - **Else**:
       - Let `entity_def = schema.entities[entity_name]`
       - Let `primitive_fields = entity_def.primitive_fields` (default: `{}`)
       - Set `primitives[S]` = set of keys from `primitive_fields`

4. **Return** the primitives mapping

**Schema format expected:**

```yaml
entities:
  operation:
    primitive_fields:
      name: { type: string }
      level: { type: int }
      # ... other primitives
    derived_fields:
      tier: { type: string }
      # ... other derived
```

#### Query Validation at Registration

When a derivation is registered, the registry MUST validate all input queries. Validation occurs at registration time (not execution time) to catch errors early.

For each query `Q` in a derivation with scope `S`, the registry MUST perform two validations:

**1. Prefix Scope Validity**

The query's prefix (if any) MUST be valid for the derivation's scope per this table:

| Scope | Valid Prefixes |
|-------|----------------|
| DTYPE | `@target.` |
| PROTOCOL | `@target.` |
| OPERATION | `@target.` |
| VARIANT | `@target.`, `@parent.`, `@dtype.` |
| METHOD | `@target.`, `@resolved.`, `@dtype.` |

- For each known prefix (`@parent.`, `@resolved.`, `@target.`, `@dtype.`, `@annotation.`):
  - **If** `Q` starts with the prefix AND the prefix is NOT in the valid set for `S`:
    - MUST raise `RegistrationError` with:
      - Derivation name
      - Scope
      - Invalid prefix used
      - Valid prefixes for scope
      - The full query string

**2. JMESPath Syntax Validity**

After prefix validation:

1. Strip any recognized prefix from `Q` to get `Q'`:
   - `@parent.` → strip 8 characters
   - `@target.` → strip 8 characters
   - `@resolved.` → strip 10 characters
   - `@dtype.` → strip 7 characters
   - `@annotation.` → strip 12 characters
   - (no prefix) → `Q' = Q`

2. Compile `Q'` as JMESPath
   - **If** compilation fails: MUST raise exception (invalid syntax)

**Registration Contract:**

When `register(name, scope, inputs, ...)` is called:

1. For each `(arg_name, query)` in `inputs`:
   - MUST validate the query per above rules
   - **If** validation fails: MUST raise `RegistrationError` immediately

2. **If** all validations pass:
   - Create `Derivation` record with all parameters
   - Add to `_derivations[name]`
   - Append `name` to `_by_scope[scope]`

#### Dependency Resolution and Execution Order

The registry MUST determine execution order for derivations within each scope using topological sort on an intra-scope dependency graph.

**Dependency sources:**

| Source | Example | Creates Dependency? |
|--------|---------|---------------------|
| Explicit `depends_on` | `depends_on=("param_groups",)` | Yes (always honored) |
| Same-scope derived field | `"tier"` in query | Yes |
| Same-scope primitive field | `"level"` in query | No (exists before enrichment) |
| Parent scope field | `"@parent.pattern"` | No (parent enriched first) |
| Resolved reference | `"@resolved.operation"` | No (resolved enriched first) |
| Target context | `"@target.language"` | No (target is static) |
| Filtered query on primitive | `"params[?role == 'x']"` | No (`params` is primitive) |

**Local Field Reference Extraction**

To determine whether a query references a local field, the algorithm MUST:

1. **If** query starts with `@`: return `null` (uses scope prefix, not a local reference)

2. **Else**: extract the base field name:
   - Match the pattern `^[a-z_][a-z0-9_]*` (case-insensitive) at start of query
   - **If** match found: return the matched string
   - **Else**: return `null`

**Examples:**

| Query | Extracted Field |
|-------|-----------------|
| `"level"` | `level` |
| `"dtype"` | `dtype` |
| `"param_groups"` | `param_groups` |
| `"params[?role == 'x']"` | `params` |
| `"variants[*].dtype"` | `variants` |
| `"@parent.pattern"` | `null` |
| `"@target.language"` | `null` |
| `"@resolved.operation"` | `null` |

**Execution Order Algorithm**

For a scope `S`, the algorithm MUST:

1. **Initialize** an empty dependency graph `G`

2. **For each** derivation `D` registered in scope `S`:
   - Initialize `deps = set(D.depends_on)` (explicit dependencies)
   - **For each** query `Q` in `D.inputs`:
     - Extract local field reference `field_ref` from `Q`
     - **If** `field_ref` is null: continue (not a local reference)
     - **If** `field_ref` is a derivation name in scope `S`:
       - Add `field_ref` to `deps`
     - **Else if** `field_ref` is a primitive field for scope `S`:
       - Skip (no dependency needed)
     - **Else**: Skip (unknown field; schema validation handles this)
   - Set `G[D.name] = deps`

3. **Topologically sort** `G` using standard algorithm
   - **If** cycle detected: MUST raise `CycleError` with cycle path

4. **Return** the sorted derivation names as a list

**Cycle Detection:**

The topological sorter MUST detect cycles and report them with the full cycle path. Cycles can be:
- Direct: A depends on B, B depends on A
- Transitive: A → B → C → A
- Self-reference: A depends on A

**Query Resolution (Runtime):**

Query resolution at runtime follows the Query Resolution Algorithm (see above). Additionally, implementations SHOULD include runtime assertions as defense-in-depth to verify prefix validity. These assertions should never fire if registration validation is correct.

#### Entity Enrichment Algorithm

For a scope `S`, entity `E`, and enrichment context `C`, the enrichment algorithm MUST:

1. **Initialize** `result` as a shallow copy of `E`

2. **Get** the execution order for scope `S` (from topological sort)

3. **For each** derivation name `N` in execution order:
   - **If** `N` exists in `E` (the original entity):
     - MUST raise `OverrideError`: "Derived field 'N' cannot be specified in YAML"
     - (Enforces the primitive/derived distinction)
   - **If** `N` already exists in `result`:
     - Skip (already computed by a previous derivation in this pass)
   - **Else**:
     - Look up derivation `D` for name `N`
     - Gather inputs by resolving each query in `D.inputs` against `result` and `C`
     - Compute: `result[N] = D.compute(**inputs)`

4. **Return** `result`

**Invariant:** Derived fields MUST NOT be present in YAML annotations. The algorithm MUST raise `OverrideError` if a derived field name appears in the original entity. This enforces the primitive/derived distinction from `annotation-fields.md`.

### Full Enrichment Traversal

The full enrichment flow processes all scopes in a fixed order. For a spec `S` and target `T`, the algorithm MUST:

1. **Enrich DTYPE scope** (if applicable):
   - For each dtype `D` in `S.dtypes`:
     - Create context: `parent=null`, `target=T`, `resolved=null`
     - Apply DTYPE scope enrichment to `D`

2. **Enrich PROTOCOL scope:**
   - For each protocol `P` in `S.protocols`:
     - Create context: `parent=null`, `target=T`, `resolved=null`
     - Apply PROTOCOL scope enrichment to `P`

3. **Enrich OPERATION scope:**
   - For each operation `O` in `S.operations`:
     - Create context: `parent=null`, `target=T`, `resolved=null`
     - Apply OPERATION scope enrichment to `O`

4. **Enrich VARIANT scope:**
   - For each operation `O` in `S.operations`:
     - For each variant `V` in `O.variants`:
       - Create context: `parent=O`, `target=T`, `resolved=null`
       - Apply VARIANT scope enrichment to `V`

5. **Enrich METHOD scope:**
   - For each method `M` in `S.methods`:
     - Let `resolved_op = M._resolved_operation`
     - Create context: `parent=null`, `target=T`, `resolved={operation: resolved_op}`
     - Apply METHOD scope enrichment to `M`

6. **Return** the enriched spec `S`

**Context setup by scope:**

| Scope | parent | resolved | Notes |
|-------|--------|----------|-------|
| DTYPE | null | null | Standalone entities |
| PROTOCOL | null | null | Top-level entities |
| OPERATION | null | null | Top-level entities |
| VARIANT | operation | null | Parent is containing operation |
| METHOD | null | {operation: ...} | Resolved is the operation reference |

**Reference resolution:** Methods reference operations by name (e.g., `operation: dot`). During IR normalization, this is resolved to a direct reference stored in `_resolved_operation`. See `pipeline.md` for the normalization step.

### Dependency DAG Algorithm

The registry builds a Directed Acyclic Graph (DAG) of derivation dependencies to determine execution order. See "Dependency Resolution and Execution Order" section above for the full algorithm specification.

**Problem constraints:**
1. Derivations may depend on other derivations in the same scope
2. Derivations may depend on primitive fields (always available)
3. Dependencies MUST form a DAG (no cycles allowed)
4. Explicit `depends_on` declarations MUST be honored

**Cycle error handling:**

When cycles are detected, implementations SHOULD report the full cycle path:

```python
try:
    order = registry.get_order(Scope.VARIANT)
except CycleError as e:
    # e.args[0] contains cycle like: ['a', 'b', 'c', 'a']
    cycle = " → ".join(e.args[0])
    raise RegistrationError(f"Circular dependency in VARIANT scope: {cycle}")
```

**Schema-driven primitive fields:**

The primitive field set is loaded from `schema/types.yml` (see "Schema-Driven Primitive Field Loading" section above). Example schema:

```yaml
# schema/types.yml
entities:
  variant:
    primitive_fields:
      name: {type: Identifier}
      c_name: {type: Identifier}
      dtype: {type: DType}
      return_type: {type: ReturnType}
      params: {type: "dict[str, Param]"}
    derived_fields:
      supported: {type: bool}
      is_complex: {type: bool}
      # ... etc
```

From this, the registry extracts: `{"name", "c_name", "dtype", "return_type", "params"}` as primitive fields for VARIANT scope.

**Why schema-driven?** Hardcoding primitive fields creates drift between schema and registry. Loading from schema ensures:
1. Single source of truth (`schema/types.yml`)
2. Schema changes automatically update dependency analysis
3. No "magic strings" in registry code

#### Example: Variant Scope

Given these derivations:

| Derivation | Inputs |
|------------|--------|
| `is_complex` | `dtype` |
| `is_real` | `dtype` |
| `test_shape` | `@parent.pattern`, `return_type`, `params[?role == 'inout_array']` |
| `param_groups` | `params` |
| `cblas_args` | `params`, `param_groups` |
| `wrapper_signature` | `params`, `dtype`, `@parent.tier`, `param_groups` |

**Dependency analysis:**

| Derivation | Local Field Refs | Primitive? | Dependencies |
|------------|------------------|------------|--------------|
| `is_complex` | `dtype` | Yes | ∅ |
| `is_real` | `dtype` | Yes | ∅ |
| `test_shape` | `return_type`, `params` | Yes | ∅ |
| `param_groups` | `params` | Yes | ∅ |
| `cblas_args` | `params`, `param_groups` | `params` yes, `param_groups` no | `{param_groups}` |
| `wrapper_signature` | `params`, `dtype`, `param_groups` | `params` yes, `dtype` yes, `param_groups` no | `{param_groups}` |

**Resulting DAG:**
```
is_complex ──┐
is_real ─────┼── (no dependencies, can run in any order)
test_shape ──┘
param_groups ──┬── cblas_args
               └── wrapper_signature
```

**Topological order:** One valid order is `[is_complex, is_real, test_shape, param_groups, cblas_args, wrapper_signature]`. Any order where `param_groups` precedes both `cblas_args` and `wrapper_signature` is valid.

---

## Registering Derivations

### Operation-Level

```python
registry = DerivationRegistry()

@registry.register("tier", Scope.OPERATION,
    inputs={"level": "level", "module": "module"},
    doc="Derive complexity tier from BLAS level and module")
def derive_tier(level: int | None, module: str | None) -> str:
    if level is None:
        if module == "fft":
            return "fft"
        return "lapack"
    elif level == 1:
        return "vector"
    elif level in (2, 3):
        return "matrix"
    raise DerivationError(f"Unknown level: {level}")

@registry.register("test_meta", Scope.OPERATION,
    inputs={
        "pattern": "pattern",
        "return_types": "variants[*].return_type",
        "all_roles": "variants[*].params[*].role",
    },
    doc="Aggregated test metadata for the operation")
def derive_test_meta(pattern: str, return_types: list, all_roles: list) -> dict:
    """Collect metadata needed for test generation at operation level."""
    # Flatten roles from all variants
    roles = set()
    for variant_roles in (all_roles or []):
        for role in (variant_roles or []):
            roles.add(role)

    return {
        "pattern": pattern,
        "has_output_array": "output_array" in roles,
        "has_inout_array": "inout_array" in roles,
        "returns_scalar": any(rt in ("float", "double") for rt in (return_types or [])),
        "returns_void": any(rt == "void" for rt in (return_types or [])),
    }
```

### Variant-Level

```python
@registry.register("is_complex", Scope.VARIANT,
    inputs={"dtype": "dtype"},
    doc="Check if dtype is complex")
def derive_is_complex(dtype: str) -> bool:
    return dtype in ("c64", "c128")

@registry.register("is_real", Scope.VARIANT,
    inputs={"dtype": "dtype"},
    doc="Check if dtype is real (not complex)")
def derive_is_real(dtype: str) -> bool:
    return dtype in ("f32", "f64")

@registry.register("test_shape", Scope.VARIANT,
    inputs={
        "pattern": "@parent.pattern",
        "pattern_meta": "@schema.patterns[@parent.pattern]",
        "return_type": "return_type",
        "has_inout": "params[?role == 'inout_array'] | [0]",
    },
    doc="Derive test shape from pattern metadata in schema")
def derive_test_shape(pattern: str, pattern_meta: dict, return_type: str, has_inout) -> str:
    """Look up test shape from pattern metadata in schema/types.yml.

    The test_shape mapping is defined in the OperationPattern metadata in
    schema/types.yml. This derivation performs a simple lookup rather than
    hardcoding pattern-specific conditionals.

    Pattern metadata can specify:
      - `test_shape`: Static TestShape value (e.g., "matrix_multiply")
      - `test_shape_rule`: Dynamic rule name ("by_return_type" or "by_inout")
      - `test_shape_map`: Return type -> TestShape mapping (for by_return_type rule)

    Algorithm:
      1. If pattern_meta has static "test_shape" field, return it directly.

      2. If pattern_meta has "test_shape_rule" == "by_return_type":
         a. Normalize return_type aliases (float32->float, float64->double)
         b. Look up normalized return_type in pattern_meta["test_shape_map"]
         c. If found, return the mapped TestShape
         d. Else, raise DerivationError

      3. If pattern_meta has "test_shape_rule" == "by_inout":
         a. If has_inout is not None, return "inplace_vector"
         b. Else, return "vector_copy"

      4. Else, raise DerivationError (pattern has no test_shape mapping)

    Invariants:
      - All patterns MUST have either test_shape or test_shape_rule in schema
      - Unknown patterns or missing mappings raise DerivationError (fail-fast)
      - No silent defaults or fallbacks
      - Adding a new pattern requires updating schema, not this derivation

    See type-system.md § OperationPattern for the complete pattern metadata.
    """
    # Case 1: Static test_shape mapping
    if "test_shape" in pattern_meta:
        return pattern_meta["test_shape"]

    # Case 2: Dynamic mapping based on return type
    if pattern_meta.get("test_shape_rule") == "by_return_type":
        # Normalize return type aliases (see type-system.md)
        normalized_return = return_type
        if return_type == "float32":
            normalized_return = "float"
        elif return_type == "float64":
            normalized_return = "double"

        shape_map = pattern_meta.get("test_shape_map", {})
        if normalized_return in shape_map:
            return shape_map[normalized_return]

        raise DerivationError(
            f"No test_shape mapping for pattern={pattern}, return_type={return_type}. "
            f"Expected one of: {', '.join(shape_map.keys())}. "
            f"Update test_shape_map in schema/types.yml OperationPattern.{pattern}"
        )

    # Case 3: Dynamic mapping based on inout_array presence
    if pattern_meta.get("test_shape_rule") == "by_inout":
        return "inplace_vector" if has_inout is not None else "vector_copy"

    # Case 4: Pattern has no test_shape configuration
    raise DerivationError(
        f"Pattern {pattern} has no test_shape mapping in schema. "
        f"Add 'test_shape' or 'test_shape_rule' to schema/types.yml OperationPattern.{pattern}"
    )

@registry.register("supported", Scope.VARIANT,
    inputs={"output_scalar": "params[?role == 'output_scalar'] | [0]"},
    doc="Check if variant uses standard template patterns")
def derive_supported(output_scalar) -> bool:
    # Complex return variants (zdotu, etc.) have output_scalar parameter.
    # These ARE supported - the wrapper transformation handles them.
    # The needs_output_scalar_wrapper derivation triggers the transformation.
    return True  # All variants are supported; transformations handle edge cases

@registry.register("param_groups", Scope.VARIANT,
    inputs={"params": "params"},
    doc="Group parameters by role")
def derive_param_groups(params: dict) -> dict[str, list]:
    groups: dict[str, list] = {}
    for name, param in params.items():
        role = param.get("role", "unknown")
        if role not in groups:
            groups[role] = []
        groups[role].append(name)
    return groups

@registry.register("cblas_args", Scope.VARIANT,
    inputs={"params": "params", "param_groups": "param_groups"},
    doc="Ordered argument list for FFI call")
def derive_cblas_args(params: dict, param_groups: dict) -> list[dict]:
    """Preserve declared CBLAS argument order.

    Arguments are returned in YAML declaration order. The annotation
    author is responsible for declaring params in correct C ABI order.
    This derivation does NOT reorder arguments.
    """
    return [{"name": name, **param} for name, param in params.items()]

@registry.register("wrapper_signature", Scope.VARIANT,
    inputs={
        "params": "params",
        "dtype": "dtype",
        "return_type": "return_type",
        "tier": "@parent.tier",
        "param_groups": "param_groups",
        "output_scalar_params": "params[?role == 'output_scalar']",
        "output_array_params": "params[?role == 'output_array']",
        "conditional_params": "params[?conditional_on]",
    },
    doc="High-level wrapper function signature")
def derive_wrapper_signature(
    params: dict,
    dtype: str,
    return_type: str,
    tier: str,
    param_groups: dict,
    output_scalar_params: list,
    output_array_params: list,
    conditional_params: list
) -> dict:
    """Compute simplified wrapper signature hiding BLAS complexity.

    The algorithm filters parameters by visibility, determines return types
    based on output parameters, and handles conditional outputs (LAPACK options).

    Examples:
      - sdot(n, x, incx, y, incy) → dot(x, y) returning float
      - zdotu_sub(n, x, incx, y, incy, ret) → dotu(x, y) returning complex64
      - sgeev(..., jobvl, VL, ..., jobvr, VR, ...) → eig(...) returning (eigenvalues, Optional[VL], Optional[VR])

    Algorithm:
      1. Filter params by effective_wrapper_visibility:
           a. Include params where effective_wrapper_visibility == "exposed"
           b. Exclude params where effective_wrapper_visibility == "hidden"
              (dimension, stride, leading_dim, layout are auto-computed)

      2. Determine return type:
           a. If variant has output_scalar params:
                i. If return_type == void → map dtype to return type
                   (complex return-via-pointer pattern: zdotu_sub → complex64 return)
                ii. Else → use return_type as-is
                iii. Include output_scalar in returns list

           b. If variant has output_array params:
                i. Check if conditional_on is set (controlled by option param)
                ii. If conditional → make Optional/nullable in return
                iii. Include in returns list

           c. If no outputs (return_type == void and no output params):
                i. For patterns like "inplace_update", "transform" → void or return self
                ii. Return type is void

           d. Multiple outputs: return_type is null, actual returns via `returns` list
              Templates use yield_form with language-specific wrapper to render
              multi-return (tuple in Python, struct in Rust, etc.)

      3. Build signature dict:
           params: list of exposed params with name, role, type
           returns: list of return values (each with kind, type, conditional, name)
           return_type: C-level return type (void, float, double, etc.) or null for multi-return

    Invariants:
      - All params have effective_wrapper_visibility resolved before this derivation
      - conditional_on references are validated (see schema/types.yml)
      - Output scalar transformation only applies to void return_type
      - Conditional outputs become Optional/nullable (language-specific rendering)
    """
    # Step 1: Filter params by effective_wrapper_visibility
    # Hidden roles are auto-computed by wrapper, not exposed in signature
    hidden_roles = {"dimension", "stride", "leading_dim", "layout", "output_scalar"}

    exposed_params = []
    for name, param in params.items():
        # Use effective_wrapper_visibility if present, else derive from role
        # See schema/types.yml WrapperVisibility default_by_role
        visibility = param.get("effective_wrapper_visibility")
        if visibility is None:
            # Derive from role (these rules match default_by_role in schema/types.yml)
            role = param.get("role")
            visibility = "hidden" if role in hidden_roles else "exposed"

        if visibility == "exposed":
            exposed_params.append({
                "name": name,
                "role": param.get("role"),
                "type": param.get("type"),
                "conditional_on": param.get("conditional_on"),  # Preserve for Optional rendering
            })

    # Step 2: Determine return type(s)
    returns = []

    # Step 2a: Handle output_scalar params (complex return-via-pointer pattern)
    if output_scalar_params:
        for output_scalar_param in output_scalar_params:
            # Map dtype to return type (see type-system.md)
            # This handles the complex return-via-pointer convention:
            # zdotu_sub(void return, complex64* ret) → dotu() returning complex64
            dtype_to_return_type = {
                "f32": "float",
                "f64": "double",
                "c64": "complex64",
                "c128": "complex128",
            }
            scalar_return = dtype_to_return_type.get(dtype, return_type)

            # Check if conditional (rare for output_scalar, but schema allows it)
            is_conditional = output_scalar_param.get("conditional_on") is not None

            returns.append({
                "kind": "scalar",
                "type": scalar_return,
                "conditional": is_conditional,
                "name": output_scalar_param.get("name"),  # For tuple destructuring hints
            })

    # Step 2b: Handle output_array params
    if output_array_params:
        for output_array_param in output_array_params:
            # Check if output is conditional (controlled by option param)
            conditional_on = output_array_param.get("conditional_on")
            is_conditional = conditional_on is not None

            returns.append({
                "kind": "array",
                "type": output_array_param.get("type"),
                "conditional": is_conditional,
                "conditional_on": conditional_on,  # Name of controlling option param
                "name": output_array_param.get("name"),
            })

    # Step 2c: If no output params and return_type != void, use return_type
    if not returns and return_type != "void":
        returns.append({
            "kind": "scalar",
            "type": return_type,
            "conditional": False,
        })

    # Step 2d: Determine effective return type
    # NOTE: return_type is ALWAYS a C-level type (void, float, double, etc.) or None.
    # "tuple" is NOT a valid return_type - multi-return is expressed via the `returns` list.
    # Templates consult `returns` and use yield_form with language-specific wrapper.
    if len(returns) == 0:
        # No outputs: void or return self (pattern-dependent, templates decide)
        effective_return = "void"
    elif len(returns) == 1 and not returns[0]["conditional"]:
        # Single non-conditional output: use the actual C type
        effective_return = returns[0]["type"]
    else:
        # Multiple outputs or conditional outputs: return_type is None
        # Actual return semantics are in the `returns` list
        # Templates use yield_form with wrapper field for language-specific rendering
        # (Python: tuple, Rust: struct/tuple, Go: multiple return values)
        effective_return = None

    # Step 3: Build signature dict
    return {
        "params": exposed_params,
        "returns": returns,  # List of return values with metadata (used for multi-return)
        "return_type": effective_return,  # C-level return type or None for multi-return
        "dtype": dtype,
        "tier": tier,
        "hidden_count": sum(len(param_groups.get(r, [])) for r in hidden_roles),
    }

@registry.register("resolved_options", Scope.VARIANT,
    inputs={
        "params": "params",
        "option_types": "@annotation.option_types",  # Annotation-level option_types section
    },
    doc="Resolve option parameters to user-friendly API types")
def derive_resolved_options(params: dict, option_types: dict | None) -> dict:
    """Map LAPACK char option parameters to user-friendly boolean APIs.

    LAPACK uses single-character parameters like 'jobz', 'uplo', 'trans' to
    control operation behavior. These are cryptic for users:
        jobz='V' → compute eigenvectors
        jobz='N' → eigenvalues only

    The `option_types` section in annotation YAML defines mappings:
        option_types:
          jobz:
            api_name: compute_vectors    # User-facing name
            true_char: "V"               # Char value when True
            false_char: "N"              # Char value when False
            default: false               # Default boolean value

    This derivation resolves params with `role: option` to their user-friendly form:
        1. Look up param name in option_types
        2. Return mapping with api_name, true_char, false_char, default

    Returns dict mapping param names to their resolved option info:
        {
          "jobz": {
            "api_name": "compute_vectors",
            "true_char": "V",
            "false_char": "N",
            "default": False,
            "original_name": "jobz"
          }
        }

    If option_types is None or param not found, leaves param unmapped
    (templates can handle raw char params as fallback).
    """
    if option_types is None:
        return {}

    resolved = {}
    for name, param in params.items():
        if param.get("role") != "option":
            continue

        # Look up in option_types by param name
        option_info = option_types.get(name)
        if option_info is None:
            # No mapping defined - template handles as raw char
            continue

        resolved[name] = {
            "api_name": option_info.get("api_name", name),
            "true_char": option_info.get("true_char"),
            "false_char": option_info.get("false_char"),
            "default": option_info.get("default", False),
            "desc": option_info.get("desc"),
            "original_name": name,
        }

    return resolved

@registry.register("layout_support", Scope.VARIANT,
    inputs={"level": "@parent.level", "layout_mode": "@parent.layout_mode"},
    doc="Determine what layouts CBLAS accepts for this operation")
def derive_layout_support(level: int, layout_mode: str | None) -> str:
    """Determine CBLAS layout handling based on BLAS level and layout_mode.

    CBLAS separates two orthogonal concerns:
    1. Layout (row vs column major) - handled by CBLAS_ORDER parameter
    2. Contiguity (gaps in memory) - requires C or F contiguous data

    For standard dense matrices at Level 2/3, CBLAS accepts both row-major and
    column-major data via the CBLAS_ORDER enum:
    - CblasRowMajor = 101
    - CblasColMajor = 102

    CBLAS handles row-major internally via the "transpose trick":
    - C = A × B ⟺ C^T = B^T × A^T
    - Row-major A has same memory layout as column-major A^T
    - CBLAS swaps operands and transposes internally (zero-copy)

    However, packed matrix operations (spmv, tpmv, hpmv, etc.) and banded
    matrix operations (gbmv, sbmv, etc.) do NOT support this transpose trick.
    These formats have specific memory layouts that cannot be reinterpreted:
    - Packed formats store only triangular/symmetric portions
    - Banded formats have column-wise band storage

    Passing CblasRowMajor to packed/banded functions causes silent data
    corruption - the function will read wrong memory locations.

    For Level 1 operations (vector ops), there is no layout concept -
    vectors are accessed via arbitrary strides.

    Args:
        level: BLAS level (1, 2, or 3)
        layout_mode: Memory layout mode from operation annotation
                     ("standard", "packed", "banded", "diagonal", or None)

    Returns:
        "column_only" - Packed/banded formats: must use column-major (Fortran)
        "any"         - Standard matrices at Level 2/3: accepts both layouts
        "vector"      - Level 1: arbitrary strides, no layout parameter needed
    """
    # Packed formats cannot use the CBLAS_ORDER transposition trick
    if layout_mode == "packed":
        return "column_only"

    # Banded formats also require column-major layout
    if layout_mode == "banded":
        return "column_only"

    # Diagonal matrices are layout agnostic (only diagonal elements matter)
    # Fall through to standard level-based logic

    # Level 1: vectors with arbitrary strides
    if level == 1:
        return "vector"

    # Level 2/3 standard matrices: support both layouts via CBLAS_ORDER
    if level in (2, 3):
        return "any"

    raise DerivationError(f"Invalid level for layout_support: {level}")

@registry.register("contiguity_requirement", Scope.VARIANT,
    inputs={"level": "@parent.level"},
    doc="Determine what contiguity BLAS requires for array parameters")
def derive_contiguity_requirement(level: int) -> str:
    """Determine contiguity requirements based on BLAS level.

    Contiguity is about memory gaps, separate from layout (row vs col major):
    - C-contiguous: data contiguous along rows (last axis)
    - F-contiguous: data contiguous along columns (first axis)

    Level 2/3 operations (matrix ops) require data to be contiguous along
    at least one dimension. The leading dimension (lda, ldb, ldc) parameter
    allows for matrices embedded in larger allocations, but within each
    column (F-order) or row (C-order), data must be contiguous.

    Level 1 operations (vector ops) support arbitrary strides via the
    incx/incy parameters, so no contiguity is required.

    Returns:
        "major_dimension" - Level 2/3: must be C or F contiguous
        "none"            - Level 1: arbitrary strides OK
    """
    if level == 1:
        return "none"
    elif level in (2, 3):
        return "major_dimension"
    else:
        raise DerivationError(f"Invalid level for contiguity_requirement: {level}")

@registry.register("needs_layout_parameter", Scope.VARIANT,
    inputs={"layout_support": "layout_support"},
    depends_on=("layout_support",),
    doc="Determine if CBLAS_ORDER should be in cblas_args")
def derive_needs_layout_parameter(layout_support: str) -> bool:
    """Determine whether to include CBLAS_ORDER in FFI call arguments.

    For standard Level 2/3 operations (layout_support == "any"), the first
    parameter to CBLAS functions is the layout enum:
    - CBLAS_ORDER enum with values CblasRowMajor (101) or CblasColMajor (102)

    At runtime, wrappers detect the array's actual layout from flags:
    - If array.flags.c_contiguous → CblasRowMajor
    - If array.flags.f_contiguous → CblasColMajor
    - If neither → error (must copy to contiguous first)

    For packed/banded operations (layout_support == "column_only"), the CBLAS
    functions still have a CBLAS_ORDER parameter, but ONLY CblasColMajor is
    valid. Templates must:
    1. Always pass CblasColMajor (102)
    2. Validate input arrays are F-contiguous
    3. Copy to F-contiguous if not (or error)

    This field returns True for "column_only" to include the parameter, but
    templates must consult layout_support to determine whether runtime layout
    detection is allowed or if column-major is required.

    For Level 1 operations (layout_support == "vector"), no layout parameter
    is needed - vectors use stride parameters (incx, incy) for arbitrary access.

    Returns:
        True  - Include CBLAS_ORDER in cblas_args (any or column_only)
        False - No layout parameter needed (vector operations)
    """
    return layout_support in ("any", "column_only")
```

### Protocol-Level

```python
@registry.register("protocol_shape", Scope.PROTOCOL,
    inputs={
        "public_handles": "handles[?visibility == 'public']",
        "internal_handles": "handles[?visibility == 'internal']",
        "create_phases": "phases[?type == 'Create']",
        "consume_phases": "phases[?type == 'Consume']",
        "use_phases": "phases[?type == 'Use' || type == 'Configure']",
        "mutate_global_phases": "phases[?type == 'MutateGlobal']",
        "has_parent_child": "handles[?parent] | [0]",
    },
    doc="Classify protocol into shape category")
def derive_protocol_shape(
    public_handles,
    internal_handles,
    create_phases,
    consume_phases,
    use_phases,
    mutate_global_phases,
    has_parent_child
) -> str:
    has_public = public_handles is not None and len(public_handles) > 0
    has_internal = internal_handles is not None and len(internal_handles) > 0
    has_create = create_phases is not None and len(create_phases) > 0
    has_consume = consume_phases is not None and len(consume_phases) > 0
    has_use = use_phases is not None and len(use_phases) > 0
    has_mutate_global = mutate_global_phases is not None and len(mutate_global_phases) > 0

    # Classification per annotation-fields.md
    if not has_public:
        if has_internal:
            return "internal_workspace"
        # No handles: check for global state mutation
        if has_mutate_global:
            return "global_state"
        # Pure read with no handles, no mutation
        return "query"

    if has_create and has_consume:
        if has_parent_child is not None:
            return "session_with_children"
        return "raii_type"

    if has_create and not has_consume:
        return "leaky_handle"

    if has_use and not has_create:
        return "borrowed_handle"

    # If we have public handles but no pattern matched, this is a spec validation error.
    # QUERY is only valid when there are NO public handles. Falling through to QUERY
    # with public handles would be a semantic contradiction.
    if has_public:
        raise DerivationError(
            f"Cannot classify protocol shape: has {len(public_handles)} public handle(s) "
            f"but no matching pattern (create={has_create}, consume={has_consume}, "
            f"use={has_use}, parent_child={has_parent_child is not None})"
        )

    return "query"

@registry.register("needs_raii", Scope.PROTOCOL,
    inputs={"shape": "protocol_shape"},
    doc="Check if protocol needs RAII wrapper")
def derive_needs_raii(shape: str) -> bool:
    return shape in ("raii_type", "session_with_children")

@registry.register("needs_destroy_checked", Scope.PROTOCOL,
    inputs={
        "fallible_consume": "phases[?type == 'Consume' && may_fail && !ignore_errors] | [0]"
    },
    doc="Check if protocol needs explicit destroy_checked() method")
def derive_needs_destroy_checked(fallible_consume) -> bool:
    return fallible_consume is not None

@registry.register("needs_wrapper_lock", Scope.PROTOCOL,
    inputs={
        "needs_raii": "needs_raii",
        "language": "@target.language",
        "thread_safe_handles": "handles[?thread_safety.usage != 'single_threaded'] | [0]",
        "mutate_global_phases": "phases[?type == 'MutateGlobal']",
        "thread_config": "thread_config",
    },
    doc="Check if wrapper needs mutex for lifecycle state or global mutation safety")
def derive_needs_wrapper_lock(
    needs_raii: bool,
    language: str,
    thread_safe_handles,
    mutate_global_phases: list | None,
    thread_config: dict | None
) -> bool:
    """Determine if protocol wrapper needs a lock/mutex.

    Two cases require locking:
    1. RAII protocols with thread-safe handles in GC'd languages
    2. MutateGlobal protocols that affect process-wide state

    For MutateGlobal (e.g., openblas_set_num_threads):
    - These have no handles, so the old check would return False
    - But they mutate global state and are inherently thread-unsafe
    - We check for MutateGlobal phases and thread_config to catch these
    """
    # Case 1: RAII protocols with handles
    if needs_raii:
        if language in ("python", "java", "go"):  # GC'd languages need explicit locks
            if thread_safe_handles is not None:
                return True

    # Case 2: MutateGlobal protocols (no handles, but still need safety)
    if mutate_global_phases:
        # Check if thread_config indicates thread-unsafe global mutation
        if thread_config:
            scope = thread_config.get("scope")
            safe_when = thread_config.get("safe_when")
            # Process-global mutations that aren't always safe need locking
            if scope == "process_global" and safe_when != "always":
                return True

    return False

@registry.register("needs_global_lock", Scope.PROTOCOL,
    inputs={
        "mutate_global_phases": "phases[?type == 'MutateGlobal']",
        "thread_config": "thread_config",
        "protocol_shape": "protocol_shape",
        "handles": "handles",
    },
    doc="Check if protocol requires a global lock for thread safety")
def derive_needs_global_lock(
    mutate_global_phases: list | None,
    thread_config: dict | None,
    protocol_shape: str,
    handles: list | None
) -> bool:
    """Determine if protocol requires a process-wide global lock.

    This is separate from needs_wrapper_lock (RAII lifecycle locking).

    Returns True when EITHER:
    1. MutateGlobal case: Protocol has MutateGlobal phases with
       thread_config.scope == 'process_global' AND safe_when != 'always'
    2. Single-threaded creation case: Any handle has
       thread_safety.creation == 'single_threaded'
       (e.g., FFTW planning which is not thread-safe)

    Templates use this to generate appropriate locking code:
    - Python: threading.Lock at module level
    - Rust: std::sync::Mutex<()> or unsafe fn marker
    - Go: sync.Mutex at package level
    """
    # Case 1: Single-threaded creation (e.g., FFTW planning)
    # Any handle with creation: single_threaded needs a global lock
    if handles:
        for handle in handles:
            thread_safety = handle.get("thread_safety", {})
            if thread_safety.get("creation") == "single_threaded":
                return True

    # Case 2: MutateGlobal phases (e.g., set_num_threads)
    if protocol_shape != "global_state":
        return False

    if not mutate_global_phases:
        return False

    if not thread_config:
        # No thread_config on MutateGlobal is a spec error, but default to safe
        return True  # Assume unsafe if not specified

    scope = thread_config.get("scope")
    safe_when = thread_config.get("safe_when")

    # Thread-local mutations don't need global locks
    if scope == "thread_local":
        return False

    # Process-global mutations need lock unless always safe
    if scope == "process_global":
        return safe_when != "always"

    return False

@registry.register("is_unsafe_fn", Scope.PROTOCOL,
    inputs={
        "protocol_shape": "protocol_shape",
        "needs_global_lock": "needs_global_lock",
        "language": "@target.language",
        "locking_ownership": "thread_config.locking_ownership",
    },
    doc="Check if protocol wrapper should be marked unsafe (Rust/Zig)")
def derive_is_unsafe_fn(
    protocol_shape: str,
    needs_global_lock: bool,
    language: str,
    locking_ownership: str | None
) -> bool:
    """Determine if generated function should be marked unsafe.

    In Rust and Zig, MutateGlobal functions that affect process-wide state
    should be marked `unsafe fn` to require explicit acknowledgment.

    CRITICAL: The locking_ownership field distinguishes two models:
    - internal: Wrapper generates the lock → function is SAFE
    - external: Caller must synchronize → function is UNSAFE

    When locking_ownership is "internal", the wrapper handles synchronization
    internally (e.g., via lazy_static Mutex), so the exposed API is thread-safe
    and should NOT be marked unsafe.

    When locking_ownership is "external" (or not specified, for backward
    compatibility), the caller is responsible for synchronization, and the
    function should be marked unsafe.
    """
    if language not in ("rust", "zig"):
        return False

    if protocol_shape != "global_state":
        return False

    if not needs_global_lock:
        return False

    # Internal locking = safe API (wrapper handles synchronization)
    # External locking = unsafe API (caller responsibility)
    # Default to "external" for backward compatibility
    effective_ownership = locking_ownership or "external"
    return effective_ownership == "external"

@registry.register("has_internal_handles", Scope.PROTOCOL,
    inputs={"internal": "handles[?visibility == 'internal'] | [0]"},
    doc="Check if protocol has internal handles")
def derive_has_internal_handles(internal) -> bool:
    return internal is not None

@registry.register("public_handles", Scope.PROTOCOL,
    inputs={"handles": "handles[?visibility == 'public']"},
    doc="List of handles exposed in the public API")
def derive_public_handles(handles) -> list:
    return handles or []

@registry.register("error_modes", Scope.PROTOCOL,
    inputs={"fallible_phases": "phases[?may_fail]"},
    doc="Collected failure modes across all fallible phases")
def derive_error_modes(fallible_phases) -> list:
    if not fallible_phases:
        return []
    modes = []
    for phase in fallible_phases:
        mode = phase.get("failure_mode")
        if mode and mode not in modes:
            modes.append(mode)
    return modes
```

### Method-Level

Method derivations use `@resolved.` to access pre-resolved operation references:

```python
@registry.register("preconditions_facts", Scope.METHOD,
    inputs={
        "declared": "preconditions",            # From spec/array.yml
    },
    doc="Build precondition facts from method spec")
def derive_preconditions_facts(declared: list) -> list:
    """Convert declared preconditions to renderable facts."""
    facts = []
    for precond in (declared or []):
        facts.append({
            "fact": precond["type"],
            **precond.get("args", {}),
        })
    return facts


@registry.register("method_params", Scope.METHOD,
    inputs={"params": "params"},
    doc="Build parameter facts from method spec")
def derive_method_params(params: list) -> list:
    """Convert method parameters to renderable facts."""
    return [
        {
            "name": p["name"],
            "kind": p.get("kind", "array"),
            "dtype_constraint": p.get("dtype_constraint"),
            "optional": p.get("optional", False),
            "default": p.get("default"),
        }
        for p in (params or [])
    ]


@registry.register("result_facts", Scope.METHOD,
    inputs={"result": "result"},
    doc="Build result facts from method spec")
def derive_result_facts(result: dict) -> dict:
    return {
        "kind": result.get("kind", "void"),
        "dtype_from": result.get("dtype_from"),
        "expr": result.get("expr"),
        "elements": result.get("elements"),
    }


@registry.register("blas_op", Scope.METHOD,
    inputs={"operation": "@resolved.operation"},
    doc="Build BLAS operation mapping from resolved operation")
def derive_blas_op(operation: dict | None) -> dict | None:
    if not operation:
        return None

    variants = operation.get("variants", {})
    return {
        "name": operation["name"],
        "f32": next((v for v in variants.values() if v.get("dtype") == "f32"), None),
        "f64": next((v for v in variants.values() if v.get("dtype") == "f64"), None),
        "c64": next((v for v in variants.values() if v.get("dtype") == "c64"), None),
        "c128": next((v for v in variants.values() if v.get("dtype") == "c128"), None),
        "arg_map": operation.get("arg_map"),
    }


@registry.register("call_pattern", Scope.METHOD,
    inputs={
        "name": "name",
        "operation": "@resolved.operation",
        "call_style": "@target.binding.call_style",
    },
    doc="Determine how Array layer calls BLAS layer")
def derive_call_pattern(name: str, operation: dict | None, call_style: str) -> dict:
    # View methods have no backing operation - no BLAS call needed
    if operation is None:
        return {
            "style": "view_method",
            "needs_dispatch": False,
        }

    return {
        "style": call_style or "wrapped",
        "needs_dispatch": (call_style != "generic_dispatch"),
        "dispatcher_name": name,
        "dispatcher_module": "blas",
    }


### Form-Producing Derivations

Derivations that produce semantic forms (the code model) follow a specific pattern and are critical to the stencil architecture.

#### Registration Pattern

```python
@registry.register("method_body", Scope.METHOD, inputs={
    "variant": "@resolved.variant",
    "params": "params",
    "result": "result_facts",
    "substrate": "@target.substrate",
})
def derive_method_body(variant: dict, params: list, result: dict, substrate: dict) -> dict:
    """Produce the semantic form tree for a method body.

    Returns a paradigm-neutral form (typically sequence_form) that will be
    lowered to paradigm-specific forms by Form Lowering (Stage 4.5).
    """
    forms = []
    # ... build form tree from variant facts
    return {"kind": "sequence_form", "forms": forms}
```

#### Form Derivation Requirements

Form derivations MUST:

1. **Return dict with `kind` key** identifying the form type (e.g., `bind_form`, `invoke_form`, `sequence_form`)
2. **Use only pre-computed facts** from inputs - no operation name switching
3. **Produce paradigm-neutral forms** - lowering to paradigm-specific forms happens in Stage 4.5

Form derivations MUST NOT:

1. Switch on `paradigm` or target language (Form Lowering handles this)
2. Produce language-specific syntax strings (stencils handle this)
3. Reference operation names in conditionals (violates core invariant)

#### Standard Form-Producing Derivations

| Field | Scope | Inputs | Output Form |
|-------|-------|--------|-------------|
| `method_body` | METHOD | variant, params, result | `sequence_form` containing method implementation |
| `ffi_arguments` | VARIANT | params, param_groups | List of `ref_form` and `invoke_form` for FFI args |
| `yield_form` | METHOD | result_facts | `yield_form` with appropriate wrapper |
| `guard_forms` | METHOD | preconditions_facts | List of `guard_form` for precondition checks |

#### Paradigm-Aware Lowering Derivation

The `lowered_body` derivation runs during Form Lowering (Stage 4.5) and transforms generic forms to paradigm-specific forms:

```python
@registry.register("lowered_body", Scope.METHOD,
    phase=DerivationPhase.FORM_LOWERING,
    inputs={"body": "method_body", "paradigm": "@target.paradigm"})
def lower_body_for_paradigm(body: dict, paradigm: str) -> dict:
    """Lower paradigm-neutral forms to paradigm-specific forms.

    This derivation runs in Form Lowering (Stage 4.5), after Re-Enrichment.
    Stencils receive the lowered forms and perform pure formatting.
    """
    if body["kind"] != "sequence_form":
        return body

    if paradigm == "algol":
        return {
            "kind": "block_form",
            "statements": body["forms"],
            "has_braces": False
        }
    elif paradigm == "lisp":
        # ... extract bindings into let_form ...
        return {"kind": "let_form", "bindings": bindings, "body": body_form}
    else:
        return body
```

**Cross-reference:** See `stencils.md` section "The Semantic Form Model" for the complete form schema, and `pipeline.md` for Form Lowering stage details.

---

### View Method Handling

Methods with `operation: null` are **view methods** - they manipulate array metadata without calling BLAS/LAPACK. Examples: `shape()`, `transpose()`, `copy()`, `reshape()`.

Derivations MUST handle null operation gracefully:

#### Derived Field Values for View Methods

| Field | Value when `operation` is null | Rationale |
|-------|-------------------------------|-----------|
| `blas_op` | `null` | No BLAS call to make |
| `call_pattern` | `{"style": "view_method", "needs_dispatch": false}` | Special style for templates |
| `preconditions_facts` | Derived from `method.preconditions` | Method may have its own preconditions |
| `result_facts` | Derived from `method.result` | Method specifies its return type |
| `method_params` | Derived from `method.params` | Method specifies its parameters |

#### Template Usage

Templates MUST check `call_pattern.style` before rendering BLAS calls:

```jinja2
{% if method.call_pattern.style == "view_method" %}
    {# No BLAS call - render array manipulation logic #}
    {{ render_view_method(method) }}
{% else %}
    {# Normal BLAS-backed method #}
    {{ render_blas_call(method) }}
{% endif %}
```

Alternatively, check `blas_op`:

```jinja2
{% if method.blas_op is not none %}
    {{ render_blas_call(method.blas_op) }}
{% else %}
    {{ render_view_method(method) }}
{% endif %}
```

Both patterns are valid. The `call_pattern.style` check is more explicit about intent.

#### Validation

A method MUST have EITHER:
- `operation` reference (backed by BLAS/LAPACK operation), OR
- `operation: null` with explicit `result` specification (view method)

A method with `operation: null` and no `result` is invalid - the loader SHOULD reject it.

---

### Availability-Aware Derivations (Stage 4: Re-Enrichment)

Some derived fields depend on **availability information** computed in Stage 3. These derivations run AFTER the main Stage 3 availability computation but BEFORE rendering. They are registered in the same registry but executed in a separate pass.

**Why this matters:** Fields like `call_pattern` are computed in Stage 2, but some languages (e.g., Rust with trait generics) need to know which variants are available to decide code shape (e.g., whether to split traits). Without this, templates would have to compute this logic themselves, violating "templates don't compute."

**Execution order:**
```
Stage 2 (Enrichment) → Stage 3 (Availability) → Stage 4 (Re-Enrichment) → Stage 5 (Rendering)
```

```python
@registry.register("effective_call_pattern", Scope.METHOD,
    inputs={
        "call_pattern": "call_pattern",
        "availability": "availability",
    },
    phase=DerivationPhase.POST_AVAILABILITY,  # Runs in Stage 4: Re-Enrichment
    doc="Refine call_pattern with dtype coverage information")
def derive_effective_call_pattern(
    call_pattern: dict,
    availability: dict,
) -> dict:
    """Compute final call pattern accounting for partial availability.

    Adds dtype_coverage field indicating how templates should handle
    type parameterization. This is language-agnostic; templates decide
    how to render based on coverage mode.
    """
    result = dict(call_pattern)  # Copy base pattern

    if availability["status"] == "unavailable":
        result["dtype_coverage"] = "none"
        result["available_dtypes"] = []
        result["unavailable_dtypes"] = None
        return result

    available = availability.get("available_variants", [])
    unavailable = availability.get("unavailable_variants", [])

    # Extract dtypes from variant names
    # Variant names follow pattern: op_dtype (e.g., "dot_f32", "gemm_c64")
    # Or single-letter prefix: "sdot" → f32, "ddot" → f64, etc.
    available_dtypes = [_extract_dtype(v) for v in available]
    unavailable_dtypes = [_extract_dtype(v["name"]) for v in unavailable] if unavailable else []

    if not unavailable_dtypes:
        coverage = "full"
    elif len(available_dtypes) == 1:
        coverage = "single"
    else:
        coverage = "partial"

    result["dtype_coverage"] = coverage
    result["available_dtypes"] = available_dtypes
    result["unavailable_dtypes"] = unavailable_dtypes if unavailable_dtypes else None

    return result


def _extract_dtype(variant_name: str) -> str:
    """Extract dtype from variant name.

    Handles both naming conventions:
    - Suffixed: "dot_f32" → "f32", "gemm_c128" → "c128"
    - BLAS-prefixed: "sdot" → "f32", "ddot" → "f64", "cdot" → "c64", "zdot" → "c128"
    """
    BLAS_PREFIX_MAP = {"s": "f32", "d": "f64", "c": "c64", "z": "c128"}

    if "_" in variant_name:
        return variant_name.split("_")[-1]

    # BLAS single-letter prefix convention
    prefix = variant_name[0].lower()
    return BLAS_PREFIX_MAP.get(prefix, prefix)
```

#### `dtype_coverage` Values

| Value | Meaning | When |
|-------|---------|------|
| `"full"` | All dtypes available | No unavailable variants |
| `"partial"` | Some dtypes available | 2+ available, 1+ unavailable |
| `"single"` | Only one dtype available | Exactly 1 available |
| `"none"` | No dtypes available | Method unavailable |

#### Template Usage by Language

**Rust (monomorphization via traits):**

```jinja2
{% if method.effective_call_pattern.dtype_coverage == "full" %}
    {# All dtypes: use standard BlasFloat trait #}
    pub trait {{ op_name }}<T: BlasFloat> {
        fn {{ method_name }}(&self, ...) -> T;
    }
{% elif method.effective_call_pattern.dtype_coverage == "partial" %}
    {# Partial: generate capability trait with only available types #}
    pub trait {{ op_name }}Capable: Copy {}
    {% for dtype in method.effective_call_pattern.available_dtypes %}
    impl {{ op_name }}Capable for {{ target.substrate.type_mappings[dtype] }} {}
    {% endfor %}

    pub trait {{ op_name }}<T: {{ op_name }}Capable> {
        fn {{ method_name }}(&self, ...) -> T;
    }
{% elif method.effective_call_pattern.dtype_coverage == "single" %}
    {# Single dtype: no generic needed, impl directly #}
    impl Array<{{ target.substrate.type_mappings[method.effective_call_pattern.available_dtypes[0]] }}> {
        pub fn {{ method_name }}(&self, ...) -> {{ return_type }} { ... }
    }
{% endif %}
```

**Go (type constraints):**

```jinja2
{% if method.effective_call_pattern.dtype_coverage == "full" %}
type {{ op_name }}Float interface { ~float32 | ~float64 | ~complex64 | ~complex128 }
{% elif method.effective_call_pattern.dtype_coverage == "partial" %}
type {{ op_name }}Float interface { {% for dtype in method.effective_call_pattern.available_dtypes %}~{{ target.substrate.type_mappings[dtype] }}{% if not loop.last %} | {% endif %}{% endfor %} }
{% elif method.effective_call_pattern.dtype_coverage == "single" %}
{# No generic constraint needed #}
func {{ op_name }}(x, y []{{ target.substrate.type_mappings[method.effective_call_pattern.available_dtypes[0]] }}) {{ return_type }} { ... }
{% endif %}
```

**Zig (comptime):**

```jinja2
{% if method.effective_call_pattern.dtype_coverage == "full" %}
pub fn {{ method_name }}(comptime T: type, ...) T {
    comptime { if (!isBlasFloat(T)) @compileError("unsupported type"); }
    ...
}
{% elif method.effective_call_pattern.dtype_coverage == "partial" %}
fn is{{ op_name }}Supported(comptime T: type) bool {
    return {% for dtype in method.effective_call_pattern.available_dtypes %}T == {{ target.substrate.type_mappings[dtype] }}{% if not loop.last %} or {% endif %}{% endfor %};
}

pub fn {{ method_name }}(comptime T: type, ...) T {
    comptime { if (!is{{ op_name }}Supported(T)) @compileError("type not supported by backend"); }
    ...
}
{% elif method.effective_call_pattern.dtype_coverage == "single" %}
pub fn {{ method_name }}(...) {{ target.substrate.type_mappings[method.effective_call_pattern.available_dtypes[0]] }} { ... }
{% endif %}
```

**Python (runtime check):**

```jinja2
{% if method.effective_call_pattern.dtype_coverage != "full" %}
_{{ op_name }}_SUPPORTED = { {% for dtype in method.effective_call_pattern.available_dtypes %}np.{{ target.substrate.type_mappings[dtype] }}{% if not loop.last %}, {% endif %}{% endfor %} }
{% endif %}

def {{ method_name }}(self, ...):
    {% if method.effective_call_pattern.dtype_coverage != "full" %}
    if self.dtype not in _{{ op_name }}_SUPPORTED:
        raise TypeError(f"{{ method_name }}: unsupported dtype {{self.dtype}}, supported: {_{{ op_name }}_SUPPORTED}")
    {% endif %}
    ...
```

**Java/C (method omission):**

```jinja2
{# Only generate methods for available dtypes #}
{% for dtype in method.effective_call_pattern.available_dtypes %}
{{ render_method_for_dtype(method, dtype) }}
{% endfor %}
{# Unavailable dtypes simply have no method generated #}
```

**Key principle:** The `dtype_coverage` field is language-agnostic. Templates decide rendering strategy based on coverage mode and language idioms. No language-specific logic in derivations.

**Registry execution:**

Stage 2 enrichment follows the Full Enrichment Traversal algorithm (see above).

#### Post-Availability Re-Enrichment

Stage 4 (Re-Enrichment) runs after availability has been computed, to compute fields that depend on availability status.

For a spec `S` and target `T`, the algorithm MUST:

1. **Collect** all derivations with `phase == POST_AVAILABILITY`

2. **For each** scope in order `DTYPE → PROTOCOL → OPERATION → VARIANT → METHOD`:
   - **For each** entity `E` of that scope in `S`:
     - Create enrichment context `C` (same rules as Full Enrichment Traversal)
     - **For each** POST_AVAILABILITY derivation `D` in this scope:
       - Gather inputs by resolving `D.inputs` against `E` and `C`
       - Compute: `E[D.name] = D.compute(**inputs)`

3. **Return** the re-enriched spec `S`

**Invariants:**
- POST_AVAILABILITY derivations MAY access `availability` fields computed in Stage 3
- POST_AVAILABILITY derivations MUST NOT be present in YAML (same rule as CORE derivations)
- Scope ordering is identical to Stage 2 enrichment

---

## Canonical Derivation Table (Implementable Contract)

This table is the authoritative list of derivations that **must** exist in the registry for the current spec. Inputs are the JMESPath queries (with prefixes) that must be used; outputs must match the field names. Any missing derivation is a spec violation; any additional derivation must be documented.

### Operation Scope
| Field | Inputs | Failure Conditions |
|-------|--------|--------------------|
| `tier` | `level`, `module` | `level` not in {null, 1, 2, 3} → DerivationError (null with module="fft" maps to "fft", otherwise to "lapack") |
| `test_meta` | `pattern`, `variants[*].return_type`, `variants[*].params[*].role` | None (empty lists allowed) |

### Variant Scope
| Field | Inputs | Failure Conditions |
|-------|--------|--------------------|
| is_complex | dtype | None |
| is_real | dtype | None |
| 	est_shape | @parent.pattern, 
eturn_type, params[?role == 'inout_array'] \| [0] | Unknown (pattern, return_type, has_inout) combo → DerivationError |
| supported | params | None (output_scalar no longer forces false) |
| 
eeds_output_scalar_wrapper | params[?role == 'output_scalar'] \| [0], dtype, 
eturn_type | None |
| param_groups | params | None |
| cblas_args | params, param_groups | None |
  | wrapper_signature | params, dtype, return_type, @parent.tier, param_groups, params[?role == 'output_scalar'], params[?role == 'output_array'], params[?conditional_on] | None |
  | layout_support | @parent.level, @parent.layout_mode | None |
  | contiguity_requirement | @parent.level | None |
  | needs_layout_parameter | layout_support | None |
  | layout_requirement | @parent.level, params[*].role | None |
  | layout_arrays | params | None |
  | layout_policy | layout.policy, @target.binding.layout_policy, @target.substrate.layout_policy | None |
  | needs_copy_support | layout_requirement | None |
  | resolved_phase_symbols | dtype, @parent.phase_bindings | Missing symbol for phase+dtype → DerivationError |
| resolved_options | params, @annotation.option_types | None (returns empty dict if no option_types or no role=option params) |

### Protocol Scope
| Field | Inputs | Failure Conditions |
|-------|--------|--------------------|
| `protocol_shape` | `handles[?visibility == 'public']`, `handles[?visibility == 'internal']`, `phases[?type == 'Create']`, `phases[?type == 'Consume']`, `phases[?type == 'Use' || type == 'Configure']`, `handles[?parent] | [0]` | DerivationError if public handles exist but no pattern matches |
| `needs_raii` | `protocol_shape` | None |
| `needs_destroy_checked` | `phases[?type == 'Consume' && may_fail && !ignore_errors] | [0]` | None |
| `needs_wrapper_lock` | `needs_raii`, `@target.language`, `handles[?thread_safety.usage != 'single_threaded'] | [0]` | None |
| `needs_global_lock` | `phases[?type == 'MutateGlobal']`, `thread_config`, `protocol_shape`, `handles` | None (True if handles[*].thread_safety.creation == 'single_threaded' OR MutateGlobal with process_global scope) |
| `is_unsafe_fn` | `protocol_shape`, `needs_global_lock`, `@target.language`, `thread_config.locking_ownership` | None (returns False for non-Rust/Zig, True only when external locking) |
| `has_internal_handles` | `handles[?visibility == 'internal'] | [0]` | None |
| `public_handles` | `handles[?visibility == 'public']` | None |
| `error_modes` | `phases[?may_fail]` | None |

### Method Scope
| Field | Inputs | Failure Conditions |
|-------|--------|--------------------|
| `preconditions_facts` | `preconditions`, `@resolved.operation.tier` | None (empty list OK; `tier` is null for view methods) |
| `method_params` | `params` | None |
| `result_facts` | `result` | None |
| `result_shape_facts` | `result`, `method_params`, `array_method_pattern`, `broadcast_pattern` | None |
| `blas_op` | `@resolved.operation` | None (returns `null` for view methods) |
| `call_pattern` | `name`, `@resolved.operation`, `@target.binding.call_style` | None (returns `view_method` style when operation is null) |
| `view_impl_facts` | `transform`, `predicate`, `category`, `result` | None |
| `method_impl_style` | `blas_op`, `view_impl_facts` | None |
| `is_broadcast_op` | `broadcast` | None |
| `broadcast_pattern` | `params`, `broadcast` | None |
| `iteration_strategy` | `broadcast_pattern`, `@target` | None |

### Method Scope (POST_AVAILABILITY Phase - Stage 4)

These derivations run in Stage 4 (Re-Enrichment) after Stage 3 availability computation.

| Field | Inputs | Failure Conditions | Phase |
|-------|--------|--------------------| ------|
| `effective_call_pattern` | `call_pattern`, `availability` | None | POST_AVAILABILITY |

**`effective_call_pattern` output schema:**
```yaml
dtype_coverage: "full" | "partial" | "single" | "none"
available_dtypes: list[Dtype] | []   # Empty if dtype_coverage is "none"
unavailable_dtypes: list[Dtype] | null  # null if dtype_coverage is "full"
# Plus all fields from call_pattern (style, needs_dispatch, etc.)
```

**View method note:** When `@resolved.operation` is null, derivations return appropriate defaults. `view_impl_facts.transform` resolves to a runtime algorithm key from `schema/runtime.yml` based on backend layout constraints. See "View Method Handling" section above.

**Coverage invariant:** Enrichment must compute every field in this table for every entity in scope. Missing output at render time is a generation error, not a warning. New derived fields must be added to this table with inputs and failure semantics before implementation.

### Param Scope
| Field | Inputs | Failure Conditions |
|-------|--------|--------------------|
| `effective_wrapper_visibility` | `role`, `wrapper_visibility` | None |
| `is_conditional` | `conditional_on` | None |

---

## Query Validation

### Startup Schema Validation

Syntax validation catches malformed JMESPath at registration time. **Schema validation** catches typos and wrong paths at startup.

The schema validation algorithm MUST:

1. **Initialize** an empty error list `E`

2. **For each** registered derivation `D`:
   - Let `entity_schema = schema[D.scope]` (or empty dict if not found)
   - **For each** `(arg_name, query)` in `D.inputs`:
     - Check if `query` resolves against `entity_schema` and related schemas
     - **If** query doesn't match schema:
       - Append error to `E`: "derivation_name: query 'Q' doesn't match schema for scope"

3. **Return** the error list `E`

**Timing requirements:**
- Schema validation MUST run at startup (application initialization)
- Schema validation MUST NOT wait until enrichment time
- **If** validation returns non-empty error list: application SHOULD fail fast

**What schema validation catches:**
- Field names that don't exist in entity schema
- Prefix/path combinations that don't resolve to known fields
- Typos in field names (e.g., `levle` instead of `level`)

**What schema validation does NOT catch:**
- Runtime missing values (optional fields legitimately being null)
- Fields that exist in some entities but not others
- Type mismatches (validation is structural, not type-aware)

### Query Complexity Guidelines

Keep queries simple. If a query needs a comment, it's too complex.

**Good:**
```python
"params[?role == 'inout_array'] | [0]"     # First inout param or None
"@parent.pattern"                           # Parent's pattern field
"handles[*].visibility"                     # All visibility values
```

**Too complex - split the derivation or add a primitive:**
```python
# BAD: Multiple filters and projections
"variants[*].params[?role == 'output_scalar' && !for].name | [0]"

# BETTER: Add a primitive or intermediate derived field
"@parent.has_complex_output"  # Derived at OPERATION scope first
```

**Guideline:** For readability, prefer queries with at most one filter (`[?...]`) operation. Complex queries with multiple filters are allowed but discouraged - if you find yourself chaining filters, consider adding an intermediate derivation to improve clarity. This is a guideline for maintainability, not an enforced rule.

---

## Error Handling

### Error Types

```python
class RegistrationError(Exception):
    """Raised when a derivation cannot be registered.

    Causes:
    - Invalid JMESPath syntax in input query
    - Query uses prefix not valid for scope (e.g., @parent. in PROTOCOL scope)
    - Duplicate derivation name
    """
    pass


class DerivationError(Exception):
    """Raised when a derivation cannot classify its inputs.

    This is a runtime error during enrichment, not a registration error.
    """
    def __init__(self, message: str, field: str = None, inputs: dict = None):
        super().__init__(message)
        self.field = field
        self.inputs = inputs
```

### Derivation Errors

Derivations must raise `DerivationError` on unclassifiable inputs:

### Missing vs Optional Inputs

JMESPath returns `None` for missing paths. This is the expected behavior for optional inputs.

For nullable inputs with semantic meaning (like `level` for non-BLAS), None maps to a valid output:

```python
@registry.register("tier", Scope.OPERATION,
    inputs={"level": "level", "module": "module"})
def derive_tier(level: int | None, module: str | None) -> str:
    if level is None:
        if module == "fft": return "fft"  # FFT ops have no BLAS level
        return "lapack"  # LAPACK ops have no BLAS level
    if level == 1: return "vector"
    if level in (2, 3): return "matrix"
    raise DerivationError(f"Unknown level: {level}")
```

---

## Override Precedence

**Rule:** Derived fields MUST NOT be present in YAML. If a derived field is found in the input entity, enrichment raises `OverrideError`.

This enforces the Primitive/Derived distinction from `annotation-fields.md`:
- **Primitives** are declared in YAML annotations
- **Derived fields** are computed by the registry; specifying them in YAML is an error

If you need to override a computed value for a specific entity, add a new primitive field (e.g., `override_tier`) and have the derivation check for it.

---

## Traceability

### Explaining Derivations

```python
def explain(self, name: str, entity: dict, ctx: EnrichContext) -> str:
    """Explain how a field was/would be derived."""
    if name not in self._derivations:
        if name in entity:
            return f"{name} is a primitive (stated in YAML)"
        return f"{name} is unknown"

    deriv = self._derivations[name]
    inputs = self._gather_inputs(deriv, entity, ctx)

    lines = [f"{name} = {deriv.name}("]
    for arg, value in inputs.items():
        query = deriv.inputs[arg]
        lines.append(f"    {arg}={value!r},  # from: {query}")
    lines.append(")")
    lines.append(f"Rule: {deriv.doc}")

    return "\n".join(lines)
```

### Generating Documentation

```python
def document(self) -> str:
    """Generate markdown documentation of all derivations."""
    lines = ["# Derivation Reference\n"]

    for scope in Scope:
        lines.append(f"\n## {scope.value.title()} Scope\n")
        for name in self.get_order(scope):
            deriv = self._derivations[name]
            lines.append(f"### {name}\n")
            lines.append(f"**Inputs:**\n")
            for arg, query in deriv.inputs.items():
                lines.append(f"- `{arg}`: `{query}`\n")
            lines.append(f"\n**Rule:** {deriv.doc}\n")

    return "\n".join(lines)
```

---

## Evaluated Fields (Not in Registry)

The derivation registry only contains **pure** derivations.

**Evaluated fields** like `fixture.expected` are handled separately because they:
- Perform I/O (numpy calls)
- May be expensive to compute
- Have different caching semantics

See `pipeline.md` for fixture evaluation and caching.

---

## Totality Guarantees

A derivation is **total** if it produces a valid output for every valid input. The type system (see `type-system.md`) defines what "valid" means for inputs. This section documents which derivations are total and how totality is verified.

### Why Totality Matters

1. **No runtime surprises** - If schemas validate, derivations cannot fail
2. **Property-based testing** - Can exhaustively test small domains
3. **Predictable pipelines** - Enrichment stage completes or fails at load time, never mid-generation

### Totality Theorems

For each derivation, we state:
- **Domain** - The valid input space (defined by `type-system.md` enums)
- **Codomain** - The output type
- **Totality** - Whether the function is total over the domain
- **Test strategy** - How totality is verified

#### `derive_tier`

**Domain:** `(level: Level | None, module: Module | None)` where `Level = {1, 2, 3}` and `Module = {"blas", "lapack", "fft"}`
**Codomain:** `Tier = {"vector", "matrix", "lapack", "fft"}`
**Totality:** **Total** (exhaustive case analysis over valid combinations)

| level | module | Output |
|-------|--------|--------|
| `None` | `"fft"` | `"fft"` |
| `None` | `"lapack"` | `"lapack"` |
| `None` | `None` | `"lapack"` |
| `1` | any | `"vector"` |
| `2` | any | `"matrix"` |
| `3` | any | `"matrix"` |

**Test strategy:** Exhaustive over valid combinations (6 cases)

```python
@pytest.mark.parametrize("level,module,expected", [
    (None, "fft", "fft"),
    (None, "lapack", "lapack"),
    (None, None, "lapack"),
    (1, "blas", "vector"),
    (2, "blas", "matrix"),
    (3, "blas", "matrix"),
])
def test_derive_tier_exhaustive(level, module, expected):
    assert derive_tier(level, module) == expected
```

---

#### `derive_is_complex` / `derive_is_real`

**Domain:** `dtype: DType` where `DType = {"bool", "i8", "i16", "i32", "i64", "u8", "u16", "u32", "u64", "f32", "f64", "c64", "c128"}`
**Codomain:** `bool`
**Totality:** **Total** (exhaustive case analysis)

| dtype | `is_complex` | `is_real` |
|-------|--------------|-----------|
| `bool` | `False` | `True` |
| `i8` | `False` | `True` |
| `i16` | `False` | `True` |
| `i32` | `False` | `True` |
| `i64` | `False` | `True` |
| `u8` | `False` | `True` |
| `u16` | `False` | `True` |
| `u32` | `False` | `True` |
| `u64` | `False` | `True` |
| `f32` | `False` | `True` |
| `f64` | `False` | `True` |
| `c64` | `True` | `False` |
| `c128` | `True` | `False` |

**Invariant:** `is_complex(d) XOR is_real(d)` for all `d` in `DType`

**Test strategy:** Exhaustive (12 inputs each)

---

#### `derive_test_shape`

**Domain:** `(pattern: OperationPattern, return_type: ReturnType, has_inout: bool)`
**Codomain:** `TestShape`
**Totality:** **Total over valid combinations** (see table below)

Valid input combinations and their outputs:

| Pattern | Return Type Category | has_inout | Output |
|---------|---------------------|-----------|--------|
| `reduction` | float (float, double) | any | `scalar_reduction` |
| `reduction` | index (size_t, int) | any | `index_reduction` |
| `reduction` | void | any | `scalar_no_return` |
| `transform` | any | `True` | `inplace_vector` |
| `transform` | any | `False` | `vector_copy` |
| `inplace_update` | any | any | `inplace_vector` |
| `copy` | any | any | `vector_copy` |
| `matrix_vector` | any | any | `matrix_vector` |
| `matrix_matrix` | any | any | `matrix_multiply` |
| `solve` | any | any | `linear_solve` |
| `factorization` | any | any | `factorization` |
| `decomposition` | any | any | `factorization` |

**Domain size:** ~50 valid combinations

**Test strategy:** Exhaustive enumeration of valid combinations

```python
VALID_COMBINATIONS = [
    ("reduction", "float", False, "scalar_reduction"),
    ("reduction", "double", False, "scalar_reduction"),
    ("reduction", "size_t", False, "index_reduction"),
    ("reduction", "int", False, "index_reduction"),
    ("reduction", "void", False, "scalar_no_return"),
    ("transform", "void", True, "inplace_vector"),
    ("transform", "void", False, "vector_copy"),
    # ... all other combinations
]

@pytest.mark.parametrize("pattern,return_type,has_inout,expected", VALID_COMBINATIONS)
def test_derive_test_shape_exhaustive(pattern, return_type, has_inout, expected):
    assert derive_test_shape(pattern, return_type, has_inout) == expected
```

---

#### `derive_protocol_shape`

**Domain:** All valid protocol configurations (handles, phases, parent-child relationships)
**Codomain:** `ProtocolShape = {"query", "global_state", "raii_type", "internal_workspace", "session_with_children", "leaky_handle", "borrowed_handle"}`
**Totality:** **Partial** (raises `DerivationError` for invalid configurations)

The classification algorithm has explicit handling for all meaningful combinations:

- **No public handles**: Returns `"query"` (pure read), `"global_state"` (mutation), or `"internal_workspace"` (internal handles only)
- **Public handles with Create+Consume**: Returns `"raii_type"` or `"session_with_children"` (if parent-child)
- **Public handles with Create only**: Returns `"leaky_handle"`
- **Public handles with Use only**: Returns `"borrowed_handle"`

**Error condition:** If public handles exist but no pattern matches (e.g., public handles with no phases, or Consume without Create), raises `DerivationError`. This is intentional: `"query"` is semantically defined as "no handles, pure read" - returning it for a protocol WITH handles would be a contradiction. The error surfaces invalid protocol annotations early.

**Test strategy:** Property-based testing with explicit error case handling

```python
from hypothesis import given, strategies as st
import pytest

@given(
    public_handles=st.lists(st.just({"name": "H", "visibility": "public"}), max_size=3),
    has_create=st.booleans(),
    has_consume=st.booleans(),
    has_use=st.booleans(),
    has_parent_child=st.booleans()
)
def test_derive_protocol_shape(public_handles, has_create, has_consume, has_use, has_parent_child):
    has_public = len(public_handles) > 0

    # Determine if this combination should raise an error
    should_error = has_public and not (
        (has_create and has_consume) or  # raii_type / session_with_children
        (has_create and not has_consume) or  # leaky_handle
        (has_use and not has_create)  # borrowed_handle
    )

    if should_error:
        with pytest.raises(DerivationError):
            derive_protocol_shape(
                public_handles=public_handles if public_handles else None,
                internal_handles=None,
                create_phases=[{}] if has_create else None,
                consume_phases=[{}] if has_consume else None,
                use_phases=[{}] if has_use else None,
                mutate_global_phases=None,
                has_parent_child={"parent": "X"} if has_parent_child else None
            )
    else:
        result = derive_protocol_shape(
            public_handles=public_handles if public_handles else None,
            internal_handles=None,
            create_phases=[{}] if has_create else None,
            consume_phases=[{}] if has_consume else None,
            use_phases=[{}] if has_use else None,
            mutate_global_phases=None,
            has_parent_child={"parent": "X"} if has_parent_child else None
        )
        assert result in VALID_PROTOCOL_SHAPES
```

---

#### `derive_supported`

**Domain:** `params: list[Param]`
**Codomain:** `bool`
**Totality:** **Total** (always returns `True` or `False`)

The derivation may conservatively return `False` for patterns the standard templates cannot render, but the presence of an `output_scalar` parameter alone does **not** force `False` (those are handled by `needs_output_scalar_wrapper`).

---

#### Other Derivations

| Derivation | Totality | Notes |
|------------|----------|-------|
| `derive_param_groups` | Total | Returns dict (empty if no params) |
| `derive_cblas_args` | Total | Returns list (empty if no params) |
| `derive_wrapper_signature` | Total | Returns dict with derived values |
| `derive_needs_output_scalar_wrapper` | Total | Flags complex-return-via-pointer pattern |
| `derive_layout_support` | Total | Returns `"column_only"` for packed/banded, `"any"` for Level 2/3 standard, `"vector"` for Level 1 |
| `derive_contiguity_requirement` | Total | Returns `"major_dimension"` for Level 2/3, `"none"` for Level 1 |
| `derive_needs_layout_parameter` | Total | Boolean: true when layout_support is `"any"` or `"column_only"` |
| `derive_needs_raii` | Total | Boolean from protocol_shape |
| `derive_needs_destroy_checked` | Total | Boolean from phase analysis |
| `derive_needs_wrapper_lock` | Total | Boolean from multiple inputs |
| `derive_has_internal_handles` | Total | Boolean from handle visibility |
| `derive_public_handles` | Total | Returns filtered list |
| `derive_error_modes` | Total | Returns collected list |
| `derive_preconditions_facts` | Total | Returns list (empty if none) |
| `derive_method_params` | Total | Returns list |
| `derive_result_facts` | Total | Returns dict |
| `derive_result_shape_facts` | Total | Returns dict |
| `derive_blas_op` | Total | Returns dict or `null` |
| `derive_call_pattern` | Total | Returns dict |

### Partial Functions and Schema Validation

One derivation can fail: `derive_test_shape`. It fails only when inputs violate the type system:

- `derive_tier` is **total** over `(level: {None, 1, 2, 3}, module: {None, "blas", "lapack", "fft"})` - level=None with module="fft" maps to "fft", otherwise to "lapack"
- `derive_test_shape` fails for invalid `(pattern, return_type, has_inout)` combinations

**Key insight:** `derive_test_shape` is a partial function over untyped inputs but total over typed inputs. Schema validation ensures inputs are typed before derivations run.

### Testing Strategy Summary

| Domain Size | Strategy |
|-------------|----------|
| 1-10 | Exhaustive |
| 10-100 | Exhaustive enumeration |
| 100-1000 | Property-based with bounded exhaustive |
| Unbounded | Property-based with shrinking |

For domain sizes under 1000, exhaustive testing is preferred because it provides proof of totality. Property-based testing is used for larger domains where exhaustive testing is impractical.

---

## Cross-References

- `type-system.md` - Enum definitions that constrain derivation domains
- `annotation-fields.md` - Canonical list of all fields and their JMESPath queries
- `entities.md` - Entity model including Method entity
- `pipeline.md` - Where enrichment runs, method reference resolution, fixture caching
- `facts.md` - METHOD scope derivations catalog (preconditions, blas_op, call_pattern)
- `error-model.md` - Error handling patterns
- `protocol-algebra.md` - Protocol shape definitions
- [JMESPath specification](https://jmespath.org/) - Query language reference
