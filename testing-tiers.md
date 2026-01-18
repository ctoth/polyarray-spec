# Testing Tier Matrix

**Status:** Normative
**Version:** 0.9-candidate

This document defines which (Backend × Language × Binding × Platform) combinations are guaranteed to work vs best-effort. The combinatorial explosion requires a testing strategy with explicit tiers.

---

## Overview

**The problem:** With 7 backends × 12 languages × variable bindings × 3 platforms, we have hundreds of potential combinations. Testing all of them on every commit is infeasible.

**The solution:** Define three testing tiers with different guarantees:

| Tier | When Tested | Guarantee | Failure Response |
|------|-------------|-----------|------------------|
| **Tier 1** | Every commit (CI) | Must work, blocks merge | Fix immediately |
| **Tier 2** | Every release candidate | Should work, blocks release | Fix before release |
| **Tier 3** | Best-effort | May work, community-supported | Fix when practical |

---

## Tier 1: Continuous Integration

**Tested:** On every commit to main branch

**Guarantee:** These combinations are guaranteed to work. CI failures block merges.

### Matrix

| Backend | Language | Binding | Platform | Notes |
|---------|----------|---------|----------|-------|
| mock | rust | unsafe-ffi | native | Reference implementation |
| mock | python | ctypes | native | Primary scripting target |
| mock | c | direct | native | FFI baseline |
| openblas | rust | unsafe-ffi | native | Production backend + memory-safe target |
| openblas | python | ctypes | native | Most common use case |
| openblas | go | cgo | native | Systems programming + GC interaction |
| openblas | java | panama | native | JVM ecosystem coverage |
| mock | typescript | wasm | wasm | Browser deployment validation |
| openblas | zig | direct | native | Modern systems language |

**Total:** 9 combinations

**Note:** WASM testing uses `mock` backend, not OpenBLAS. Cross-compiling OpenBLAS to `wasm32-wasi` is experimental (Tier 3) due to assembly dependencies and build complexity.

### Rationale

**Why these combinations:**

1. **mock + rust/python/c:** Minimal backend ensures generator correctness without external dependencies. Tests the codegen, not BLAS implementations.

2. **openblas + rust:** OpenBLAS is the most portable BLAS. Rust has the strictest memory safety requirements, catching the most bugs.

3. **openblas + python:** Most common scientific computing use case. NumPy users will migrate to this.

4. **openblas + go:** Tests CGo FFI patterns and GC interaction with native memory. Important for cloud-native deployments.

5. **openblas + java:** JVM ecosystem is massive. Panama FFI is the modern approach. Validates MemorySegment lifecycle handling.

6. **openblas + zig:** Modern systems language with unique memory model. Tests direct FFI without runtime overhead.

7. **mock + typescript (WASM):** WASM platform validation with mock backend. Uses mock because cross-compiling OpenBLAS to WASM is not practical for CI.

**Why NOT others in Tier 1:**
- MKL: Proprietary, requires license, not available in free CI runners
- BLIS: Less common, validates same code paths as OpenBLAS
- Accelerate: macOS only, not available on Linux CI runners

### CI Configuration

```yaml
# .github/workflows/metacompiler-tier1.yml
name: Tier 1 Tests

on: [push, pull_request]

jobs:
  tier1:
    strategy:
      matrix:
        include:
          - backend: mock
            language: rust
            binding: unsafe-ffi
            platform: native

          - backend: mock
            language: python
            binding: ctypes
            platform: native

          - backend: mock
            language: c
            binding: direct
            platform: native

          - backend: openblas
            language: rust
            binding: unsafe-ffi
            platform: native

          - backend: openblas
            language: python
            binding: ctypes
            platform: native

          - backend: openblas
            language: go
            binding: cgo
            platform: native

          - backend: openblas
            language: java
            binding: panama
            platform: native

          - backend: openblas
            language: typescript
            binding: wasm
            platform: wasm

          - backend: openblas
            language: zig
            binding: direct
            platform: native

    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install backend
        run: |
          if [ "${{ matrix.backend }}" = "openblas" ]; then
            sudo apt-get install -y libopenblas-dev
          fi

      - name: Generate bindings
        run: |
          python codegen.py \
            --lang ${{ matrix.language }} \
            --backend ${{ matrix.backend }} \
            --binding ${{ matrix.binding }} \
            --spec annotations/*.yml \
            --out generated/${{ matrix.language }}

      - name: Build generated code
        run: |
          cd generated/${{ matrix.language }}
          # Language-specific build command
          make build

      - name: Run tests
        run: |
          cd generated/${{ matrix.language }}
          make test

      - name: Validate idempotence
        run: |
          # Generate again, should be identical
          python codegen.py \
            --lang ${{ matrix.language }} \
            --backend ${{ matrix.backend }} \
            --out generated/${{ matrix.language }}_v2
          diff -r generated/${{ matrix.language }} generated/${{ matrix.language }}_v2
```

### Test Coverage Requirements (Tier 1)

For each Tier 1 combination, the following must pass:

#### Generator Tests
- All unit tests in `tests/unit/`
- All property tests in `tests/property/`
- Validation: `polyarray validate --backend <B> --lang <L>`

#### Generated Code Tests
- **Syntax validity:** Generated code compiles/parses without errors
- **FFI smoke test:** Can load BLAS library and call one function
- **Array API smoke test:** Can create array and call one method
- **Memory safety:** No leaks detected (valgrind for C, sanitizers for Rust)
- **Idempotence:** Generate twice → byte-identical output

#### Integration Tests
- **BLAS correctness:** At least 3 operations per level (dot, gemv, gemm)
- **Fixture validation:** Generated test matches NumPy oracle
- **Error handling:** Precondition violations raise expected errors

**Minimum operations tested per tier 1 combination:**
- Level 1: `dot`, `nrm2`, `axpy` (3 operations)
- Level 2: `gemv`, `ger`, `trmv` (3 operations)
- Level 3: `gemm`, `trmm`, `symm` (3 operations)

Total: 9 operations × 4 variants (f32, f64, c64, c128) = 36 variant tests minimum

**Rationale:** These operations cover the major patterns (reduction, transform, matrix-vector, matrix-matrix) and all dtypes. If these work, the rest likely work.

---

## Tier 2: Release Validation

**Tested:** On release candidates (pre-release tag)

**Guarantee:** These combinations should work. Failures block release but not individual commits.

### Matrix

Tier 2 includes **all Tier 1 combinations** plus:

| Backend | Language | Binding | Platform | Notes |
|---------|----------|---------|----------|-------|
| mkl | rust | unsafe-ffi | native | High-performance backend |
| mkl | python | ctypes | native | Intel optimization |
| mkl | go | cgo | native | MKL + Go ecosystem |
| blis | rust | unsafe-ffi | native | Alternative backend validation |
| blis | python | ctypes | native | BLIS + Python |
| openblas | typescript | wasm | wasm | OpenBLAS+WASM experimental (requires emscripten build) |
| mock | go | cgo | native | Go codegen without BLAS deps |
| mock | java | panama | native | Java codegen without BLAS deps |

**Total:** 9 (Tier 1) + 8 (additional) = 17 combinations

### Rationale

**Why tier 2 (not tier 1):**
- **MKL:** Requires Intel license, not available in free GitHub Actions runners. Tested on self-hosted runners or manually before release.
- **BLIS:** Less common backend, validates backend abstraction works beyond OpenBLAS.
- **mock + other languages:** Validates codegen without BLAS compilation overhead.

**Why NOT tier 1:**
- CI resource constraints: MKL licensing requires self-hosted runners
- Incremental value: These combinations validate backend/binding edge cases that rarely break when tier 1 passes

### Release Validation Process

```bash
# Run tier 2 validation before tagging release
make test-tier2

# If all pass:
git tag v0.5.0
git push origin v0.5.0

# If any fail:
# 1. File issue
# 2. Fix or document limitation
# 3. Re-test
# 4. Retry release
```

### CI Configuration (Release Only)

```yaml
# .github/workflows/metacompiler-tier2.yml
name: Tier 2 Tests

on:
  push:
    tags:
      - 'v*'  # Only on version tags

jobs:
  tier2:
    strategy:
      matrix:
        include:
          # ... all tier 1 combinations ...

          - backend: openblas
            language: go
            binding: cgo
            platform: native

          - backend: openblas
            language: java
            binding: panama
            platform: native

          # ... etc
```

### Test Coverage Requirements (Tier 2)

Same as Tier 1 requirements, but tested less frequently.

**Allowed relaxations:**
- Fixture validation: 50% coverage instead of 100% (spot-check)
- Operations tested: 2 per level instead of 3
- Memory leak detection: Optional (best-effort)

---

## Tier 3: Community Supported

**Tested:** On-demand, not in CI

**Guarantee:** May work. Contributions welcome. Failures tracked as issues but don't block releases.

### Matrix

Everything not in Tier 1 or Tier 2, including:

| Backend | Language | Binding | Platform | Status |
|---------|----------|---------|----------|--------|
| accelerate | rust | unsafe-ffi | native | Apple Silicon only |
| accelerate | python | ctypes | native | macOS only |
| libflame | rust | unsafe-ffi | native | Experimental |
| openblas | haskell | FFI | native | Proof of concept |
| openblas | pascal | FFI | native | Niche use case |
| mock | zig | direct | embedded | Future platform |
| * | python | pyo3 | native | Alternative Python binding |

**Total:** ~20+ combinations

### Rationale

**Why tier 3:**
- **Platform-specific:** Accelerate only works on macOS, not available in Linux CI
- **Experimental:** libflame backend, pyo3 binding, haskell/pascal languages are under development
- **Niche use cases:** Small user base, community-maintained
- **Future platforms:** Embedded target not yet implemented

**Community support model:**
- Tier 3 combinations ship "as-is"
- Issues accepted, PRs reviewed
- No guarantee of timely fixes
- May be deprecated if unmaintained

### Testing Approach

**No CI:** Tier 3 combinations are not run in automated CI.

**Manual testing:**
- Maintainers test on local hardware (e.g., macOS for Accelerate)
- Community members report issues
- Smoke tests only (not full test suite)

**Documentation requirements:**
- Each tier 3 combination has a README with:
  - Known limitations
  - Platform requirements
  - Manual build instructions
  - Test instructions
  - Last verified version

**Example:** `generated/python-pyo3/README.md`
```markdown
# Python PyO3 Bindings (Tier 3)

**Status:** Experimental
**Last verified:** v0.4.0
**Platform:** Linux, macOS (x86_64, aarch64)

## Limitations
- Requires Rust toolchain installed
- Build time ~5min (compiles Rust extension)
- NumPy compatibility: 1.24+

## Build
```bash
cd generated/python-pyo3
pip install maturin
maturin develop --release
```

## Test
```bash
pytest tests/
```

## Known Issues
- Complex dtypes fail on Windows (#234)
- Memory leak in array cleanup (#245)
```

---

## Tier Assignment Criteria

**How to decide which tier for a new combination:**

### Tier 1 Criteria (ALL must hold)

1. **Availability:** Backend and language toolchain available in GitHub Actions Linux runners
2. **Popularity:** Language in top 20 on TIOBE index OR backend is most common in domain
3. **Representativeness:** Covers a unique architectural pattern (FFI style, memory model, platform)
4. **Stability:** Language and backend APIs stable (not pre-1.0)
5. **Speed:** Full test suite completes in <5 minutes

**Example:** openblas + python (ctypes) meets all criteria:
- Available: Yes (apt install)
- Popularity: Yes (Python #1, NumPy dominant)
- Representative: Yes (dynamic FFI, GC memory)
- Stability: Yes (both stable for years)
- Speed: Yes (~3 min)

### Tier 2 Criteria (MOST must hold)

1. **Availability:** Can be tested in CI with extra setup (license, manual install)
2. **Popularity:** Significant user base (even if smaller than tier 1)
3. **Strategic value:** Important for adoption (e.g., JVM ecosystem via Java)
4. **Complementary:** Tests different code paths than tier 1

**Example:** mkl + rust meets tier 2 (not tier 1):
- Availability: No (requires Intel license) ❌
- Popularity: Yes (MKL widely used in HPC)
- Strategic: Yes (validates multi-backend support)
- Complementary: Yes (different BLAS impl)

Verdict: Tier 2 (important but can't test on every commit)

### Tier 3 Criteria (ANY hold)

1. **Platform-specific:** Requires specific hardware/OS (macOS, embedded)
2. **Experimental:** Pre-1.0, API unstable
3. **Niche:** Small user base (<1000 users estimated)
4. **Maintenance:** Maintained by external contributors, not core team

**Example:** haskell bindings meet tier 3:
- Platform-specific: No
- Experimental: Yes (Haskell bindings are proof-of-concept)
- Niche: Yes (small Haskell + BLAS overlap)
- Maintenance: Yes (community contribution)

Verdict: Tier 3 (accept contributions but don't guarantee)

---

## Tier Migration

**Promoting from Tier 3 → Tier 2:**

Requirements:
- Active maintainer commits to support
- Passing test suite (same requirements as tier 2)
- CI setup documented and working
- At least one successful release cycle

**Promoting from Tier 2 → Tier 1:**

Requirements:
- High demand (GitHub issues/requests)
- Proven stability (3+ releases without regressions)
- Fast CI time (<5 min for full test suite)
- Core team bandwidth to maintain

**Demoting Tier 1 → Tier 2 or Tier 3:**

Only for critical reasons:
- CI infrastructure changes (e.g., backend no longer available)
- Unsustainable maintenance burden
- Language/backend deprecated upstream

Process:
1. Announce intent (1 release cycle warning)
2. Gather community feedback
3. Provide migration path (alternative combination)
4. Execute demotion

**Example:** If Python 2 support existed (hypothetical), it would be demoted from tier 1 to tier 3 post-EOL.

---

## Current Tier Assignments (v0.5)

### Tier 1 (9 combinations)
- mock + rust/python/c (native)
- openblas + rust/python/go/java/zig (native)
- mock + typescript (wasm)

### Tier 2 (8 additional combinations)
- mkl + rust/python/go (native)
- blis + rust/python (native)
- openblas + typescript (wasm) - experimental
- mock + go/java (native)

### Tier 3 (all others)
- accelerate + * (native/macOS only)
- libflame + * (experimental)
- haskell/pascal bindings (niche)
- pyo3 binding (experimental)
- embedded platform (future)

**Total tested combinations:**
- Tier 1: 9
- Tier 2: 17 (including tier 1)
- Tier 3: ~20+ (best-effort)

---

## Special Cases

### WASM Platform

**Tier 1:** mock + typescript (wasm)
- WASM platform validation with mock backend
- Validates platform constraints are enforced
- Critical for browser deployment story
- Uses mock because OpenBLAS cross-compilation to WASM is complex

**Tier 2:** openblas + typescript (wasm)
- Experimental: requires emscripten build of OpenBLAS
- Tests real BLAS operations in browser
- Not in Tier 1 due to CI complexity (assembly, build time)

**Why no other WASM combinations:**
- Other languages don't have mature WASM FFI yet
- Zig WASM backend in development (will be tier 3 when ready)

### Complex Dtypes

**Problem:** Not all bindings support complex dtypes (c64, c128).

**Strategy:**
- Tier 1 tests include complex variants where supported
- Bindings declare `supports_complex: true/false` in config
- Availability computation marks unsupported variants as `binding_limited`
- CI validates error handling for unsupported combinations

**Example:** Python ctypes supports complex (uses `ctypes.c_float * 2` for interleaved real/imag). Java Panama gains complex support in JDK 21+ via `MemoryLayout.sequenceLayout(2, JAVA_FLOAT)`. For JDK < 21, complex variants are marked `binding_limited`. Both Python and Java are tier 1/2, but complex variant tests are conditional on binding capability.

### Backend Extensions

**Problem:** OpenBLAS has `amax`/`amin`, MKL has different extensions.

**Strategy:**
- Extensions are tier 2+ only (not tested in every commit)
- Availability computation includes extension operations
- Tier 1 tests only standard BLAS/LAPACK operations
- Tier 2 validates extension operations for backends that provide them

---

## Combinatorial Coverage Analysis

### Full Matrix

| Dimension | Count |
|-----------|-------|
| Backends | 7 (mock, openblas, mkl, blis, accelerate, libflame, zig-blas) |
| Languages | 12 (rust, python, c, go, java, typescript, zig, haskell, pascal, python-pyo3, zig-wasm, c-embedded) |
| Platforms | 3 (native, wasm, embedded) |

**Theoretical combinations:** 7 × 12 × 3 = 252

**Actually valid combinations:** ~80 (many are nonsensical: e.g., haskell on wasm, mkl on embedded)

**Tested combinations:**
- Tier 1: 6 (0.75% of theoretical, 7.5% of valid)
- Tier 1+2: 13 (1.6% of theoretical, 16% of valid)
- Tier 1+2+3: ~35 (4.4% of theoretical, 44% of valid)

### Coverage Strategy

**Vertical coverage (backend depth):**
- Tier 1 tests 2/7 backends (mock, openblas) = 29%
- Tier 2 tests 4/7 backends (+mkl, blis) = 57%
- Tier 3 tests 7/7 backends (all) = 100%

**Horizontal coverage (language breadth):**
- Tier 1 tests 7/12 languages (rust, python, c, go, java, typescript, zig) = 58%
- Tier 2 tests 7/12 languages (same, MKL/BLIS coverage) = 58%
- Tier 3 tests 12/12 languages (all) = 100%

**Platform coverage:**
- Tier 1 tests 2/3 platforms (native, wasm) = 67%
- Tier 2 tests 2/3 platforms (same) = 67%
- Tier 3 tests 3/3 platforms (+embedded) = 100%

**Rationale:** Tier 1 provides enough coverage to catch most bugs (different memory models, FFI styles, platforms). Tier 2 expands language/backend coverage. Tier 3 fills gaps for niche use cases.

---

## Test Execution Time

**Tier 1 CI runtime:**
- 9 combinations × ~5 min each = 45 min total
- Run in parallel (GitHub Actions matrix) = ~7-10 min wall time
- **Acceptable:** Does not block development velocity

**Tier 2 CI runtime:**
- 17 combinations × ~5-10 min each = 85-170 min total
- Run in parallel = ~12-18 min wall time
- **Acceptable:** Only on release tags, not every commit

**Tier 3 runtime:**
- Not in CI, manual testing only
- Estimated 20+ combinations × 10 min = 200+ min
- **Unacceptable for CI:** Too slow, only on-demand

---

## Quality Gates

### Tier 1 Gate (Required for Merge)
```bash
# All tier 1 tests must pass
make test-tier1

# Exit code 0 → can merge
# Exit code != 0 → blocked
```

### Tier 2 Gate (Required for Release)
```bash
# All tier 2 tests must pass
make test-tier2

# Exit code 0 → can tag release
# Exit code != 0 → fix or document limitation
```

### Tier 3 Gate (Best Effort)
```bash
# Run manually before major release
make test-tier3

# Failures → file issues but don't block
```

---

## Maintenance Responsibilities

| Tier | Who Maintains | Response Time |
|------|---------------|---------------|
| Tier 1 | Core team | Immediate (same day) |
| Tier 2 | Core team | 1 week for releases |
| Tier 3 | Community + core team | Best effort (no SLA) |

**Tier 1 failures:**
- Revert breaking change if no quick fix
- Hotfix within 24 hours
- Postmortem if failure escapes CI

**Tier 2 failures:**
- Fix before release (may delay release)
- Document workaround if fix is complex
- Acceptable to ship with known issue if tier 3

**Tier 3 failures:**
- File issue, tag with tier-3 label
- Accept PRs from community
- May close as "won't fix" if too niche

---

## Expansion Strategy

**Adding new backends:**
1. Start in tier 3 (experimental)
2. Promote to tier 2 after 1 successful release
3. Consider tier 1 if demand is high + CI is fast

**Adding new languages:**
1. Start in tier 3 (experimental)
2. Promote to tier 2 once test suite passes
3. Consider tier 1 if in top 10 languages + unique architecture

**Adding new platforms:**
- WASM already in tier 1 (critical for web)
- Embedded will start tier 3 (hardware-dependent)
- GPU/CUDA future tier 2 (high-performance niche)

---

## Versioning and Stability

**Tier 1 stability guarantee:**
- No breaking changes to tier 1 combinations without major version bump
- Generated code for tier 1 is considered stable API surface
- Deprecation warnings required 1 release cycle before removal

**Tier 2 stability guarantee:**
- May break in minor releases if needed (with warning in changelog)
- 1 release cycle deprecation warning preferred but not required

**Tier 3 stability guarantee:**
- No stability guarantee
- May break at any time
- Caveat emptor

---

## Cross-References

- **Debug tooling:** See `debug-tooling.md` for validation commands
- **Testing strategy:** See `testing-strategy.md` for metacompiler tests
- **CI configuration:** See `.github/workflows/metacompiler-tier1.yml`
- **Pipeline stages:** See `pipeline.md` for what gets tested at each stage
- **Availability computation:** See `entities.md` for GenerationTarget definition
