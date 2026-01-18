# Debug Tooling Implementation Checklist

**Status:** Implementation Guide
**Version:** 0.1

This document provides an implementation roadmap for the debug tooling and testing tier matrix specified in `debug-tooling.md` and `testing-tiers.md`.

---

## Phase 1: Core Infrastructure (Week 1-2)

### Registry Instrumentation

- [x] Extend `DerivationRegistry` class with trace mode
  - [x] Add `enrich(..., trace=False)` parameter
  - [x] Implement `_enrich_with_trace()` method
  - [x] Capture input resolution for each derivation
  - [x] Capture execution path and intermediate values
  - [x] Return `(enriched_entity, trace_log)` tuple in trace mode

- [x] Add `explain()` method to registry
  - [x] Show derivation function for a field
  - [x] Display JMESPath queries and resolved values
  - [ ] List downstream derivations that depend on this field

- [x] Add `document()` method to registry
  - [x] Generate markdown documentation of all derivations
  - [x] Include scope, inputs, queries, and rules
  - [x] Output dependency graph in ASCII or DOT format

### Validation Framework

- [x] Create `polyarray/metacompiler/validation.py`
  - [x] `ValidationRunner` class
  - [x] `validate_loading()` method
  - [x] `validate_enrichment()` method with protocol checks
  - [x] `validate_availability()` method
  - [x] `validate_rendering()` method (dry-run)
  - [x] `ValidationReport` class with formatted output

- [ ] Protocol well-formedness validation
  - [ ] Create-before-use check
  - [ ] Use-before-consume check
  - [ ] Single-consume check
  - [ ] Nested cleanup check (child before parent)
  - [ ] Integration with enrichment stage

### Formatting and Pretty Printing

- [x] Create `polyarray/metacompiler/formatting.py`
  - [x] `format_entity_tree()` - ASCII tree with [P]/[D] markers
  - [x] `format_trace()` - Execution trace with control flow
  - [x] `format_dependency_graph()` - ASCII dependency visualization
  - [x] `format_validation_report()` - Colored output with ✓/✗

---

## Phase 2: CLI Commands (Week 3-4)

### Command Infrastructure

- [x] Create `polyarray/cli/` package
  - [x] `__main__.py` - Entry point for `polyarray` command
  - [x] `commands/` - Subcommand modules
  - [x] `utils.py` - Shared CLI utilities

- [ ] Set up argument parsing
  - [ ] Use `argparse` with subcommands
  - [ ] Common arguments: `--backend`, `--lang`, `--format`, `--verbose`
  - [ ] Exit code conventions (0=success, 1=error, 2=invalid args)

### `polyarray inspect`

- [x] Create `cli/commands/inspect.py`
  - [x] Load and enrich operation
  - [x] Filter to specific variant if provided
  - [x] Annotate primitive vs derived fields
  - [x] Output formats: YAML (default), JSON, pretty tree
  - [x] `--show-queries` flag
  - [x] `--scope` filter
  - [x] `--fields` filter (comma-separated)

- [ ] Testing
  - [ ] Unit test: inspect operation exists
  - [ ] Unit test: inspect with variant filter
  - [ ] Unit test: JSON output format
  - [ ] Unit test: error handling (operation not found)
  - [ ] Integration test: inspect real operation

### `polyarray trace`

- [x] Create `cli/commands/trace.py`
  - [x] Enable trace mode in registry
  - [x] Intercept derivation execution
  - [x] Show input resolution with JMESPath queries
  - [ ] Highlight control flow path taken
  - [ ] List downstream derivations
  - [x] `--graph` mode for dependency visualization
  - [x] `--all-variants` for variant-level fields
  - [x] `--method` flag for method-level fields

- [ ] Testing
  - [ ] Unit test: trace operation-level field
  - [ ] Unit test: trace variant-level field
  - [ ] Unit test: trace method-level field
  - [ ] Unit test: graph mode output
  - [ ] Integration test: trace complex derivation chain

### `polyarray validate`

- [x] Create `cli/commands/validate.py`
  - [x] Run all 4 pipeline stages
  - [ ] Verbose mode with detailed diagnostics
  - [ ] `--all` mode for all backend × language combinations
  - [x] `--stage` filter for specific stage
  - [x] Colored output (green ✓, red ✗, yellow ⚠)
  - [x] Exit code based on validation result

- [ ] Testing
  - [ ] Unit test: validation passes
  - [ ] Unit test: validation fails (protocol error)
  - [ ] Unit test: validation fails (derivation error)
  - [ ] Integration test: validate tier 1 combination

### `polyarray list-fields`

- [x] Create `cli/commands/list_fields.py`
  - [x] Show primitive fields for scope
  - [x] Show derived fields for scope
  - [x] Include JMESPath queries with `--show-queries`
  - [ ] Show dependency graph with `--show-dependencies`

- [ ] Testing
  - [ ] Unit test: list operation fields
  - [ ] Unit test: list variant fields
  - [ ] Unit test: show queries flag

### `polyarray diff`

- [x] Create `cli/commands/diff.py`
  - [x] Load operation for both backends
  - [x] Compare primitive and derived fields
  - [ ] Show availability differences
  - [ ] Highlight backend-specific extensions
  - [ ] Colorized output

- [ ] Testing
  - [ ] Unit test: diff same operation, different backends
  - [ ] Unit test: diff with extension differences

### `polyarray graph`

- [x] Create `cli/commands/graph.py`
  - [x] ASCII dependency graph (default)
  - [x] DOT format output for Graphviz
  - [x] `--scope` filter
  - [ ] Topological sort order annotation

- [ ] Testing
  - [ ] Unit test: ASCII graph output
  - [ ] Unit test: DOT format output
  - [ ] Integration test: visualize full registry

---

## Phase 3: Testing Tier Infrastructure (Week 5-6)

### CI Configuration

- [ ] Create `.github/workflows/metacompiler-tier1.yml`
  - [ ] Matrix strategy for 6 tier 1 combinations
  - [ ] Generate bindings step
  - [ ] Build generated code step
  - [ ] Run tests step
  - [ ] Idempotence check step
  - [ ] Runs on every push to main

- [ ] Create `.github/workflows/metacompiler-tier2.yml`
  - [ ] Matrix strategy for 13 tier 2 combinations
  - [ ] Same steps as tier 1
  - [ ] Only runs on version tags (`v*`)

- [ ] Create `Makefile` targets
  - [ ] `make test-tier1` - Run tier 1 tests locally
  - [ ] `make test-tier2` - Run tier 2 tests locally
  - [ ] `make test-tier3` - Run tier 3 tests manually
  - [ ] `make validate-all` - Run validation for all tiers

### Test Suite Organization

- [ ] Update `tests/` directory structure
  - [ ] `tests/tier1/` - Tier 1 specific tests
  - [ ] `tests/tier2/` - Tier 2 specific tests
  - [ ] `tests/tier3/` - Tier 3 specific tests (manual)
  - [ ] `tests/integration/test_tiers.py` - Tier validation tests

- [ ] Fixture coverage tests
  - [ ] Verify minimum 36 variant tests for tier 1
  - [ ] Verify 9 operations × 4 dtypes = 36 combinations
  - [ ] Test coverage: dot, nrm2, axpy (level 1), gemv, ger, trmv (level 2), gemm, trmm, symm (level 3)

### Generated Code Tests

- [ ] Create test templates for each language
  - [ ] `generated/{lang}/tests/test_tier1.{ext}` - Tier 1 smoke tests
  - [ ] Syntax validity checks (compile/parse)
  - [ ] FFI smoke test (load library, call one function)
  - [ ] Array API smoke test (create array, call one method)
  - [ ] Memory safety checks (valgrind for C, sanitizers for Rust)

- [ ] Integration with language build systems
  - [ ] Rust: `cargo test`
  - [ ] Python: `pytest`
  - [ ] C: `make test` with valgrind
  - [ ] Go: `go test`
  - [ ] Java: `mvn test` or `gradle test`
  - [ ] TypeScript: `npm test`
  - [ ] Zig: `zig build test`

---

## Phase 4: Documentation and Examples (Week 7)

### User Documentation

- [x] Create `docs/debug-guide.md` - User guide for debug commands
  - [x] Common debugging scenarios
  - [x] Example workflows (debugging unavailable variant, tracing derivation)
  - [ ] Troubleshooting guide

- [ ] Create `docs/testing-guide.md` - Guide for testing contributions
  - [ ] How to run tier 1 tests locally
  - [ ] How to add new test cases
  - [ ] How to promote from tier 3 → tier 2

- [x] Update `README.md` with debug tooling section
  - [x] Quick start for debug commands
  - [ ] Link to full documentation

### Examples and Tutorials

- [ ] Create `examples/debug-workflows/` directory
  - [ ] `01-inspect-operation.sh` - Inspect command walkthrough
  - [ ] `02-trace-derivation.sh` - Trace command walkthrough
  - [ ] `03-validate-backend.sh` - Validation workflow
  - [ ] `04-compare-backends.sh` - Diff command usage

- [ ] Record asciinema demos (optional)
  - [ ] Demo: Debugging unavailable variant
  - [ ] Demo: Tracing complex derivation
  - [ ] Demo: Validating new backend

---

## Phase 5: Testing and Refinement (Week 8)

### Comprehensive Testing

- [ ] Unit test coverage
  - [ ] All CLI commands
  - [ ] All validation stages
  - [ ] All formatting functions
  - [ ] Edge cases (missing operation, invalid backend, etc.)

- [ ] Integration test coverage
  - [ ] End-to-end `inspect` workflow
  - [ ] End-to-end `trace` workflow
  - [ ] End-to-end `validate` workflow
  - [ ] Tier 1 CI workflow (mock run)

- [ ] Property-based tests
  - [ ] Idempotence: inspect twice = same output
  - [ ] Determinism: validate twice = same result
  - [ ] Completeness: all fields shown in inspect

### User Acceptance Testing

- [ ] Internal dogfooding
  - [ ] Use debug commands to debug real issues
  - [ ] Collect feedback on usability
  - [ ] Refine output formatting based on feedback

- [ ] Community preview (optional)
  - [ ] Share draft with early adopters
  - [ ] Gather feedback on CLI ergonomics
  - [ ] Iterate based on real usage

### Performance Optimization

- [ ] Benchmark trace mode overhead
  - [ ] Target: <10% slowdown vs normal enrichment
  - [ ] Optimize trace logging if needed

- [ ] Benchmark validation runtime
  - [ ] Tier 1: Must complete in <5 min wall time
  - [ ] Tier 2: Target <15 min wall time
  - [ ] Cache enriched specs if needed

---

## Phase 6: Release (Week 9)

### Finalization

- [ ] Code review
  - [ ] Security review (CLI argument injection, path traversal)
  - [ ] Performance review (no regressions)
  - [ ] API review (CLI flags, output formats)

- [ ] Documentation review
  - [ ] Spelling and grammar
  - [ ] Code examples tested
  - [ ] Cross-references verified

- [ ] Release notes
  - [ ] New features section (debug CLI commands)
  - [ ] Testing tier matrix section
  - [ ] Migration guide (none needed, additive changes)

### Deployment

- [ ] Merge to main branch
  - [ ] All tier 1 tests passing
  - [ ] All new tests passing
  - [ ] Documentation updated

- [ ] Tag release
  - [ ] Version bump (0.5.0 → 0.6.0, minor version for new features)
  - [ ] Trigger tier 2 CI
  - [ ] Verify tier 2 tests pass

- [ ] Publish
  - [ ] GitHub release with notes
  - [ ] Announce in changelog
  - [ ] Update documentation site (if exists)

---

## Success Criteria

### Debug Tooling

- [ ] All 6 debug commands implemented and tested
- [ ] CLI help documentation complete
- [ ] At least 3 real-world debugging scenarios documented
- [ ] User feedback: "Debug tooling makes derivation logic understandable"

### Testing Tiers

- [ ] Tier 1 CI running on every commit (6 combinations)
- [ ] Tier 2 CI running on release tags (13 combinations)
- [ ] Tier 3 documentation complete with manual test instructions
- [ ] Zero tier 1 failures in 1 week of live usage

### Overall Quality

- [ ] All new code has >90% test coverage
- [ ] No regressions in existing functionality
- [ ] Documentation rated "clear and helpful" by 3+ reviewers
- [ ] Ready for A+ metacompiler review

---

## Dependencies

### External

- Python 3.11+ (for implementation)
- pytest, hypothesis, syrupy (testing)
- PyYAML, jinja2, jmespath (already dependencies)
- GitHub Actions (CI infrastructure)

### Internal

- Derivation registry (exists, needs instrumentation)
- Pipeline stages (exist, need validation wrappers)
- Protocol validation (needs implementation)
- Fixture caching (exists, may need refinement)

### Blocking

- None (all features are additive, no breaking changes)

---

## Risk Mitigation

### Risk: Trace mode overhead too high

**Impact:** Trace mode unusable for large specs
**Mitigation:**
- Lazy evaluation of trace logs
- Optional depth limiting (only trace first N levels)
- Cache-friendly trace storage

### Risk: Tier 1 CI too slow

**Impact:** Developer velocity reduced
**Mitigation:**
- Parallel execution (already planned)
- Aggressive caching (fixture cache, build cache)
- Skip redundant tests (if spec unchanged)

### Risk: Validation false positives

**Impact:** Developers ignore validation warnings
**Mitigation:**
- High-quality error messages
- Distinguish errors (must fix) from warnings (should investigate)
- Escape hatch for known issues

### Risk: Community adoption of tier 3

**Impact:** Maintenance burden for niche combinations
**Mitigation:**
- Clear tier 3 disclaimer ("best effort")
- Require external maintainer commitment
- Deprecation policy for abandoned tier 3 combos

---

## Future Enhancements (Post-v0.6)

### Debug Tooling

- [ ] Interactive mode: `polyarray debug` REPL
- [ ] Profiling mode: Show derivation execution time
- [ ] Visualization: Graphical dependency graph (web UI)
- [ ] Diffing: Compare enriched specs across versions

### Testing Tiers

- [ ] Tier 0: Fast subset for pre-commit hooks (1-2 min)
- [ ] Tier 2.5: Nightly tests for extended combinations
- [ ] Coverage tracking: Show which operations/variants are tested
- [ ] Fuzz testing: Generate random specs and validate

### Integration

- [ ] LSP server: Hover over operation name → show enriched IR
- [ ] IDE plugin: Inline derivation tracing in VSCode
- [ ] Web UI: Interactive spec explorer
- [ ] Benchmarking: Track derivation performance over time

---

## Cross-References

- **Specification:** See `debug-tooling.md` and `testing-tiers.md`
- **Pipeline:** See `pipeline.md` for stage definitions
- **Registry:** See `derivation-registry.md` for enrichment mechanism
- **Testing strategy:** See `testing-strategy.md` for metacompiler tests
