# Testing Strategy

**Status:** Normative
**Version:** 0.9-candidate

This document defines how we test the Polyarray metacompiler itself - not the generated code, but the generator.

---

## Acceptance Criteria (Generator Completeness)

- **Unit/property coverage:** Derivations, registry ordering, enrichment idempotence, availability completeness, and METHOD coverage (including view/predicate methods) are all exercised by tests.
- **Integration validation:** Mock backend generation, syntax validity, idempotence, and protocol validation failures are covered end-to-end.
- **Fact-driven tests:** Test generation consumes `test_shape`, fixtures, and fact-derived preconditions/results; no name-based switches remain.

Meeting these is required for the metacompiler to be considered shippable.

---

## Testing Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                    GENERATED CODE TESTS                          │
│  Run in generated/<lang>/, test actual BLAS/LAPACK behavior      │
│  NOT covered by this document                                    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                   METACOMPILER TESTS                             │
│  This document covers testing the generator itself               │
│                                                                  │
│  ┌────────────────┐  ┌────────────────┐                         │
│  │  Unit Tests    │  │ Property Tests │                         │
│  │  (pytest)      │  │  (hypothesis)  │                         │
│  └────────────────┘  └────────────────┘                         │
│                                                                  │
│  ┌────────────────┐  ┌────────────────┐                         │
│  │  Type Checks   │  │ Integration    │                         │
│  │  (pyright)     │  │ (make validate)│                         │
│  └────────────────┘  └────────────────┘                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 1. Unit Tests (pytest)

Test individual functions in isolation.

### What to Test

| Component | Tests |
|-----------|-------|
| **Derivations** | Each derivation function with known inputs/outputs |
| **Registry** | Dependency resolution, cycle detection, enrichment |
| **Loaders** | YAML parsing, schema validation, error messages |
| **Availability** | Backend × language × platform filtering |
| **Fixtures** | Test data generation, numpy oracle calls |
| **Protocol validation** | Well-formedness rules (create-before-use, nested cleanup, single consume) |
| **Derivation coverage** | Every method yields METHOD-scope derived fields (including view/predicate methods with no operation) |

### Example: Derivation Tests

```python
# tests/unit/test_derivations.py
import pytest
from polyarray.metacompiler.derivations import derive_tier, derive_test_shape

class TestDeriveTier:
    def test_level_1_is_vector(self):
        assert derive_tier(level=1) == "vector"

    def test_level_2_is_matrix(self):
        assert derive_tier(level=2) == "matrix"

    def test_level_3_is_matrix(self):
        assert derive_tier(level=3) == "matrix"

    def test_invalid_level_raises(self):
        with pytest.raises(ValueError, match="Invalid level"):
            derive_tier(level=0)

class TestDeriveTestShape:
    @pytest.mark.parametrize("pattern,return_type,expected", [
        ("scalar_reduction", "float", "scalar_reduction"),
        ("scalar_reduction", "void", "scalar_no_return"),
        ("inplace_unary", "void", "inplace_vector"),
        ("matrix_matrix", "void", "matrix_multiply"),
    ])
    def test_pattern_mapping(self, pattern, return_type, expected):
        result = derive_test_shape(pattern=pattern, c_return_type=return_type)
        assert result == expected
```

### Example: Registry Tests

```python
# tests/unit/test_registry.py
from polyarray.metacompiler.registry import DerivationRegistry, CycleError

class TestDerivationRegistry:
    def test_simple_derivation(self):
        registry = DerivationRegistry()

        @registry.register("doubled", inputs=["value"])
        def double_it(value: int) -> int:
            return value * 2

        result = registry.enrich({"value": 5})
        assert result["doubled"] == 10

    def test_chained_derivations(self):
        registry = DerivationRegistry()

        @registry.register("b", inputs=["a"])
        def derive_b(a): return a + 1

        @registry.register("c", inputs=["b"])
        def derive_c(b): return b * 2

        result = registry.enrich({"a": 1})
        assert result["b"] == 2
        assert result["c"] == 4

    def test_cycle_detection(self):
        registry = DerivationRegistry()

        @registry.register("a", inputs=["b"])
        def derive_a(b): return b

        with pytest.raises(CycleError):
            @registry.register("b", inputs=["a"])
            def derive_b(a): return a
```

---

## 2. Property Tests (hypothesis)

Test invariants that should hold for all inputs.

### What to Test

| Property | Description |
|----------|-------------|
| **Derivation determinism** | Same input → same output |
| **Enrichment idempotence** | enrich(enrich(x)) == enrich(x) |
| **Availability monotonicity** | More permissive target → superset of operations |
| **Round-trip** | parse(serialize(x)) == x |
| **Fixture cache invalidation** | Changing spec content or numpy version invalidates cache hash |
| **Manifest completeness** | Every variant and method receives a status; no dangling entries |
| **Protocol algebra laws** | All 10 algebraic laws hold (see protocol-algebra.md) |
| **Handle linearity** | Generated protocols satisfy create-once, consume-once (Law 7) |
| **Nested cleanup order** | Child handles consumed before parents (Law 8) |

### Example: Derivation Properties

```python
# tests/property/test_derivations.py
from hypothesis import given, strategies as st
from polyarray.metacompiler.derivations import derive_tier, derive_is_complex

@given(st.sampled_from([1, 2, 3]))
def test_tier_is_deterministic(level):
    """Same level always produces same tier."""
    result1 = derive_tier(level)
    result2 = derive_tier(level)
    assert result1 == result2

@given(st.sampled_from(["f32", "f64", "c64", "c128"]))
def test_is_complex_matches_dtype_prefix(dtype):
    """is_complex should be True iff dtype starts with 'c'."""
    result = derive_is_complex(dtype)
    assert result == dtype.startswith("c")

@given(st.sampled_from([1, 2, 3]))
def test_tier_is_valid_value(level):
    """Tier must be one of the known values."""
    result = derive_tier(level)
    assert result in ("vector", "matrix")
```

### Example: Enrichment Properties

```python
# tests/property/test_enrichment.py
from hypothesis import given
from polyarray.metacompiler.registry import DerivationRegistry
from tests.strategies import raw_variant_strategy

@given(raw_variant_strategy())
def test_enrichment_is_idempotent(raw_variant):
    """Enriching twice should be same as enriching once."""
    registry = get_standard_registry()
    once = registry.enrich(raw_variant)
    twice = registry.enrich(once)
    assert once == twice

@given(raw_variant_strategy())
def test_enrichment_preserves_primitives(raw_variant):
    """Enrichment should not modify primitive fields."""
    registry = get_standard_registry()
    enriched = registry.enrich(raw_variant)
    for key in raw_variant:
        assert enriched[key] == raw_variant[key]

@given(raw_variant_strategy())
def test_enriched_has_all_derived_fields(raw_variant):
    """Enrichment should add all registered derived fields."""
    registry = get_standard_registry()
    enriched = registry.enrich(raw_variant)
    for name in registry.derived_field_names():
        assert name in enriched
```

### Custom Strategies

```python
# tests/strategies.py
from hypothesis import strategies as st

@st.composite
def raw_variant_strategy(draw):
    """Generate valid raw variant data."""
    return {
        "c_name": draw(st.from_regex(r"cblas_[sdcz][a-z]+", fullmatch=True)),
        "dtype": draw(st.sampled_from(["f32", "f64", "c64", "c128"])),
        "level": draw(st.sampled_from([1, 2, 3])),
        "pattern": draw(st.sampled_from([
            "scalar_reduction", "inplace_unary", "matrix_matrix"
        ])),
        "params": draw(st.lists(param_strategy(), min_size=1, max_size=10)),
    }

@st.composite
def param_strategy(draw):
    """Generate valid parameter data."""
    return {
        "name": draw(st.from_regex(r"[a-z][a-z0-9_]*", fullmatch=True)),
        "type": draw(st.sampled_from(["int", "float*", "double*"])),
        "role": draw(st.sampled_from(["input_array", "output_array", "length"])),
    }
```

### Protocol Algebra Strategies

```python
# tests/strategies.py (continued)

@st.composite
def phase_strategy(draw):
    """Generate a valid phase."""
    phase_type = draw(st.sampled_from(['Create', 'Use', 'Configure', 'Consume', 'Query', 'MutateGlobal']))
    if phase_type in ['Query', 'MutateGlobal']:
        return Phase(phase_type, handle=None)
    else:
        handle = draw(st.sampled_from(['H1', 'H2', 'H3']))
        return Phase(phase_type, handle=handle)

@st.composite
def valid_protocol_strategy(draw):
    """Generate a valid protocol (respecting linearity).

    Generates protocols that satisfy Law 7 (Handle Linearity) by construction.
    """
    handles = draw(st.lists(
        st.sampled_from(['H1', 'H2', 'H3']),
        min_size=1, max_size=3, unique=True
    ))
    phases = []
    for h in handles:
        # Create phase
        phases.append(Phase('Create', h))
        # Optional Configure phases
        num_configs = draw(st.integers(min_value=0, max_value=2))
        for _ in range(num_configs):
            phases.append(Phase('Configure', h))
        # Use phases
        num_uses = draw(st.integers(min_value=0, max_value=5))
        for _ in range(num_uses):
            phases.append(Phase('Use', h))
        # Consume phase
        phases.append(Phase('Consume', h))
    return Protocol(phases)
```

---

## 2a. Protocol Algebra Property Tests

Property-based tests specifically for verifying the protocol algebra laws defined in `protocol-algebra.md`.

### Algebraic Law Tests

```python
# tests/property/test_protocol_algebra.py
from hypothesis import given, strategies as st
from tests.strategies import phase_strategy, valid_protocol_strategy

# Law 1: Associativity of Sequential Composition
@given(p1=phase_strategy(), p2=phase_strategy(), p3=phase_strategy())
def test_seq_associativity(p1, p2, p3):
    """(P1 ; P2) ; P3 = P1 ; (P2 ; P3)"""
    left = Sequence([Sequence([p1, p2]), p3])
    right = Sequence([p1, Sequence([p2, p3])])
    assert flatten(left) == flatten(right)

# Law 2: Identity Element
@given(p=valid_protocol_strategy())
def test_seq_identity_left(p):
    """skip ; P = P"""
    skip = Protocol([])
    result = sequence(skip, p)
    assert flatten(result) == flatten(p)

@given(p=valid_protocol_strategy())
def test_seq_identity_right(p):
    """P ; skip = P"""
    skip = Protocol([])
    result = sequence(p, skip)
    assert flatten(result) == flatten(p)

# Law 3: Kleene Star Idempotence
@given(p=phase_strategy())
def test_star_idempotent(p):
    """(P*)* = P*"""
    star_p = Star(p)
    star_star_p = Star(Star(p))
    # For bounded checking: verify first n unfoldings match
    for n in range(5):
        assert unfold(star_p, n) == unfold(star_star_p, n)

# Law 4: Optional Idempotence
@given(p=phase_strategy())
def test_optional_idempotent(p):
    """P?? = P?"""
    opt_p = Optional(p)
    opt_opt_p = Optional(Optional(p))
    assert language_equivalent(opt_p, opt_opt_p)

# Law 5: Plus Decomposition
@given(p=phase_strategy())
def test_plus_is_star_with_one(p):
    """P+ = P ; P*"""
    plus_p = Plus(p)
    decomposed = Sequence([p, Star(p)])
    assert language_equivalent(plus_p, decomposed)

# Law 7: Handle Linearity
@given(protocol=valid_protocol_strategy())
def test_linearity_preserved(protocol):
    """Valid protocols maintain linearity invariants."""
    errors = validate_linearity(protocol)
    assert errors == [], f"Linearity violation: {errors}"

def validate_linearity(protocol):
    """Check Law 7 constraints."""
    errors = []
    for handle in protocol.handles:
        creates = count_phases(protocol, 'Create', handle)
        consumes = count_phases(protocol, 'Consume', handle)

        if creates > 1:
            errors.append(f"Double-create of {handle}")
        if consumes > 1:
            errors.append(f"Double-consume of {handle}")
        if consumes > 0 and creates == 0:
            errors.append(f"Consume without create for {handle}")

        # Check ordering
        create_idx = find_phase_index(protocol, 'Create', handle)
        consume_idx = find_phase_index(protocol, 'Consume', handle)

        for use in get_phases(protocol, 'Use', handle):
            use_idx = protocol.phases.index(use)
            if create_idx is not None and use_idx < create_idx:
                errors.append(f"Use before create for {handle}")
            if consume_idx is not None and use_idx > consume_idx:
                errors.append(f"Use after consume for {handle}")

    return errors

# Law 8: Nested Handle Ordering
@given(protocol=valid_protocol_strategy())
def test_nested_cleanup_order(protocol):
    """Children must be consumed before parents."""
    for handle in protocol.handles:
        if hasattr(handle, 'parent') and handle.parent:
            child_consume = find_phase_index(protocol, 'Consume', handle.name)
            parent_consume = find_phase_index(protocol, 'Consume', handle.parent)
            if child_consume is not None and parent_consume is not None:
                assert child_consume < parent_consume, \
                    f"Child {handle.name} consumed after parent {handle.parent}"
```

### Exhaustive Small Protocol Tests

```python
# tests/unit/test_protocol_algebra_exhaustive.py

def test_all_two_phase_protocols():
    """Exhaustively test all protocols with 2 phases on 1 handle."""
    phases = ['Create', 'Use', 'Configure', 'Consume', 'Query', 'MutateGlobal']
    handle = 'H'

    for p1_type in phases:
        for p2_type in phases:
            p1 = make_phase(p1_type, handle if p1_type not in ['Query', 'MutateGlobal'] else None)
            p2 = make_phase(p2_type, handle if p2_type not in ['Query', 'MutateGlobal'] else None)
            protocol = Protocol([p1, p2])

            result = validate(protocol)
            expected = expected_validity_two_phase(p1_type, p2_type)
            assert result.is_valid == expected, \
                f"{p1_type};{p2_type}: got valid={result.is_valid}, expected {expected}"

def expected_validity_two_phase(p1, p2):
    """Ground truth for two-phase protocol validity (Law 7)."""
    # Query and MutateGlobal have no handle constraints
    if p1 in ['Query', 'MutateGlobal'] and p2 in ['Query', 'MutateGlobal']:
        return True

    # Create must come first for Use/Configure/Consume
    if p2 in ['Use', 'Configure', 'Consume'] and p1 != 'Create':
        return False

    # Can't Use/Configure/Consume after Consume
    if p1 == 'Consume' and p2 in ['Use', 'Configure', 'Consume']:
        return False

    # Can't Create twice
    if p1 == 'Create' and p2 == 'Create':
        return False

    # Can't Consume twice
    if p1 == 'Consume' and p2 == 'Consume':
        return False

    return True

def test_ill_formed_protocols():
    """Specific ill-formed protocols should fail validation."""
    # Double create (Law 7)
    with pytest.raises(ProtocolValidationError, match="double-create"):
        validate(parse_protocol("Create(H) ; Create(H)"))

    # Use after consume (Law 7)
    with pytest.raises(ProtocolValidationError, match="use-after-consume"):
        validate(parse_protocol("Create(H) ; Consume(H) ; Use(H)"))

    # Use without create (Law 7)
    with pytest.raises(ProtocolValidationError, match="use-without-create"):
        validate(parse_protocol("Use(H) ; Consume(H)"))

    # Child destroyed after parent (Law 8)
    with pytest.raises(ProtocolValidationError, match="nested-cleanup"):
        validate(parse_protocol(
            "Create(P) ; Create(C, parent=P) ; Consume(P) ; Consume(C)"
        ))

def test_valid_nested_handles():
    """Valid nested handle protocols should pass."""
    # Correct order: child consumed before parent
    result = validate(parse_protocol(
        "Create(P) ; Create(C, parent=P) ; Use(C) ; Consume(C) ; Consume(P)"
    ))
    assert result.is_valid
```

### Protocol Equivalence Tests

```python
# tests/property/test_protocol_equivalence.py

def test_plan_execute_variants():
    """Different ways to express plan-execute should be equivalent."""
    # Standard form
    p1 = parse_protocol("Create(P) ; Use(P)* ; Consume(P)")
    # With explicit skip (Law 2)
    p2 = parse_protocol("skip ; Create(P) ; Use(P)* ; Consume(P) ; skip")
    # Associativity variations (Law 1)
    p3 = parse_protocol("(Create(P) ; Use(P)*) ; Consume(P)")

    assert protocol_equivalent(p1, p2)
    assert protocol_equivalent(p1, p3)

def test_star_unfolding_equivalence():
    """Star unfolding should produce equivalent traces (Law 3)."""
    star_p = parse_protocol("Use(H)*")
    unfold_0 = parse_protocol("skip")
    unfold_1 = parse_protocol("Use(H)")
    unfold_2 = parse_protocol("Use(H) ; Use(H)")

    # Each unfolding should be a valid instance of P*
    assert is_instance_of_star(unfold_0, star_p)
    assert is_instance_of_star(unfold_1, star_p)
    assert is_instance_of_star(unfold_2, star_p)

def test_optional_as_choice():
    """Optional should be equivalent to choice with skip (Law 4)."""
    opt_p = parse_protocol("Use(H)?")
    choice = parse_protocol("skip | Use(H)")
    assert protocol_equivalent(opt_p, choice)
```

---

## 3. Type Checking (pyright)

Static type checking in strict mode.

### Configuration

```toml
# pyproject.toml
[tool.pyright]
pythonVersion = "3.11"
typeCheckingMode = "strict"
include = ["polyarray/metacompiler"]
exclude = ["**/tests/**"]

# Strict settings
reportMissingImports = true
reportMissingTypeStubs = true
reportUnusedImport = true
reportUnusedVariable = true
reportUnusedFunction = true
reportDuplicateImport = true
reportPrivateUsage = true
reportConstantRedefinition = true
reportIncompatibleMethodOverride = true
reportIncompatibleVariableOverride = true
reportUntypedFunctionDecorator = true
reportUntypedClassDecorator = true
reportUntypedBaseClass = true
reportUntypedNamedTuple = true
reportPrivateUsage = true
reportTypeCommentUsage = true
reportUnusedExpression = true
reportUnnecessaryTypeIgnoreComment = true
```

### Type Stubs

For external dependencies without types:

```python
# stubs/jinja2.pyi (if needed)
from typing import Any, Mapping

class Environment:
    def __init__(self, loader: Any = ...) -> None: ...
    def get_template(self, name: str) -> Template: ...

class Template:
    def render(self, **kwargs: Any) -> str: ...
```

### CI Integration

```yaml
# .github/workflows/ci.yml
- name: Type check
  run: |
    pip install pyright
    pyright polyarray/metacompiler/
```

---

## 5. Integration Tests (make validate)

End-to-end generation and validation.

### What to Test

| Test | Description |
|------|-------------|
| **Mock backend** | Generate against mock, no external deps |
| **Syntax validity** | Generated code compiles/parses |
| **Cross-language** | Same spec → all languages |
| **Idempotence** | Generate twice → identical output |
| **Protocol validation** | Generation fails for malformed protocols (negative tests) |
| **Array-method coverage** | All spec/array.yml methods (including view/predicate) appear in manifest/rendered outputs |

### Mock Backend Validation

```bash
# Generate against mock backend (no OpenBLAS needed)
make validate

# What this does:
# 1. Generate all languages with backend=mock
# 2. Check generated files exist
# 3. Syntax-check generated code (rustfmt, black, etc.)
# 4. Compare against expected structure
```

### Implementation

```python
# tests/integration/test_validation.py
import subprocess
import pytest
from pathlib import Path

LANGUAGES = ["rust", "python", "go", "typescript", "zig", "c"]

class TestValidation:
    @pytest.mark.parametrize("language", LANGUAGES)
    def test_generation_succeeds(self, language, tmp_path):
        """Generation should complete without errors."""
        result = subprocess.run(
            ["python", "codegen.py", "--language", language,
             "--backend", "mock", "--output", str(tmp_path)],
            capture_output=True, text=True
        )
        assert result.returncode == 0, result.stderr

    @pytest.mark.parametrize("language", LANGUAGES)
    def test_generated_code_is_valid_syntax(self, language, tmp_path):
        """Generated code should be syntactically valid."""
        # Generate
        subprocess.run(
            ["python", "codegen.py", "--language", language,
             "--backend", "mock", "--output", str(tmp_path)],
            check=True
        )

        # Check syntax
        if language == "rust":
            subprocess.run(["rustfmt", "--check", tmp_path / "src/lib.rs"], check=True)
        elif language == "python":
            subprocess.run(["python", "-m", "py_compile", tmp_path / "polyarray.py"], check=True)
        # ... etc

    def test_generation_is_idempotent(self, tmp_path):
        """Generating twice should produce identical output."""
        out1 = tmp_path / "gen1"
        out2 = tmp_path / "gen2"

        for out in [out1, out2]:
            subprocess.run(
                ["python", "codegen.py", "--language", "rust",
                 "--backend", "mock", "--output", str(out)],
                check=True
            )

        # Compare outputs
        result = subprocess.run(
            ["diff", "-r", str(out1), str(out2)],
            capture_output=True
        )
        assert result.returncode == 0, "Generation not idempotent"
```

---

## Test Organization

```
tests/
├── unit/                    # Fast, isolated tests
│   ├── test_derivations.py
│   ├── test_registry.py
│   ├── test_loaders.py
│   └── test_availability.py
├── property/                # Hypothesis property tests
│   ├── test_derivations.py
│   ├── test_enrichment.py
│   └── strategies.py
├── integration/             # End-to-end tests
│   ├── test_validation.py
│   └── test_backends.py
└── conftest.py              # Shared fixtures
```

---

## CI Pipeline

```yaml
# .github/workflows/metacompiler.yml
name: Metacompiler Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: |
          pip install pytest pytest-cov hypothesis pyright pydantic

      - name: Type check
        run: pyright polyarray/metacompiler/

      - name: Unit tests
        run: pytest tests/unit/ -v --cov=polyarray/metacompiler

      - name: Property tests
        run: pytest tests/property/ -v

      - name: Integration tests
        run: pytest tests/integration/ -v

      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

---

## Reference Implementation Language

**Decision:** The metacompiler has **two parallel reference implementations**:

1. **Rust** (primary) - Validates memory model via borrow checker
2. **Python** (secondary) - Fast iteration for template development

### Rust as Primary Reference

Rust is the primary reference implementation because:
- **Compile-time memory safety:** The borrow checker validates the memory model statically
- **Ownership semantics:** RAII cleanup and move semantics match the protocol algebra
- **Type safety:** Strong typing catches errors that dynamic languages miss
- **FFI transparency:** Unsafe blocks make FFI boundaries explicit

The Rust implementation serves as the **executable specification** for memory safety properties. If generated Rust code compiles and passes tests, it provides strong evidence that:
- Memory lifetimes are correct
- No use-after-free or double-free bugs exist
- Array aliasing is properly handled
- Resource cleanup follows protocol algebra rules

### Python for Template Iteration

Python is the secondary reference for:
- **Rapid prototyping:** Test new template patterns quickly
- **NumPy compatibility:** Validate against the de facto standard for scientific computing
- **Accessibility:** More contributors can review Python than Rust
- **Reference semantics:** Python's object model makes fixture evaluation straightforward

### Testing Priority

1. **Rust** - MUST pass before release
2. **Python** - MUST pass before release
3. **Other languages** (Go, TypeScript, Zig, C, Java) - SHOULD pass, but may have known limitations

If Rust and Python both pass, other language failures are likely binding-specific issues rather than core metacompiler bugs.

### Cross-Validation Strategy

Generate the same operation in both Rust and Python, run identical fixtures, compare results:

```python
# tests/integration/test_cross_validation.py
def test_dot_cross_validation():
    """Rust and Python dot() should produce identical results."""
    fixture = load_fixture("dot", "f64")

    # Generate and run Rust
    rust_result = run_rust_fixture("dot", fixture)

    # Generate and run Python
    python_result = run_python_fixture("dot", fixture)

    # Results must match within floating-point tolerance
    assert np.allclose(rust_result, python_result)
```

This catches:
- Template bugs (wrong formula, incorrect parameter mapping)
- Type mapping errors (wrong dtype sizes)
- Memory layout issues (stride calculation, contiguity)

---

## Cross-References

- `derivation-registry.md` - What derivations we're testing
- `pipeline.md` - Where each stage needs tests
- `error-model.md` - Error cases to test
- `protocol-algebra.md` - Algebraic laws for protocol validation testing
- `substrates.md` - Language-specific patterns for Rust and Python
