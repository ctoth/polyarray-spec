# Benchmark Generation

**Status:** Draft
**Version:** 0.1-draft

This document specifies automatic benchmark generation for Polyarray. Benchmarks are generated from the same annotations as code, ensuring coverage and consistency.

---

## Design Principles

Benchmark generation follows the same principles as code generation:

1. **Specs are truth.** Benchmark parameters live in YAML annotations, not generators.
2. **Templates don't compute.** Templates render pre-computed benchmark facts.
3. **Derive from primitives.** Size progressions derive from `pattern` metadata, not operation names.
4. **Fail fast.** Missing `pattern` is a generation error, not a silent skip.
5. **Output looks hand-written.** Generated benchmarks use each language's idiomatic framework.

**The litmus test:** Can someone who knows nothing about BLAS read the benchmark generator and understand what it does?

---

## Benchmark Derivation from Pattern Metadata

Benchmark configuration is **derived** from `OperationPattern` metadata, not stated as separate primitives. Each pattern value in the type system carries:

- `complexity`: Algorithmic complexity class (linear | quadratic | cubic | nlogn)
- `flops_template`: Formula for computing floating-point operations
- `dimensions`: Required dimension names (n, m, k, nrhs)
- `size_progression`: Default benchmark sizes based on complexity

This enables mechanical derivation without hardcoding per-operation maps.

### Operation-Level (Optional Overrides)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `bench_sizes` | `list[dict]` | Derived from pattern metadata | Override default size progression |
| `bench_params` | `dict` | `{}` | Additional parameterization axes |
| `bench_skip` | `bool` | `false` | Exclude from benchmark generation |

### Variant-Level (Optional Overrides)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `bench_sizes` | `list[dict]` | Inherit from operation | Override for this variant |
| `bench_skip` | `bool` | `false` | Exclude this variant from benchmarks |

---

## Size Progressions

Size progressions are **derived** from `OperationPattern` metadata in `schema/types.yml`. Each pattern carries its default progression based on algorithmic complexity.

### Derivation Rule

```python
# Lookup pattern metadata from type system
pattern_metadata = type_system.OperationPattern[operation.pattern]

# Extract size progression
bench_size_progression = pattern_metadata.size_progression
bench_dimensions = pattern_metadata.dimensions
bench_flops_formula = pattern_metadata.flops_template
```

### Pattern Metadata Examples

From `schema/types.yml`:

- **Linear operations** (reduction, transform, copy): `[64, 256, 1024, 4096, 16384, 65536, 262144, 1048576]`
- **Quadratic operations** (matrix_vector): `[64, 128, 256, 512, 1024, 2048, 4096]`
- **Cubic operations** (matrix_matrix, solve, factorization): `[64, 128, 256, 512, 1024, 2048]`
- **N log N operations** (fft): `[64, 256, 1024, 4096, 16384, 65536, 262144]`

See `schema/types.yml` OperationPattern definition for complete metadata.

### Override Syntax

Operations can override the default progression:

```yaml
# annotations/cblas_level3.yml
operations:
  gemm:
    level: 3
    pattern: matrix_matrix  # Metadata: complexity=cubic, sizes=[64,128,256,512,1024,2048]
    # Override: also benchmark non-square cases
    bench_sizes:
      - { m: 1024, n: 1024, k: 1024 }  # Square
      - { m: 4096, n: 128, k: 128 }    # Tall-thin
      - { m: 128, n: 4096, k: 128 }    # Short-wide
      - { m: 128, n: 128, k: 4096 }    # Deep
```

---

## Parameterization Axes

Beyond size, benchmarks vary along these axes:

### Automatic Axes (Always Included)

| Axis | Values | Source |
|------|--------|--------|
| `dtype` | Variant's available dtypes | `variant.dtype` |
| `size` | From `pattern` metadata | Derived |

### Optional Axes (Per-Operation)

| Axis | Values | When Applicable |
|------|--------|-----------------|
| `layout` | `row_major`, `col_major` | Level 2/3 operations |
| `trans_a` | `no_trans`, `trans`, `conj_trans` | Operations with transpose params |
| `trans_b` | `no_trans`, `trans`, `conj_trans` | Operations with second matrix |
| `uplo` | `upper`, `lower` | Symmetric/triangular operations |
| `side` | `left`, `right` | Operations with side parameter |
| `threads` | `1`, `2`, `4`, `max` | Multi-threaded backends |

Specified in annotations:

```yaml
operations:
  gemm:
    pattern: matrix_matrix  # Derives bench config from metadata
    bench_params:
      trans_a: [no_trans, trans]
      trans_b: [no_trans, trans]
      threads: [1, max]
```

---

## Derived Benchmark Facts

The derivation registry computes benchmark facts at OPERATION and VARIANT scopes.

### Scope: OPERATION

| Field | Type | Inputs | Rule |
|-------|------|--------|------|
| `bench_complexity` | `string` | `@type_system.OperationPattern[pattern].complexity` | Algorithmic complexity from pattern |
| `bench_flops_formula` | `string` | `@type_system.OperationPattern[pattern].flops_template` | FLOPS formula from pattern |
| `bench_dimensions` | `list[string]` | `@type_system.OperationPattern[pattern].dimensions` | Dimension names from pattern |
| `bench_size_progression` | `list[int]` | `@type_system.OperationPattern[pattern].size_progression`, `bench_sizes` | Override or metadata default |
| `bench_param_axes` | `dict[str, list]` | `bench_params`, `level`, `pattern` | Merge explicit + inferred axes |
| `bench_configs` | `list[BenchConfig]` | `bench_size_progression`, `bench_param_axes` | Cartesian product of all axes |

### Scope: VARIANT

| Field | Type | Inputs | Rule |
|-------|------|--------|------|
| `bench_available` | `bool` | `supported`, `bench_skip`, `availability.status` | Can this variant be benchmarked? |
| `bench_configs` | `list[BenchConfig]` | `@parent.bench_configs`, `dtype` | Filtered configs for this dtype |

### BenchConfig Structure

```python
@dataclass
class BenchConfig:
    """A single benchmark configuration."""
    name: str           # e.g., "gemm/f64/1024x1024x1024/trans_a=N/trans_b=T"
    operation: str      # e.g., "gemm"
    variant: str        # e.g., "dgemm"
    dtype: str          # e.g., "f64"
    sizes: dict         # e.g., {"m": 1024, "n": 1024, "k": 1024}
    params: dict        # e.g., {"trans_a": "N", "trans_b": "T"}
    expected_flops: int # For throughput calculation
```

### FLOPS Calculation

FLOPS are derived from pattern metadata `flops_template`:

```python
# Extract formula from pattern metadata
pattern_metadata = type_system.OperationPattern[operation.pattern]
flops_template = pattern_metadata.flops_template  # e.g., "2 * m * n * k"
dimensions = pattern_metadata.dimensions           # e.g., ["m", "n", "k"]

# Evaluate formula with concrete sizes
def calculate_flops(sizes: dict) -> int:
    """Evaluate flops_template with size values."""
    # sizes = {"m": 1024, "n": 1024, "k": 1024}
    # flops_template = "2 * m * n * k"
    # returns: 2 * 1024 * 1024 * 1024 = 2,147,483,648
    return eval(flops_template, {}, sizes)
```

**Examples from pattern metadata:**

- `reduction`: `"2 * n"` (dot: 2N multiply-add)
- `matrix_vector`: `"2 * m * n"` (gemv: 2MN)
- `matrix_matrix`: `"2 * m * n * k"` (gemm: 2MNK)
- `factorization`: `"(2/3) * n**3"` (LU/Cholesky)
- `fft`: `"5 * n * log2(n)"` (complex FFT)

---

## Results Format

Benchmark results use **Bencher Metric Format (BMF)** with Polyarray extensions for cross-language comparison.

### Schema

```json
{
  "$schema": "https://polyarray.dev/schemas/benchmark-results-v1.json",
  "context": {
    "polyarray_version": "0.5.0",
    "backend": "openblas",
    "backend_version": "0.3.21",
    "language": "python",
    "binding": "ctypes",
    "platform": "linux-x86_64",
    "timestamp": "2024-12-22T10:30:00Z",
    "cpu": {
      "model": "AMD Ryzen 9 5950X",
      "cores": 16,
      "threads": 32,
      "frequency_mhz": 3400
    },
    "memory": {
      "total_gb": 64,
      "type": "DDR4-3200"
    },
    "blas_config": {
      "threads": 1,
      "integer_model": "lp64"
    },
    "benchmark_config": {
      "warmup_iterations": 3,
      "min_iterations": 5,
      "max_time_seconds": 10.0,
      "confidence_level": 0.95
    }
  },
  "benchmarks": {
    "dot/f64/N=1024": {
      "latency_ns": {
        "value": 1234.5,
        "lower_value": 1200.0,
        "upper_value": 1280.0
      },
      "throughput_gflops": {
        "value": 1.66
      },
      "iterations": {
        "value": 10000
      }
    },
    "gemm/f64/M=1024,N=1024,K=1024/trans_a=N,trans_b=N": {
      "latency_ns": {
        "value": 45000000.0,
        "lower_value": 44000000.0,
        "upper_value": 46000000.0
      },
      "throughput_gflops": {
        "value": 47.8
      },
      "iterations": {
        "value": 50
      }
    }
  }
}
```

### Naming Convention

Benchmark names follow a hierarchical pattern:

```
{operation}/{dtype}/{sizes}/{params}
```

Examples:
- `dot/f64/N=1024`
- `gemm/f64/M=1024,N=1024,K=1024/trans_a=N,trans_b=T`
- `gemv/c128/M=512,N=512/layout=row_major`

### Required Metrics

| Metric | Unit | Description |
|--------|------|-------------|
| `latency_ns` | nanoseconds | Time per operation |
| `throughput_gflops` | GFLOP/s | Floating-point throughput |
| `iterations` | count | Number of measured iterations |

### Optional Metrics

| Metric | Unit | Description |
|--------|------|-------------|
| `memory_peak_bytes` | bytes | Peak memory usage |
| `memory_allocated_bytes` | bytes | Total allocations |
| `cache_misses` | count | L3 cache misses (if available) |

---

## Language-Specific Frameworks

Each language uses its idiomatic benchmark framework. Templates render benchmark facts into framework-specific code.

### Framework Selection

| Language | Framework | Output Format |
|----------|-----------|---------------|
| Python | `pytest-benchmark` | JSON (converted to BMF) |
| Rust | `criterion` | JSON (converted to BMF) |
| Go | `testing.B` | Custom (converted to BMF) |
| C | Google Benchmark | JSON (native BMF-compatible) |
| Java | JMH | JSON (converted to BMF) |
| TypeScript | `tinybench` | JSON (converted to BMF) |
| Zig | `std.time` | Custom (converted to BMF) |

### Template Contract

Benchmark templates receive `BenchConfig` facts and render framework-specific code:

```jinja2
{# benchmarks/python/benchmark.py.j2 #}
{# Template renders facts, doesn't compute #}

import pytest
from polyarray import {{ operation.name }}

{% for config in variant.bench_configs %}
@pytest.mark.benchmark(group="{{ config.operation }}")
def test_{{ config.name | sanitize }}(benchmark):
    """{{ config.operation }} - {{ config.dtype }} - {{ config.sizes }}"""
    {% for name, value in config.setup_code.items() %}
    {{ name }} = {{ value }}
    {% endfor %}

    result = benchmark({{ config.call_expr }})

    # Record custom metrics
    benchmark.extra_info["expected_flops"] = {{ config.expected_flops }}
    benchmark.extra_info["throughput_gflops"] = (
        {{ config.expected_flops }} / benchmark.stats.mean / 1e9
    )

{% endfor %}
```

**Template invariant:** Templates MUST NOT contain `if config.operation == "gemm"` or similar. All variation comes from facts.

---

## Benchmark Generation Pipeline

Benchmark generation is a layer parallel to code generation:

```
┌─────────────────────────────────────────────────────────────────┐
│  ANNOTATIONS (pattern, bench_params, bench_sizes)               │
└────────────────────────────┬────────────────────────────────────┘
                             │ Loading (mechanical)
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  ENRICHMENT                                                      │
│  - Derive bench_size_progression from pattern metadata           │
│  - Compute bench_configs (cartesian product)                     │
│  - Calculate expected_flops per config                           │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  AVAILABILITY                                                    │
│  - Filter bench_configs by variant availability                  │
│  - Mark unavailable benchmarks with reason                       │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  RENDERING                                                       │
│  - Select language benchmark template                            │
│  - Render BenchConfig facts into framework code                  │
│  - Generate result converter to BMF                              │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  GENERATED BENCHMARKS                                            │
│  benchmarks/python/test_blas1.py                                 │
│  benchmarks/rust/benches/blas1.rs                                │
│  benchmarks/go/blas1_test.go                                     │
└─────────────────────────────────────────────────────────────────┘
```

### CLI Commands

```bash
# Generate benchmarks for a target
polyarray generate-benchmarks --language python --backend openblas

# Run benchmarks and output BMF JSON
polyarray run-benchmarks --language python --backend openblas --output results.json

# Compare results across languages
polyarray compare-benchmarks results-python.json results-rust.json

# Validate benchmark annotations
polyarray validate --check benchmarks
```

---

## Cross-Language Comparison

### Normalization

Raw latency is not comparable across languages due to:
- Different framework overhead
- Different warmup strategies
- Different timing precision

**Normalized metric:** GFLOP/s throughput

```
throughput_gflops = expected_flops / latency_seconds / 1e9
```

This measures "how fast does the BLAS backend run" independent of language overhead.

### Comparison Report

```bash
$ polyarray compare-benchmarks python.json rust.json go.json

Operation: gemm/f64/M=1024,N=1024,K=1024
┌──────────┬─────────────┬──────────────┬─────────┐
│ Language │ Latency(ms) │ GFLOP/s      │ vs Best │
├──────────┼─────────────┼──────────────┼─────────┤
│ rust     │ 45.2 ± 0.5  │ 47.5 ± 0.5   │ 1.00x   │
│ c        │ 45.3 ± 0.4  │ 47.4 ± 0.4   │ 1.00x   │
│ python   │ 45.8 ± 0.6  │ 46.9 ± 0.6   │ 0.99x   │
│ go       │ 46.1 ± 0.8  │ 46.6 ± 0.8   │ 0.98x   │
└──────────┴─────────────┴──────────────┴─────────┘

Interpretation: All languages within 2% - FFI overhead negligible at this size.
```

### Regression Detection

Benchmarks enable performance regression detection in CI:

```yaml
# .github/workflows/benchmarks.yml
- name: Run benchmarks
  run: polyarray run-benchmarks --output current.json

- name: Compare with baseline
  run: |
    polyarray compare-benchmarks baseline.json current.json --threshold 5%
    # Fails if any benchmark regresses >5%
```

---

## Statistical Methodology

### Timing Requirements

| Requirement | Value | Rationale |
|-------------|-------|-----------|
| Warmup iterations | 3 minimum | JIT compilation, cache warming |
| Measurement iterations | 5 minimum | Statistical significance |
| Min time per benchmark | 0.1 seconds | Reduce timer granularity effects |
| Max time per benchmark | 60 seconds | Practical CI limits |

### Reported Statistics

| Statistic | Description |
|-----------|-------------|
| `value` | Median of measurements |
| `lower_value` | 2.5th percentile (95% CI lower) |
| `upper_value` | 97.5th percentile (95% CI upper) |

**Why median?** More robust to outliers than mean. GC pauses, OS scheduling, and thermal throttling cause right-skewed distributions.

### Outlier Handling

Measurements are filtered using the IQR method:
- Compute Q1 (25th percentile) and Q3 (75th percentile)
- IQR = Q3 - Q1
- Discard measurements < Q1 - 1.5×IQR or > Q3 + 1.5×IQR
- Report median of remaining measurements

---

## Benchmark Tiers

Analogous to testing tiers, benchmark tiers define what's measured when:

### Tier 1: CI Smoke (Every Commit)

- 3 operations: `dot`, `gemv`, `gemm`
- 2 dtypes: `f32`, `f64`
- 2 sizes per operation
- Single-threaded only

**Purpose:** Catch catastrophic regressions quickly.

### Tier 2: Release (Pre-Release)

- All operations
- All dtypes
- Full size progression
- Single-threaded only

**Purpose:** Complete performance characterization.

### Tier 3: Full (On-Demand)

- All operations
- All dtypes
- Full size progression
- Multi-threaded configurations
- Multiple backends

**Purpose:** Backend comparison, scaling analysis.

---

## Annotations Example

Complete annotation with benchmark configuration:

```yaml
# annotations/cblas_level3.yml
operations:
  gemm:
    name: gemm
    level: 3
    pattern: matrix_matrix  # Carries metadata: complexity=cubic, flops="2*m*n*k",
                            # dimensions=[m,n,k], sizes=[64,128,256,512,1024,2048]
    description: "General matrix-matrix multiply: C = alpha*A*B + beta*C"

    # Optional: override default sizes from pattern metadata
    bench_sizes:
      - { m: 64, n: 64, k: 64 }
      - { m: 256, n: 256, k: 256 }
      - { m: 1024, n: 1024, k: 1024 }
      - { m: 2048, n: 2048, k: 2048 }
      # Non-square cases
      - { m: 4096, n: 128, k: 128 }
      - { m: 128, n: 4096, k: 128 }

    # Optional: parameterization axes
    bench_params:
      trans_a: [no_trans, trans]
      trans_b: [no_trans, trans]

    variants:
      sgemm:
        c_name: cblas_sgemm
        dtype: f32
        # Inherits pattern metadata from operation

      dgemm:
        c_name: cblas_dgemm
        dtype: f64

      cgemm:
        c_name: cblas_cgemm
        dtype: c64
        # Complex may have different optimal sizes
        bench_sizes:
          - { m: 64, n: 64, k: 64 }
          - { m: 256, n: 256, k: 256 }
          - { m: 512, n: 512, k: 512 }
          - { m: 1024, n: 1024, k: 1024 }
```

---

## Validation Rules

### Required Primitives

| Field | Scope | Validation |
|-------|-------|------------|
| `pattern` | Operation | MUST be present; pattern metadata provides benchmark config |

### Consistency Checks

| Check | Rule |
|-------|------|
| Pattern metadata | Pattern MUST exist in type system with all metadata fields |
| Size validity | All sizes must be positive integers |
| Param validity | Param values must match operation's param constraints |
| Dimension validity | bench_sizes dimensions must match pattern.dimensions |

### CLI Validation

```bash
$ polyarray validate --check benchmarks

Validating benchmark annotations...
✓ 47 operations have valid pattern
✓ All patterns have complete metadata (complexity, flops_template, dimensions, size_progression)
✓ All bench_sizes are valid
✓ All bench_params match operation constraints
✓ All dimension names in bench_sizes match pattern metadata
```

---

## Future Extensions

### Planned (v0.6)

- Memory bandwidth metrics (GB/s)
- Roofline model integration
- Automatic size selection based on cache hierarchy

### Considered (v1.0+)

- Hardware counter integration (PAPI, perf)
- GPU benchmark support (cuBLAS, rocBLAS)
- Distributed benchmark coordination

---

## Cross-References

- **Pattern metadata:** See `schema/types.yml` for `OperationPattern` with computational metadata
- **Type system:** See `type-system.md` for `OperationPattern` metadata fields
- **Derived fields:** See `annotation-fields.md` for `bench_*` derived fields
- **Testing:** See `testing-strategy.md` for correctness testing (not performance)
- **Testing tiers:** See `testing-tiers.md` for CI strategy
- **Pipeline:** See `pipeline.md` for where benchmark enrichment runs
