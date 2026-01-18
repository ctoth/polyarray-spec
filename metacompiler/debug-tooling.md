# Debug Tooling and CLI Commands

**Status:** Normative
**Version:** 0.9-candidate

This document specifies the debug and inspection commands for the Polyarray metacompiler. These tools are CRITICAL for developer experience when working with the derivation pipeline.

---

## Conformance Requirements

This specification uses RFC 2119 terminology:
- **REQUIRED**: Implementations MUST provide this functionality
- **RECOMMENDED**: Implementations SHOULD provide this functionality

### Required Commands (MUST implement)
- `polyarray inspect` - Essential for debugging enrichment issues
- `polyarray trace` - Essential for understanding derivation chains
- `polyarray validate` - Essential for CI integration and error reporting

### Recommended Commands (SHOULD implement)
- `polyarray list-fields` - Useful reference but not essential for debugging
- `polyarray diff` - Useful for multi-backend development
- `polyarray graph` - Useful for understanding dependencies, can be deferred

### Additional Commands
- `polyarray fixtures` - Inspect evaluated test fixtures
- `polyarray backend` - Inspect backend configuration
- `polyarray providers` - List and inspect module providers
- `polyarray presets` - List and inspect build presets
- `polyarray package` - Resolve and display package specifications

Implementations that omit RECOMMENDED commands MUST document the omission.

---

## Overview

The metacompiler transforms YAML specifications through six stages (Load → Enrich → Availability → Re-Enrich → Form Lowering → Render). Debugging derivation logic, understanding why a field has a specific value, and tracing errors through the pipeline requires specialized tooling.

**Design principle:** Make the invisible visible. Every transformation should be inspectable.

---

## Debug CLI Commands

All debug commands are invoked via `polyarray <command>` and operate on the enriched IR without performing full generation.

### `polyarray inspect <operation> [variant]` (REQUIRED)

**Purpose:** Dump the fully enriched IR for an operation or specific variant.

**Usage:**
```bash
# Inspect entire operation with all variants
polyarray inspect dot --backend openblas

# Inspect specific variant
polyarray inspect dot sdot --backend openblas

# With output format options
polyarray inspect gemm --backend mkl --format json
polyarray inspect gemm --backend mkl --format yaml  # default
polyarray inspect gemm --backend mkl --format pretty  # human-readable tree

# Inspect a view transform definition
polyarray inspect slice_along_axis --scope view_transform --backend openblas
```

**Output format (YAML example):**
```yaml
operation:
  name: dot
  level: 1
  pattern: reduction
  # Primitive fields from annotations
  matrix_shape: null

  # Derived fields (marked with comment)
  tier: vector  # derived from level=1
  bench_complexity: linear  # derived from pattern metadata
  bench_dimensions: [n]  # derived from pattern metadata
  bench_size_progression: [64, 256, 1024, 4096, 16384, 65536, 262144, 1048576]  # from pattern metadata
  bench_flops_formula: "2 * n"  # derived from pattern metadata
  test_meta:    # derived from variants
    pattern: reduction
    has_output_array: false
    returns_scalar: true

  variants:
    sdot:
      name: cblas_sdot
      dtype: f32
      c_name: cblas_sdot
      return_type: float

      # Primitive fields
      params:
        n: {name: n, type: int, role: dimension, for: x}
        x: {name: x, type: "float*", role: input_array}
        incx: {name: incx, type: int, role: stride, for: x}
        y: {name: y, type: "float*", role: input_array}
        incy: {name: incy, type: int, role: stride, for: y}

      # Derived fields
      supported: true  # derived from params (no output_scalar role)
      is_complex: false  # derived from dtype
      is_real: true  # derived from dtype
      test_shape: scalar_reduction  # derived from pattern + return_type

      param_groups:  # derived from params
        dimension: [n]
        input_array: [x, y]
        stride: [incx, incy]

      cblas_args:  # derived from param_groups
        - {name: n, type: int, role: dimension}
        - {name: x, type: "float*", role: input_array}
        - {name: incx, type: int, role: stride}
        - {name: y, type: "float*", role: input_array}
        - {name: incy, type: int, role: stride}

      wrapper_signature:  # derived from params + tier
        dtype: f32
        tier: vector
        params:
          - {name: x, role: input_array, type: "float*"}
          - {name: y, role: input_array, type: "float*"}
        hidden_count: 3
```

**JSON format:**
```bash
polyarray inspect dot sdot --backend openblas --format json > dot_sdot.json
```

Produces machine-readable JSON for programmatic inspection or comparison.

**Pretty format (human-readable tree):**
```
Operation: dot
├─ [P] name: "dot"
├─ [P] level: 1
├─ [P] pattern: "reduction"
├─ [D] tier: "vector" (from level=1)
├─ [D] bench_complexity: "linear" (from pattern metadata)
├─ [D] bench_dimensions: ["n"] (from pattern metadata)
├─ [D] bench_flops_formula: "2 * n" (from pattern metadata)
└─ [D] test_meta: {...}

Variant: sdot
├─ [P] dtype: "f32"
├─ [P] return_type: "float"
├─ [D] supported: true
├─ [D] is_complex: false
├─ [D] test_shape: "scalar_reduction" (from pattern="reduction", return_type="float")
└─ [D] param_groups: {dimension: [n], input_array: [x, y], stride: [incx, incy]}

Legend: [P] = Primitive (stated in YAML), [D] = Derived (computed)
```

**Implementation notes:**
- Runs Load + Enrich stages only (no Availability or Rendering)
- Annotates each field with its source (primitive vs derived)
- Includes JMESPath queries used for derivations (in verbose mode)
- Exit code 0 on success, 1 if operation not found, 2 if backend missing

**Options:**
```
--backend NAME        Backend to use for enrichment (default: openblas)
--language NAME       Language for target context (default: python)
--binding NAME        Binding for target context (default: ctypes)
--format FORMAT       Output format: yaml (default), json, pretty
--show-queries        Include JMESPath queries for derived fields
                      In JSON format: adds "_query" suffix fields (e.g., "tier_query": "level")
                      In YAML format: adds inline comments
                      In pretty format: shows queries in tree structure
--scope SCOPE         Filter to specific scope: operation, variant, method, protocol, view_transform
--fields FIELD,...    Only show specific fields (comma-separated)
--availability        Show availability status for all variants of an operation
```

---

### `polyarray trace <operation> <field> [variant]` (REQUIRED)

**Purpose:** Show the complete derivation chain for a specific field, including all intermediate values.

**Usage:**
```bash
# Trace operation-level field
polyarray trace dot tier --backend openblas

# Trace variant-level field
polyarray trace dot test_shape sdot --backend openblas

# Trace method-level field
polyarray trace --method dot blas_op --backend openblas

# Trace view-transform derived fields
polyarray trace --scope view_transform slice_along_axis algorithm_key --backend openblas
```

**Output example (operation-level field):**
```
Tracing: dot.tier

Derivation: derive_tier (OPERATION scope)
  Registered in: derivation_registry.py:253
  Documentation: "Derive operation tier from BLAS level"

Input resolution:
  level: "level"
    └─> Resolved to: 1 (primitive field)

Function signature:
  derive_tier(level: int) -> str

Execution:
  level = 1

  if level == 1:
      return "vector"  ← TAKEN
  elif level in (2, 3):
      return "matrix"
  else:
      raise DerivationError(...)

Result: "vector"

Used by (downstream derivations):
  - wrapper_signature (VARIANT scope): uses @parent.tier
  - call_pattern (METHOD scope): indirectly via operation reference
```

**Output example (variant-level field with dependency chain):**
```
Tracing: dot.test_shape (variant: sdot)

Derivation: derive_test_shape (VARIANT scope)
  Registered in: derivation_registry.py:631
  Documentation: "Derive test shape from pattern and signature"

Input resolution:
  pattern: "@parent.pattern"
    └─> Resolved from parent (operation.dot): "reduction" (primitive)

  return_type: "return_type"
    └─> Resolved to: "float" (primitive field)

  has_inout: "params[?role == 'inout_array'] | [0]"
    └─> JMESPath query on: {n: {...}, x: {...}, incx: {...}, y: {...}, incy: {...}}
    └─> Filter result: []
    └─> First element: None

Function signature:
  derive_test_shape(pattern: str, return_type: str, has_inout) -> str

Execution:
  pattern = "reduction"
  return_type = "float"
  has_inout = None

  if pattern == "reduction":
      if return_type in ("float", "double", "float32", "float64"):
          return "scalar_reduction"  ← TAKEN
      elif return_type in ("size_t", "int"):
          return "index_reduction"
      # ...

Result: "scalar_reduction"

Used by (downstream derivations):
  - test generation templates (not tracked by registry)
```

**Dependency graph mode:**
```bash
polyarray trace dot tier --graph
```

Shows ASCII dependency graph:
```
level (primitive)
  │
  ├─> tier (derive_tier)
  │     │
  │     └─> wrapper_signature (derive_wrapper_signature)
  │           │
  │           └─> (used in rendering)
  │
  └─> test_meta (derive_test_meta)
        │
        └─> (used in test generation)
```

**Implementation notes:**
- Intercepts derivation execution to capture intermediate values
- Shows exact control flow path taken in derivation function
- Highlights which branch was executed
- Lists all downstream derivations that depend on this field
- Exit code 0 on success, 1 if field not found, 2 if not a derived field

**Options:**
```
--backend NAME        Backend to use for enrichment (default: openblas)
--language NAME       Language for target context (default: python)
--binding NAME        Binding for target context (default: ctypes)
--method NAME         Trace method-level field instead of operation
--graph               Show dependency graph instead of execution trace
--all-variants        Show trace for all variants (variant-level fields only)
--phase PHASE         Derivation phase to trace: core (default) or post
--values              Show resolved input values for the target derivation
--verbose             Include full query resolution details
```

---

### `polyarray validate [--verbose]` (REQUIRED)

**Purpose:** Run all validation stages and report what passed/failed at each checkpoint.

**Usage:**
```bash
# Standard validation
polyarray validate --backend openblas --lang rust

# Verbose mode with detailed diagnostics
polyarray validate --backend openblas --lang rust --verbose

# Validate all backends × all languages
polyarray validate --all

# Check specific validation stage
polyarray validate --stage enrich --backend openblas
```

**Output (standard mode):**
```
Polyarray Metacompiler Validation

Stage 1: Loading
  ✓ Loaded annotations: cblas_level1.yml (23 operations)
  ✓ Loaded annotations: cblas_level2.yml (15 operations)
  ✓ Loaded annotations: cblas_level3.yml (9 operations)
  ✓ Loaded protocols: 3 protocols
  ✓ Loaded backend: openblas
  ✓ Loaded language: rust
  ✓ Schema validation passed
  ✓ Reference resolution: 47 operations, 0 dangling references

Stage 2: Enrichment
  ✓ Protocol enrichment: 3 protocols, 18 derived fields
  ✓ Operation enrichment: 47 operations, 94 derived fields
  ✓ Variant enrichment: 188 variants, 1128 derived fields
  ✓ Method enrichment: 32 methods, 160 derived fields
  ✓ No derivation errors
  ✓ Fixture evaluation: 188 fixtures (142 from cache)

Stage 3: Availability
  ✓ Computed availability for 188 variants

  Summary:
    Available:   180 variants (95.7%)
    Degraded:      4 variants (2.1%)
    Unavailable:   4 variants (2.1%)

  Breakdown by reason:
    backend_missing:       4
    binding_limited:       0
    platform_unsupported:  0
    dtype_unsupported:     4 (f16 → degraded)
    variant_unsupported:   0
    manual_override:       0

  ✓ Method availability: 32 methods
    Available: 30, Partial: 0, Unavailable: 2

Stage 5: Rendering (dry-run)
  ✓ Templates loaded: 12 templates
  ✓ Template syntax check passed
  ✓ Context validation passed
  ✓ No undefined variables

Summary: ✓ All validation checks passed
```

**Verbose mode (shows validation details):**
```
Stage 2: Enrichment (verbose)

Protocol Validation:
  Protocol: openblas_threading
    ✓ Well-formedness check
      ✓ Create-before-use: MutateGlobal(num_threads) has no Create phase (OK for globals)
      ✓ No Consume phase (OK for persistent global state)
      ✓ No nested handles

  Protocol: mkl_threading
    ✓ Well-formedness check
      ✓ Create-before-use: MutateGlobal(num_threads) OK

  Protocol: cublaslt_matmul
    ✓ Well-formedness check
      ✓ Create-before-use: Create(handle) at phase 0, Use at phases 2-5, Consume at phase 6 ✓
      ✓ Nested cleanup: descriptor (child) consumed at phase 5, handle (parent) at phase 6 ✓
      ✓ Single-consume: Each handle consumed once ✓

Derivation Execution (OPERATION scope):
  derive_tier:
    ✓ Executed for 47 operations
    ✓ No errors
    ✓ Results: {vector: 23, matrix: 24}

  derive_test_meta:
    ✓ Executed for 47 operations
    ✓ No errors

Derivation Execution (VARIANT scope):
  derive_is_complex:
    ✓ Executed for 188 variants
    ✓ No errors
    ✓ Results: {true: 94, false: 94}

  derive_test_shape:
    ✓ Executed for 188 variants
    ✓ No errors
    ✓ Results: {scalar_reduction: 23, inplace_vector: 12, matrix_multiply: 9, ...}

  derive_supported:
    ✓ Executed for 188 variants
    ✓ No errors
    ✓ Results: {true: 188, false: 0}

Derivation Execution (METHOD scope):
  derive_blas_op:
    ✓ Executed for 30 methods (2 methods have no operation)
    ✓ No errors

  derive_call_pattern:
    ✓ Executed for 32 methods
    ✓ No errors

Fixture Evaluation:
  ✓ Cache hit: 142/188 (75.5%)
  ✓ Computed: 46/188 (24.5%)
  ✓ Average eval time: 3.2ms
  ✓ Cache file: .cache/fixtures_a3f2b91c8d4e5f67.json

Stage 3: Availability (verbose)

Variant Availability Computation:
  Generation target: (openblas, rust, unsafe-ffi, native)

  Check order for each variant:
    1. generation_mode (manual → unavailable)
    2. backend_provides (symbol in backend.availability)
    3. binding_capable (supports_complex, supports_output_params)
    4. platform_hardware (f16_mode, bf16_mode)
    5. variant_supported (from enrichment)

  Detailed results by operation:
    dot (4 variants):
      sdot:  available (all checks passed)
      ddot:  available (all checks passed)
      cdotu: available (all checks passed, needs_output_scalar_wrapper=true)
      zdotu: available (all checks passed, needs_output_scalar_wrapper=true)

    gemm (4 variants):
      sgemm: available (all checks passed)
      dgemm: available (all checks passed)
      cgemm: available (all checks passed)
      zgemm: available (all checks passed)

    hgemm (1 variant):  # Half-precision GEMM
      hgemm: degraded (reason: dtype_unsupported, f16_mode=emulated, fallback: sgemm)

  Method Availability:
    dot:    available (4/4 variants available)
    matmul: available (4/4 variants available)
    solve:  available (4/4 variants available)
    shape:  available (view method, no backing operation)
```

**Failed validation example:**
```
Stage 2: Enrichment

Protocol Validation:
  Protocol: broken_example
    ✗ Well-formedness check FAILED
      ✗ Create-before-use violation:
          Handle 'descriptor' used at phase 1 (Use)
          but not created until phase 2 (Create)
      ✗ Single-consume violation:
          Handle 'handle' consumed at phase 4 and phase 6

ERROR: Protocol validation failed. Generation aborted.

Exit code: 1
```

**Implementation notes:**
- Runs all four pipeline stages in validation mode
- Validates schemas against canonical IR shape (fail-fast)
- Checks protocol well-formedness before enrichment
- Executes all derivations and reports errors
- Performs template syntax check without full rendering
- Exit code 0 if all checks pass, 1 if any validation fails

**Options:**
```
--backend NAME        Backend to validate (required unless --all)
--lang NAME           Language to validate (required unless --all)
--all                 Validate all backend × language combinations
--check NAME          Run a focused check (e.g., integer_model)
--stage STAGE         Only run specific stage: load, enrich, availability, post_availability, render
--verbose             Show detailed validation diagnostics
--show-cache          Display fixture cache statistics
--no-cache            Skip fixture cache (force recomputation)
--color               Force colorized output
--no-color            Disable colorized output
```

---

### `polyarray list-fields <scope>` (RECOMMENDED)

**Purpose:** Show all primitive and derived fields for a given scope.

**Usage:**
```bash
polyarray list-fields operation
polyarray list-fields variant
polyarray list-fields method
polyarray list-fields protocol
```

**Output example:**
```
Fields for OPERATION scope:

Primitive fields (must be stated in YAML):
  name          string    Operation name (globally unique)
  level         int       BLAS level (1, 2, 3) or null for LAPACK
  pattern       string    Computational pattern (reduction, transform, matrix_matrix, etc.)
  matrix_shape  string?   Shape descriptor for matrix operations

Derived fields (computed by derivation registry):
  tier          string    Complexity tier (vector, matrix, special)
    ├─ Inputs: level
    ├─ Query: "level"
    └─ Rule: level=1 → vector, level=2|3 → matrix

  bench_complexity      string    Algorithmic complexity class (linear, quadratic, cubic, nlogn)
    ├─ Inputs: pattern
    ├─ Source: Pattern metadata from type system
    └─ Rule: Map pattern to complexity class

  bench_dimensions      list      Dimension names for benchmark sizing (e.g., [m, n, k])
    ├─ Inputs: pattern
    ├─ Source: Pattern metadata from type system
    └─ Rule: Extract dimensions from pattern definition

  bench_size_progression  list    Size progression for benchmarks (e.g., [64, 256, 1024, ...])
    ├─ Inputs: pattern
    ├─ Source: Pattern metadata or explicit bench_sizes override
    └─ Rule: From pattern definition, can be overridden per operation

  bench_flops_formula   string    FLOPS formula template for throughput calculation
    ├─ Inputs: pattern
    ├─ Source: Pattern metadata from type system
    └─ Rule: Extract flops_template from pattern definition

  test_meta     dict      Aggregated test metadata
    ├─ Inputs: pattern, return_types, all_roles
    ├─ Queries: "pattern", "variants[*].return_type", "variants[*].params[*].role"
    └─ Rule: Collect metadata needed for test generation

Total: 4 primitive, 6 derived
```

**Options:**
```
--show-queries        Include JMESPath queries for derived fields
--show-dependencies   Show derivation dependency graph
```

---

### `polyarray diff <operation> <backend1> <backend2>` (RECOMMENDED)

**Purpose:** Compare enriched IR for the same operation across different backends.

**Usage:**
```bash
polyarray diff gemm openblas mkl
polyarray diff dot openblas mock --scope variant
```

**Output:**
```
Comparing: gemm (openblas vs mkl)

Operation-level fields:
  ✓ name: "gemm" (identical)
  ✓ level: 3 (identical)
  ✓ tier: "matrix" (identical)
  ✓ pattern: "matrix_matrix" (identical)
  ✓ bench_complexity: "cubic" (derived identically from pattern)

Variant availability:
  sgemm: available vs available ✓
  dgemm: available vs available ✓
  cgemm: available vs available ✓
  zgemm: available vs available ✓

Backend-specific extensions:
  openblas: +0 extensions
  mkl: +2 extensions (gemm3m, gemmt)

Summary: 1 difference found (non-critical)
```

---

### `polyarray graph [--scope SCOPE]` (RECOMMENDED)

**Purpose:** Generate derivation dependency graph visualization.

**Usage:**
```bash
# Full graph
polyarray graph --backend openblas

# Specific scope
polyarray graph --scope variant --backend openblas

# Export to DOT format for Graphviz
polyarray graph --scope operation --format dot > derivation_graph.dot
dot -Tpng derivation_graph.dot -o derivation_graph.png
```

**Output (ASCII):**
```
OPERATION scope derivation graph:

level (primitive)
  │
  ├─> tier
  │
  └─> test_meta
        │
        └─> (no downstream)

pattern (primitive)
  │
  └─> test_meta

variants[*].return_type (primitive)
  │
  └─> test_meta

Execution order (topological sort):
  1. tier (inputs: level)
  2. test_meta (inputs: pattern, variants[*].return_type, variants[*].params[*].role)
```

**Options:**
```
--scope SCOPE         Scope to graph: operation, variant, method, protocol, param (default: operation)
--phase PHASE         Derivation phase to graph: core (default) or post
--format FORMAT       Output format: text (default) or dot (for Graphviz)
```

---

### `polyarray fixtures [--operation NAME]`

**Purpose:** Display evaluated test fixtures from annotations. Fixtures are test cases defined in YAML that get evaluated during enrichment.

**Usage:**
```bash
# Show all fixtures
polyarray fixtures --backend openblas

# Filter by operation
polyarray fixtures --operation dot --backend openblas

# Output as JSON for programmatic use
polyarray fixtures --format json --backend openblas

# Summary view
polyarray fixtures --format summary --backend openblas
```

**Output example (pretty format):**
```
=== dot ===

  sdot:
    inputs: {'x': [1.0, 2.0, 3.0], 'y': [4.0, 5.0, 6.0]}
    expr: dot(x, y)
    expected: 32.0

  ddot:
    inputs: {'x': [1.0, 2.0, 3.0], 'y': [4.0, 5.0, 6.0]}
    expr: dot(x, y)
    expected: 32.0
```

**Output example (summary format):**
```
Total fixtures: 188

dot: 4 variants
  - sdot
  - ddot
  - cdotu
  - zdotu
gemm: 4 variants
  - sgemm
  - dgemm
  - cgemm
  - zgemm
```

**Options:**
```
--backend NAME        Backend to use (default: openblas)
--language NAME       Language for target context (default: python)
--binding NAME        Binding for target context (default: ctypes)
--operation NAME      Filter to specific operation
--format FORMAT       Output format: pretty (default), json, summary
```

---

### `polyarray backend [NAME]`

**Purpose:** List available backends or inspect a specific backend's configuration.

**Usage:**
```bash
# List all backends
polyarray backend

# Show details for a specific backend
polyarray backend openblas

# Output as JSON
polyarray backend openblas --format json

# Output as YAML
polyarray backend openblas --format yaml
```

**Output example (list mode):**
```
Available backends:
  base_cblas (base configuration)
  openblas
  mkl
  accelerate
  blis
```

**Output example (detail mode, pretty format):**
```
Backend: openblas
  Framework: cblas
  Headers: cblas.h, lapacke.h
  Libs: openblas
  Integer model: int32
  Symbol pattern: cblas_{name}
  Pkg-config: openblas
  Extends: base_cblas
  Supported dtypes: f32, f64, c64, c128
  Libraries:
    cblas: full
      Link flags (default): -lopenblas
    lapack: full
      Link flags (default): -lopenblas
```

**Options:**
```
--format FORMAT       Output format: pretty (default), yaml, json
```

---

### `polyarray providers [list|show] [NAME]`

**Purpose:** List available module providers or show details for a specific provider.

**Usage:**
```bash
# List all providers
polyarray providers list

# Show details for a specific provider
polyarray providers show openblas

# Filter by module
polyarray providers list --module linalg

# Filter by platform
polyarray providers list --platform linux-x86_64

# Filter by profile
polyarray providers list --profile pyo3-pip
```

**Options:**
```
--module NAME         Filter providers by module (linalg, fft, random, etc.)
--platform NAME       Filter by platform availability
--profile NAME        Filter by profile constraints
```

---

### `polyarray presets [list|show] [NAME]`

**Purpose:** List available build presets or show details for a specific preset.

**Usage:**
```bash
# List all presets
polyarray presets list

# Show details for a specific preset
polyarray presets show minimal
polyarray presets show full
polyarray presets show mkl-all
```

**Output example (list mode):**
```
Available presets:
  minimal    - Core modules only
  default    - Standard configuration
  full       - All modules enabled
  mkl-all    - Full MKL configuration
  wasm       - WebAssembly target
```

---

### `polyarray package --profile PROFILE`

**Purpose:** Resolve and display a complete package specification, showing how profiles, presets, modules, and providers combine.

**Usage:**
```bash
# Resolve a profile
polyarray package --profile pyo3-pip

# With preset
polyarray package --profile ctypes-pip --preset minimal

# With module selection
polyarray package --profile pyo3-pip --modules core,linalg

# With provider overrides
polyarray package --profile pyo3-pip --providers linalg=mkl

# Output as JSON
polyarray package --profile pyo3-pip --format json
```

**Output example (pretty format):**
```
Package specification:
  Profile: pyo3-pip
  Language: python
  Binding: pyo3
  Platform: linux-x86_64

  Modules:
    core: enabled
    linalg: enabled (provider: openblas)
    fft: disabled
    random: disabled

  Build targets:
    - polyarray_core
    - polyarray_linalg
```

**Options:**
```
--language NAME       Language override (default: from profile)
--profile NAME        Build profile (required): pyo3-pip, ctypes-pip, wasm-npm, etc.
--modules LIST        Comma-separated module list: core, ufuncs, linalg, fft, random, sparse
--providers OVERRIDES Provider overrides: linalg=mkl,fft=pocketfft
--preset NAME         Named preset: minimal, default, full, mkl-all, wasm
--platform NAME       Target platform: linux-x86_64, darwin-arm64, wasm32, etc.
--format FORMAT       Output format: pretty (default), json, yaml
```

---

## CLI Integration

### Main entry point

```bash
# Current generation command (unchanged)
python codegen.py --lang rust --backend openblas --spec annotations/*.yml --out generated/rust

# New debug commands (added)
polyarray inspect dot --backend openblas
polyarray trace dot tier --backend openblas
polyarray validate --backend openblas --lang rust --verbose
```

### Argument conventions

All debug commands follow these conventions:

1. **Backend is required** (except for `--all` mode): `--backend NAME`
2. **Language is optional** (defaults based on command): `--lang NAME`
3. **Format options**: `--format yaml|json|pretty`
4. **Verbosity**: `--verbose` for detailed output
5. **Filtering**: `--scope`, `--fields` for scoped queries

### Exit codes

| Code | Meaning | Example |
|------|---------|---------|
| 0 | Success | All operations completed normally |
| 1 | Command failed | Operation not found, validation error, field not found |
| 2 | Invalid arguments or configuration | Missing `--backend`, invalid `--format` value |
| 3 | Derivation error during enrichment | JMESPath query failed, circular dependency detected |
| 4 | Template error | Syntax error in template, undefined variable |

**Note:** Commands document their specific exit codes. For example, `polyarray trace` returns 1 if the field doesn't exist, 2 if it's not a derived field (primitive fields can't be traced).

---

## Implementation Requirements

**Phasing:** Phase 1 MUST implement all REQUIRED commands (`inspect`, `trace`, `validate`). RECOMMENDED commands (`list-fields`, `diff`, `graph`) may be deferred to Phase 2+.

### 1. Registry Instrumentation

The `DerivationRegistry` class must be extended to support tracing:

```python
class DerivationRegistry:
    def enrich(self, scope, entity, ctx, *, trace=False):
        """Enrich entity with optional tracing.

        Args:
            trace: If True, capture execution trace for debugging
        """
        if trace:
            return self._enrich_with_trace(scope, entity, ctx)
        else:
            return self._enrich_fast(scope, entity, ctx)

    def _enrich_with_trace(self, scope, entity, ctx):
        """Enrichment with full tracing (slower but inspectable)."""
        trace_log = []
        for name in self.get_order(scope):
            deriv = self._derivations[name]
            inputs = self._gather_inputs(deriv, entity, ctx)

            # Capture input resolution
            trace_log.append({
                "field": name,
                "inputs": inputs,
                "queries": deriv.inputs,
            })

            # Execute and capture result
            result = deriv.compute(**inputs)
            trace_log.append({
                "field": name,
                "result": result,
            })

            entity[name] = result

        return entity, trace_log
```

### 2. Validation Framework

Create `validation.py` module:

```python
class ValidationRunner:
    def __init__(self, backend: str, language: str, verbose: bool = False):
        self.backend = backend
        self.language = language
        self.verbose = verbose
        self.results = []

    def run_all(self) -> ValidationReport:
        """Run all validation stages."""
        self.validate_loading()
        self.validate_enrichment()
        self.validate_availability()
        self.validate_rendering()
        return ValidationReport(self.results)

    def validate_enrichment(self):
        """Validate enrichment stage with protocol checks."""
        # Protocol well-formedness
        for protocol in self.protocols.values():
            errors = validate_protocol(protocol)
            self.results.append({
                "stage": "enrichment",
                "check": f"protocol:{protocol['name']}",
                "passed": len(errors) == 0,
                "errors": errors,
            })

        # Derivation execution
        try:
            enriched = registry.enrich_all(self.spec, self.target)
            self.results.append({
                "stage": "enrichment",
                "check": "derivations",
                "passed": True,
            })
        except DerivationError as e:
            self.results.append({
                "stage": "enrichment",
                "check": "derivations",
                "passed": False,
                "error": str(e),
            })
```

### 3. Pretty Printing

Create `formatting.py` module with tree rendering:

```python
def format_entity_tree(entity: dict, scope: Scope, show_queries: bool = False) -> str:
    """Format entity as human-readable tree."""
    primitives = get_primitive_fields(scope)
    derived = get_derived_fields(scope)

    lines = []
    for field, value in entity.items():
        prefix = "[P]" if field in primitives else "[D]"
        lines.append(f"{prefix} {field}: {repr(value)}")

        if show_queries and field in derived:
            deriv = registry._derivations[field]
            for arg, query in deriv.inputs.items():
                lines.append(f"    ├─ input {arg}: {query}")

    return "\n".join(lines)
```

---

## Testing the Debug Tools

The debug tools themselves must be tested:

```python
# tests/test_debug_cli.py
class TestInspectCommand:
    def test_inspect_operation_yaml_format(self):
        result = run_cli(["inspect", "dot", "--backend", "openblas", "--format", "yaml"])
        assert result.returncode == 0
        data = yaml.safe_load(result.stdout)
        assert data["operation"]["name"] == "dot"
        assert "tier" in data["operation"]  # Derived field present

    def test_inspect_nonexistent_operation(self):
        result = run_cli(["inspect", "nonexistent", "--backend", "openblas"])
        assert result.returncode == 1
        assert "not found" in result.stderr.lower()

class TestTraceCommand:
    def test_trace_shows_derivation_chain(self):
        result = run_cli(["trace", "dot", "tier", "--backend", "openblas"])
        assert result.returncode == 0
        assert "derive_tier" in result.stdout
        assert "level = 1" in result.stdout
        assert "Result: \"vector\"" in result.stdout

class TestValidateCommand:
    def test_validate_all_stages(self):
        result = run_cli(["validate", "--backend", "openblas", "--lang", "rust"])
        assert result.returncode == 0
        assert "Stage 1: Loading" in result.stdout
        assert "Stage 5: Rendering" in result.stdout
```

---

## Usage Examples

### Debugging why a variant is unavailable

```bash
$ polyarray inspect gesv zgesv --backend openblas --format pretty

Variant: zgesv
├─ [P] dtype: "c128"
├─ [D] is_complex: true
├─ [D] supported: true
└─ [D] availability: unavailable

$ polyarray trace gesv availability zgesv --backend openblas

Tracing: gesv.availability (variant: zgesv)

Availability computation:
  backend_provides: true (openblas has LAPACK)
  binding_capable: false ← REASON
    └─ Binding 'ctypes' does not support complex dtypes (supports_complex: false)
  platform_ok: true

Result: unavailable (reason: binding_limited)
```

### Understanding test shape derivation

```bash
$ polyarray trace dot test_shape sdot --backend openblas

Tracing: dot.test_shape (variant: sdot)

Input resolution:
  pattern: "@parent.pattern" → "reduction"
  return_type: "return_type" → "float"
  has_inout: "params[?role == 'inout_array'] | [0]" → None

Execution:
  if pattern == "reduction":
      if return_type in ("float", "double"):
          return "scalar_reduction"  ← TAKEN

Result: "scalar_reduction"
```

### Validating a new backend

```bash
$ polyarray validate --backend myblas --lang rust --verbose

Stage 1: Loading
  ✓ Loaded backend: myblas
  ✓ Extends: base_cblas
  ✓ Operations: 47 (45 from base, 2 extensions)

Stage 2: Enrichment
  ✓ All derivations succeeded

Stage 3: Availability
  ⚠ Warning: 23 operations unavailable (backend does not provide)
  ✓ Available: 24 operations

Stage 5: Rendering
  ✓ Templates check passed

Summary: ✓ Validation passed with warnings
```

---

## Cross-References

- **Pipeline stages:** See `pipeline.md` for stage definitions, including the Availability stage specification
- **Derivation registry:** See `derivation-registry.md` for mechanism details
- **Field catalog:** See `annotation-fields.md` for all primitive, derived, and availability fields
- **Entity model:** See `entities.md` for GenerationTarget, Platform hardware, and Binding capabilities
- **Protocol validation:** See `protocol-algebra.md` for well-formedness rules
- **Testing tier matrix:** See `testing-tiers.md` for guaranteed test coverage
