# Fact Type Catalog

**Status:** Normative
**Version:** 1.0
**Date:** 2026-01-08

This document catalogs the **fact types** used by METHOD-scope derived fields. Facts are language-agnostic statements about *what* a method does, independent of the target paradigm.

**Relationship to other documents:**

- **Derivation Registry** (`derivation-registry.md`): Computes facts (`preconditions_facts`, `blas_op`, `call_pattern`)
- **Stencils** (`stencils.md`): The rendering layer that ultimately consumes facts (via Semantic Forms)
- **Pipeline** (`pipeline.md`): Where METHOD enrichment runs

---

## What Facts Are

A **Fact** is a declarative, language-agnostic statement about a method's behavior. Facts are the intermediate layer between raw annotations and the **Semantic Form Model**.

The generation flow is:

1. **Primitives:** Raw YAML (`preconditions: [{type: lengths_equal}]`)
2. **Facts:** Normalized data (`preconditions_facts: [{fact: lengths_equal, arrays: [x, y]}]`)
3. **Forms:** Computational intent (`guard_form`, `invoke_form`)
4. **Stencils:** Syntax (`if len(x) != len(y): ...`)

Facts separate *semantics* from *structure*:

| Layer | Representation | Example |
|-------|----------------|---------|
| **Fact** | Data | `lengths_equal(a, b)` |
| **Form** | Intent | `guard_form(condition=neq(len(a), len(b)), else=error)` |
| **Stencil** | Syntax | `assert_eq!(a.len(), b.len())` (Rust) |

---

## Fact Categories

**Naming convention:** Each category has a primitive field (what you write in YAML) and a derived field (what derivations access).

| Category | Primitive Field | Derived Field |
|----------|-----------------|---------------|
| Preconditions | `method.preconditions` | `method.preconditions_facts` |
| Parameters | `method.params` | `method.method_params` |
| Result | `method.result` | `method.result_facts` |
| BLAS mapping | (from resolved operation) | `method.blas_op` |
| Call pattern | (from target binding) | `method.call_pattern` |

### 1. Precondition Facts (`preconditions_facts`)

Constraints that must hold before method execution.

**Derived** (in `method.preconditions_facts`):

```yaml
preconditions_facts:
  - fact: lengths_equal
    arrays: [self, other]
  - fact: is_contiguous
    array: self
```

**Consumption (From Fact to Form):**

The `method_body` derivation iterates over these facts to produce `guard_form` nodes at the top of the method body.

| Fact | Maps to Form | Logic |
|------|--------------|-------|
| `lengths_equal` | `guard_form` | `invoke(len(a)) != invoke(len(b))` |
| `is_contiguous` | `guard_form` | `!invoke(is_contiguous(a))` |
| `is_square` | `guard_form` | `rows(a) != cols(a)` |

**Defined precondition types:**

| Fact | Meaning | Parameters |
|------|---------|------------|
| `lengths_equal` | Arrays have same length | `arrays: [name, ...]` |
| `dtypes_equal` | Arrays have same dtype | `arrays: [name, ...]` |
| `is_vector` | Array is 1D | `array: name` |
| `is_matrix` | Array is 2D | `array: name` |
| `is_square` | Matrix has equal dimensions | `array: name` |
| `rows_match` | Matrix dimensions compatible | `matrix_a`, `matrix_b`, `dim` |
| `is_contiguous` | Array has contiguous memory | `array: name` |
| `is_fortran_contiguous` | Array is column-major contiguous | `array: name` |
| `aligned` | Array base+offset satisfies dtype alignment | `array: name`, `alignment: int` |
| `writeable` | Array permits writes (not read-only) | `array: name` |
| `broadcast_compatible` | Arrays have broadcast-compatible shapes | `arrays: [name, ...]` |

### 2. Parameter Facts (`method_params`)

Information about method parameters.

**Derived** (in `method.method_params`):

```yaml
method_params:
  - name: other
    kind: array
    dtype_constraint: same
    optional: false
    default: null
  - name: alpha
    kind: scalar
```

**Consumption:**

Used by `method_signature` derivations to build the public API signature, and by `method_body` derivations to generate parameter validation logic.

**Parameter kinds:**

| Kind | Meaning |
|------|---------|
| `array` | Another array (maps to `&Array<T>` or `Array` object) |
| `scalar` | Numeric value (maps to `T` or `float`) |
| `flag` | Boolean option |
| `index` | Integer index |
| `shape` | Dimension tuple |
| `axis_spec` | Axis specification |

### 3. BLAS Operation Facts (`blas_op`)

How the method maps to underlying BLAS calls. This fact drives the creation of the `invoke_form` that performs the actual computation.

**Derived** (in `method.blas_op`):

```yaml
blas_op:
  name: dot
  # Values are full variant dicts (or null if dtype unsupported)
  f32: {name: sdot, dtype: f32, c_name: cblas_sdot, ...}
  f64: {name: ddot, dtype: f64, c_name: cblas_ddot, ...}
  arg_map:
    n:    { kind: length, source: self }
    x:    { kind: data, source: self }
    incx: { kind: literal, value: 1 }
```

**Consumption (From Fact to Form):**

The `ffi_arguments` derivation uses `blas_op.arg_map` to construct the list of arguments for the FFI `invoke_form`.

**ArgMap to Form mapping:**

| ArgMap Kind | Semantic Form |
|-------------|---------------|
| `length` | `invoke_form(target=builtin.len, args=[ref(source)])` |
| `data` | `access_form(base=ref(source), accessor=data_ptr)` |
| `literal` | `literal_form(value=val)` |
| `param` | `ref_form(name=param_name)` |

**Contract:** `blas_op` may be `null` for view/predicate methods. Form derivations MUST check for this.

### 4. Result Facts (`result_facts`)

What the method returns. This fact drives the creation of the `yield_form`.

**Derived** (in `method.result_facts`):

```yaml
result_facts:
  kind: new_array   # scalar, new_array, self, expr, void
  dtype_from: self
```

**Consumption:**

The `method_body` derivation uses this to determine:

1. Whether to generate an `allocate_form` (for `new_array`)
2. What to put in the `yield_form` (the result ref, `self`, or a calculated scalar)

### 5. Call Pattern Facts (`call_pattern`)

How the Array layer calls the BLAS layer. This determines the `target` of the main `invoke_form`.

**Derived** (in `method.call_pattern`):

```yaml
call_pattern:
  style: wrapped  # direct, generic_dispatch, wrapped
  needs_dispatch: true
  wrapper_module: _blas
```

**Consumption (From Fact to Form):**

| Style | `invoke_form` Target |
|-------|---------------------|
| `direct` | `ffi_call(c_name=...)` |
| `wrapped` | `invoke_form(target={kind: method_call, receiver: wrapper_mod...})` |
| `generic_dispatch` | `invoke_form(target={kind: function, name: dispatcher...})` |

---

## Fact Consumption (The Pipeline)

Facts are no longer consumed directly by templates. They are consumed by **Form-Producing Derivations**.

```
Primitives (YAML)
    ↓
[Fact Derivations]
    ↓
Facts (preconditions, blas_op, call_pattern)
    ↓
[Form Derivations] (e.g., derive_method_body)
    ↓
Semantic Forms (sequence_form, guard_form, invoke_form)
    ↓
[Form Lowering]
    ↓
Paradigm-Specific Forms
    ↓
[Stencils]
    ↓
Generated Code
```

### Example: Precondition Consumption

**Fact:**

```python
{"fact": "lengths_equal", "arrays": ["self", "other"]}
```

**Form Derivation Logic:**

```python
def derive_guard_forms(preconditions):
    forms = []
    for precond in preconditions:
        if precond["fact"] == "lengths_equal":
            # self.len() != other.len()
            condition = {
                "kind": "invoke_form",
                "target": {"kind": "operator", "symbol": "!="},
                "arguments": [
                    {"kind": "invoke_form", "target": {"kind": "builtin", "name": "len"}, "arguments": [{"kind": "ref_form", "name": "self"}]},
                    {"kind": "invoke_form", "target": {"kind": "builtin", "name": "len"}, "arguments": [{"kind": "ref_form", "name": "other"}]}
                ]
            }
            forms.append({
                "kind": "guard_form",
                "condition": condition,
                "else_form": {"kind": "error_form", "message": "Dimension mismatch"}
            })
    return forms
```

---

## Layout Facts and Policy

Layout handling uses facts but is enforced via **wrapper transformations**, which are represented as semantic forms.

**Policy:** `layout_policy` (strict | copy_on_demand | auto)

**Consumption:**

The `method_body` derivation checks `layout_policy`:

1. **Strict:** Generates `guard_form` checking `is_contiguous`.
2. **Copy:** Generates `convert_form` or `invoke_form` (e.g., `self.copy()`) and binds it to a new local variable before the BLAS call.

This transformation happens *before* the BLAS `invoke_form` is constructed in the semantic tree.

---

## Implementation Status

### Coverage Requirements

1. **Fact Completeness:** Every logical constraint in `spec/array.yml` MUST translate to a defined Fact type.
2. **Form Translation:** Every Fact type MUST have a corresponding logic path in `derive_method_body` to produce a Semantic Form.
3. **No Orphans:** A Fact that is computed but never consumed by a Form derivation is dead code.

### Known Issues

1. **Legacy Templates:** Some older templates might still try to iterate over `preconditions_facts` directly. These must be migrated to use the `method_body` form tree.
2. **View Methods:** Methods with `blas_op: null` must still generate a valid `method_body` form tree (usually just a `yield_form` containing an expression).

---

## Design Principles

1. **Facts are Data:** Facts describe the "what". They are static dictionaries.
2. **Forms are Intent:** Forms describe the "flow". They are trees of operations.
3. **Stencils are Syntax:** Stencils describe the "text".
4. **No Logic in Stencils:** Stencils should never compute "if I have this fact, render this text." That decision belongs in the Form Derivation layer.

---

## Cross-References

- **Stencils:** See `stencils.md` for the Semantic Form definitions.
- **Field catalog:** See `annotation-fields.md`.
- **Derivation mechanism:** See `derivation-registry.md`.
