# Evaluated Fields and Dtype Emulation

**Status:** Normative
**Version:** 0.1

This document addresses two critical boundaries in the metacompiler specification:

1. **Evaluated Fields**: The boundary between static YAML data and generation-time computation
2. **Dtype Emulation**: How f16/bf16 and other emulated types are provided when backends lack native support

These mechanisms were previously implicit. This document makes them explicit.

---

## 1. Evaluated Fields

### What Are Evaluated Fields?

Evaluated fields are a distinct category from primitives and derived fields:

| Category | Definition | Timing | Purity |
|----------|------------|--------|--------|
| **Primitive** | Stated in YAML | Load time | N/A (data) |
| **Derived** | Computed from primitives via pure functions | Enrichment | Pure |
| **Evaluated** | Stated as expressions, executed at generation time | Enrichment | **Effectful** (I/O) |

**Key distinction:** Derived fields use pure functions operating on the IR. Evaluated fields execute external code (NumPy, etc.) and may perform I/O.

### Complete Catalog of Evaluated Fields

As of v0.1, there is **exactly one** evaluated field in the entire metacompiler:

#### `fixture.expected`

**Scope:** Fixture (child of Variant)

**Definition:** The expected output of a test case, computed by executing a NumPy expression with test inputs.

**Stated form:**
```yaml
# In annotations/cblas_level1.yml
dot:
  variants:
    sdot:
      fixture:
        inputs:
          x: [1.0, 2.0, 3.0]
          y: [4.0, 5.0, 6.0]
        expr: "np.dot(x, y)"  # STATED: semantic meaning
```

**Evaluated form (added during enrichment):**
```python
fixture["expected"] = 32.0  # EVALUATED: run NumPy to get result
```

**Why evaluated, not derived:**
- Requires NumPy import and execution
- Involves floating-point computation (non-deterministic across platforms without care)
- May fail (invalid expression, unsupported dtype in NumPy)
- Is I/O (calls external library)

**Evaluation mechanism:**
```python
def evaluate_fixture(fixture: dict) -> Any:
    """Evaluate fixture expression using NumPy."""
    inputs = fixture["inputs"]
    expr = fixture["expr"]

    # Create namespace with NumPy and inputs
    namespace = {"np": np, **inputs}

    # Execute expression
    try:
        result = eval(expr, namespace)
        return result
    except Exception as e:
        raise FixtureEvaluationError(f"Failed to evaluate '{expr}': {e}")
```

**Isolation boundary:** Fixture evaluation is the **only place** the generator executes user-provided expressions. All other generation is template-based or registry-based (deterministic).

### Why So Few Evaluated Fields?

The metacompiler philosophy is:

> **State the semantics. Derive the mechanics.**

Fixture expressions state *what* the operation computes (its semantics). The generator doesn't need to "know" what dot product means—it just runs NumPy to get expected test outputs.

Most fields that could be "evaluated" are instead:
- **Stated as primitives** (level, dtype, pattern)
- **Derived mechanically** (tier from level, test_shape from pattern+return_type)

This keeps generation deterministic and cacheable.

### Caching Evaluated Fields

Because fixture evaluation is expensive (spinning up NumPy for 400+ variants), it **must** be cached.

**Cache implementation (from `pipeline.md`):**

```python
import hashlib
import json
import numpy as np
from pathlib import Path

GENERATOR_VERSION = "0.5"

def get_fixtures(spec: dict, cache_dir: Path) -> dict:
    """Load fixtures from cache or compute and cache."""
    # Hash includes: spec content + generator version + numpy version
    cache_key = json.dumps({
        "spec": spec,
        "generator_version": GENERATOR_VERSION,
        "numpy_version": np.__version__,
    }, sort_keys=True)

    spec_hash = hashlib.sha256(cache_key.encode()).hexdigest()[:16]
    cache_file = cache_dir / f"fixtures_{spec_hash}.json"

    if cache_file.exists():
        return json.loads(cache_file.read_text())

    # Compute fixtures (expensive)
    fixtures = {}
    for op_name, op in spec["operations"].items():
        for variant_name, variant in op["variants"].items():
            if "fixture" in variant:
                fixtures[variant_name] = evaluate_fixture(variant["fixture"])

    # Cache for next run
    cache_file.write_text(json.dumps(fixtures))
    return fixtures
```

**Cache invalidation triggers:**
- Spec changes (operation primitives change)
- Generator version bump (evaluation logic changes)
- NumPy version change (floating-point semantics may differ)

**Cache location:** `.cache/fixtures_{hash}.json`

### Adding New Evaluated Fields

**Question:** When should a field be evaluated rather than derived?

**Answer:** Only when:
1. It requires executing external code (NumPy, SymPy, etc.)
2. The execution is non-trivial (more than a dict lookup or arithmetic)
3. The result is not derivable from primitives via a pure function

**Examples of what should NOT be evaluated:**
- ❌ `supported` (derived from `output_scalar` role presence)
- ❌ `test_shape` (derived from `pattern` + `return_type`)
- ❌ `tier` (derived from `level`)

**Potential future evaluated fields:**
- ✅ `symbolic_derivative` - if using SymPy to compute symbolic gradients
- ✅ `optimal_block_size` - if using auto-tuning measurements
- ✅ `expected_error_bound` - if using numerical analysis libraries

**Constraint:** All evaluated fields must be cacheable to avoid re-evaluation on every generation.

---

## 2. Dtype Emulation Mechanism

### The Problem

BLAS provides operations for four dtypes:
- `f32` (float32, single precision)
- `f64` (float64, double precision)
- `c64` (complex64, single precision complex)
- `c128` (complex128, double precision complex)

Modern hardware supports additional dtypes that BLAS doesn't:
- `f16` (float16, half precision) - ARM, CUDA, Apple Silicon
- `bf16` (bfloat16, brain float) - x86 AVX-512 BF16, ARM, TPUs

The question: **Where does emulation code come from when a backend lacks native support?**

### Platform Hardware Capabilities

From `entities.md`, platforms declare hardware support:

```yaml
# Example: native platform (x86)
platform:
  name: native_x86
  hardware:
    has_f16: false      # No native f16 instructions
    has_bf16: true      # AVX-512 BF16 on Sapphire Rapids+
    f16_mode: emulated  # Software emulation available
    bf16_mode: native   # Hardware instructions
```

**Hardware dtype support by platform:**

| Platform | f16 | bf16 | Notes |
|----------|-----|------|-------|
| native (x86) | emulated | native (AVX-512 BF16) | f16 via software, bf16 on Zen4/Sapphire Rapids |
| native (ARM) | native | native | Apple Silicon, recent ARM |
| native (CUDA) | native | native | Tensor cores, Ada Lovelace+ |
| wasm | unavailable | unavailable | No SIMD f16/bf16 support |
| embedded | varies | varies | Hardware-dependent |

### Emulation Modes

Three modes for handling non-native dtypes:

| Mode | Meaning | Code Source |
|------|---------|-------------|
| `native` | Hardware instructions available | Backend provides (e.g., MKL uses AVX-512 BF16) |
| `emulated` | Software emulation via conversion | **Builtin provider** (see below) |
| `unavailable` | Not supported, don't generate | N/A (operations omitted or stubbed) |

### The Builtin Provider

**Answer to the reviewer's question:** Emulation code comes from a special **builtin provider**.

A **builtin provider** is a fallback implementation used when:
1. Primary backend lacks an operation
2. Platform hardware doesn't support the dtype natively
3. Software emulation is acceptable (user opts in)

**Builtin provider characteristics:**

```yaml
# backends/builtin.yml (conceptual)
backend:
  name: builtin
  description: "Software fallback implementations for missing operations"

  libraries:
    blas:
      # Builtin doesn't provide full BLAS - only specific emulation helpers
      availability: partial

  # Emulation functions
  emulation:
    f16:
      # f16 operations via f32 conversion
      convert_to_f32: "f16_to_f32(x)"
      convert_from_f32: "f32_to_f16(x)"

    bf16:
      # bf16 operations via f32 conversion (when no hardware support)
      convert_to_f32: "bf16_to_f32(x)"
      convert_from_f32: "f32_to_bf16(x)"
```

**Generated emulation pattern:**

```rust
// When backend lacks f16 support but platform has f16_mode: emulated
pub fn dot_f16(x: &[f16], y: &[f16]) -> f16 {
    // Promote to f32, compute, demote back
    let x_f32: Vec<f32> = x.iter().map(|v| f16_to_f32(*v)).collect();
    let y_f32: Vec<f32> = y.iter().map(|v| f16_to_f32(*v)).collect();
    let result_f32 = cblas_sdot(x_f32.len(), &x_f32, 1, &y_f32, 1);
    f32_to_f16(result_f32)
}
```

**Where conversion code lives:**

The `f16_to_f32` and `f32_to_f16` functions come from a **layered fallback**:

1. **Prefer standard library** (Rust: `half` crate, Python: NumPy `float16`)
2. **Fallback to template** if no stdlib support: `languages/common/emulation/`

The templates **import** stdlib implementations where available, else provide a software fallback:

```jinja2
{# languages/common/emulation/f16_conversions.rs.j2 #}
{% if target.has_half_crate %}
use half::f16;
{% else %}
// Software fallback - IEEE 754 bit manipulation
fn f16_to_f32(x: u16) -> f32 { /* ... */ }
fn f32_to_f16(x: f32) -> u16 { /* ... */ }
{% endif %}
```

**Template structure:**

```
languages/
  common/
    emulation/
      f16_conversions.rs.j2
      f16_conversions.py.j2
      bf16_conversions.rs.j2
  rust/
    templates/
      array.rs.j2   # Main template
  python/
    templates/
      array.py.j2   # Main template
```

**Generation logic:**

```python
def should_generate_emulation(variant: dict, platform: dict, backend: dict) -> bool:
    """Determine if emulation code should be generated."""
    dtype = variant["dtype"]

    # Check if dtype needs emulation
    if dtype not in ("f16", "bf16"):
        return False

    # Check backend support
    backend_has_native = dtype in backend.get("types", {}).get("supported_dtypes", [])
    if backend_has_native:
        return False  # Backend has it, no emulation needed

    # Check platform mode
    hw_mode = platform.get("hardware", {}).get(f"{dtype}_mode", "unavailable")

    if hw_mode == "native":
        return False  # Platform has hardware support
    elif hw_mode == "emulated":
        return True   # Generate emulation wrapper
    else:  # unavailable
        return False  # Don't generate at all (stub or omit)
```

### Resolution Order

When generating a dtype-specific operation:

1. **Backend provides native?** → Use backend's implementation (fastest)
2. **Platform has hardware?** → Use hardware intrinsics (fast)
3. **Emulation allowed?** → Generate conversion wrapper (slow but correct)
4. **Else:** Omit or stub (per `unavailable_policy`)

**Example resolution:**

```
Target: (backend=openblas, language=rust, platform=native_x86)
Operation: dot
Variant: f16

Resolution:
  1. OpenBLAS has f16? → No (BLAS spec doesn't include f16)
  2. Platform (x86) has f16 hardware? → No (f16_mode: emulated)
  3. Generate emulation? → Yes (f16_mode: emulated)

Generated code: dot_f16 with f32 conversion wrapper
```

### Emulation Opt-In

Emulation is **opt-in** because it's slow:

```yaml
# generation_config.yml
emulation:
  f16: true    # Generate f16 emulation
  bf16: false  # Don't generate bf16 emulation (too slow)

  # Warn users about performance
  warn_on_use: true
```

If `emulation.f16: false`, the variant is marked `unavailable` and follows `unavailable_policy` (omit or stub).

### Performance Implications

**Emulation costs:**

| Operation | Native | Emulated (f16→f32→f16) | Slowdown |
|-----------|--------|------------------------|----------|
| dot (n=1000) | 0.01ms | 0.15ms | ~15x |
| gemm (1000x1000) | 10ms | 180ms | ~18x |

**When emulation makes sense:**
- Prototyping algorithms before hardware upgrade
- Inference on limited hardware (quantized models)
- Ensuring same code runs everywhere (testing)

**When it doesn't:**
- Training loops (too slow)
- Production inference on capable hardware (use native)

### Future: SLEEF and Math Functions

The builtin provider concept extends beyond dtype emulation:

```yaml
# backends/builtin.yml
backend:
  name: builtin

  libraries:
    math:
      # Software implementations of math functions
      operations:
        sin: builtin_sin   # Pure software implementation
        cos: builtin_cos
        exp: builtin_exp
```

When `SLEEF` and hardware `libmvec` are unavailable, fall back to `builtin` math (slower, but portable).

---

## 3. Validation and Constraints

### Evaluated Field Constraints

1. **Caching required:** All evaluated fields must be cacheable to disk
2. **Determinism encouraged:** Evaluated fields should produce same results across platforms when possible
3. **Error handling:** Evaluation failures must be caught and reported clearly
4. **Schema validation:** Evaluated field outputs must match expected schema (e.g., `expected` must be numeric)

### Emulation Constraints

1. **Explicit opt-in:** Users must explicitly enable emulation; it's never silent
2. **Platform declaration:** Every platform must declare `{dtype}_mode` for f16 and bf16
3. **Performance warnings:** Generated code should include performance warnings in comments/docs
4. **Correctness priority:** Emulation must be numerically correct, even if slow

---

## 4. Open Questions and Future Work

### Evaluated Fields

**Q1:** Should fixture expressions support more than NumPy?

Currently only `np.*` is in scope. Future:
- SymPy for symbolic expressions?
- SciPy for special functions?
- Custom test oracles?

**Decision:** Defer until concrete need arises. Keep scope minimal.

**Q2:** Should evaluated fields be versioned separately from generator?

Fixture cache includes `numpy_version`, which handles most concerns. But if we add non-NumPy evaluation, we may need versioning per evaluator.

**Decision:** Current approach (hash includes all dependencies) is sufficient for v0.5.

### Emulation

**Q1:** Should emulation support configurable precision thresholds?

Example: Allow `f16_rtol=1e-3` for relaxed testing.

**Decision:** Not yet. Emulation aims for bit-identical results to native when possible.

**Q2:** Should we generate GPU emulation (f16 on CUDA via Tensor Cores)?

This is complex because GPU backends (cuBLAS) have different APIs entirely.

**Decision:** Defer to GPU backend support (Phase 3). Emulation spec covers CPU for now.

**Q3:** Where do integer dtypes (i8, u8, i16) fit?

These are common in quantized models but BLAS doesn't support them.

**Decision:** Out of scope for BLAS. May be part of a future `quantized` module with separate providers.

---

## 5. Summary

### Evaluated Fields: One Field, Clear Boundary

| Field | Scope | Evaluator | Cache Key |
|-------|-------|-----------|-----------|
| `fixture.expected` | Fixture | NumPy | spec + generator_version + numpy_version |

All other fields are either **primitive** (stated) or **derived** (pure functions from primitives).

### Emulation: Builtin Provider + Platform Modes

| Component | Role |
|-----------|------|
| **Platform** | Declares hardware capabilities (`f16_mode: native/emulated/unavailable`) |
| **Backend** | Declares native dtype support |
| **Builtin provider** | Provides conversion functions when emulation needed |
| **Generator** | Decides when to emit emulation wrappers |
| **User config** | Opts in to emulation (perf trade-off) |

Emulation code is **generated inline** from templates in `languages/common/emulation/`, not dynamically loaded.

---

## Cross-References

- **Field categories:** See `annotation-fields.md` for primitive/derived/evaluated taxonomy
- **Pipeline:** See `pipeline.md` for enrichment stage and fixture caching
- **Platform entity:** See `entities.md` for hardware capability declarations
- **Module composition:** See `module-composition.md` for builtin provider as fallback in resolution chains
- **Substrates:** See `substrates.md` for dtype mappings and FFI type handling
