# Stencils and Semantic Forms

**Status:** Normative
**Version:** 1.0
**Date:** 2026-01-08

This document specifies the semantic form model and stencil system that enable Polyarray to generate code for any programming paradigm through a unified code model. Semantic forms describe computational intent in paradigm-neutral terms; stencils are small renderers that translate forms to language-specific syntax.

---

## Overview

The generation system separates concerns into three layers:

1. **Semantic Forms** - Language-agnostic descriptions of computational intent
2. **Stencils** - Paradigm-specific renderers that translate forms to syntax
3. **Derivations** - Pure functions that compute semantic forms from primitive facts

**Critical invariants (structurally enforced):**

- Templates do NOT compute (whitelist-enforced Jinja environment)
- Derivations do NOT switch on operation names (linter-enforced)
- All dtype-dependent behavior flows through overlays (see `substrates.md`)
- Derivations MUST lower generic forms to paradigm-renderable forms before rendering

---

## Terminology

| Term | Definition |
|------|------------|
| **Semantic Form** | A paradigm-neutral description of computational intent. NOT a statement or expression - forms are pre-syntactic. Examples: `bind_form`, `invoke_form`, `yield_form`. |
| **Stencil** | A small, parameterized code fragment that renders a semantic form for a specific paradigm. Stencils have no logic - they only format pre-computed data. |
| **Paradigm** | A family of languages sharing fundamental execution semantics. Currently supported: Algol (statement/expression), Lisp (expression-only). Reserved for future: Stack (postfix), Array (implicit iteration). |
| **Target** | A `(language, binding)` tuple identifying the output format. Example: `(python, pyo3)`, `(rust, unsafe_ffi)`. See `entities.md`. |
| **Overlay** | Paradigm-specific or language-specific data that provides concrete values for semantic forms. Overlays are pure data, never logic. See `substrates.md`. |
| **Code Model** | The tree of semantic forms that derivations construct and stencils render. It is paradigm-neutral by construction. |
| **Dispatch** | The mechanism mapping `(form_kind, paradigm, target)` to a specific stencil. MUST be validated for exhaustiveness. |
| **Doc** | A structured document element (Text, Line, Indent, Concat) that stencils produce. Converted to text by a pretty-printer. |
| **Paradigm-Aware Lowering** | The process by which derivations transform generic forms into paradigm-specific forms before rendering. |

For general terms, see `glossary.md`.

---

## The Semantic Form Model

### Why Not Statements and Expressions?

Statements and expressions are Algol-biased constructs that do NOT translate across paradigms:

| Algol Concept | Problem for Non-Algol |
|---------------|----------------------|
| `return_stmt` | Lisp has no return - value is last form. (Stack languages would push to stack - reserved for future.) |
| `call_stmt` | Implies statement context. In Lisp, calls ARE values. |
| `setup_stmt` | Implies mutable binding. Functional languages use immutable bindings. |
| `if_stmt` | Lisp has `if` expression. (Stack has conditional execution words - reserved for future.) |

Semantic forms describe **intent** without implying syntax.

### Semantic Forms

Forms describe **what** happens, not **how** it's written:

| Form | Intent | Algol Rendering | Lisp Rendering |
|------|--------|-----------------|----------------|
| `bind_form` | Associate a name with a value | `let x = v;` | (via `let_form`) |
| `invoke_form` | Apply operation to arguments | `f(a, b)` | `(f a b)` |
| `yield_form` | Produce the result of a method | `return v;` | (last form is value) |
| `sequence_form` | Order multiple sub-forms | `a; b; c;` | (via `let_form`) |
| `guard_form` | Conditional execution (binary) | `if (c) { ... }` | `(when c ...)` |
| `branch_form` | Multi-way conditional | `if/elif/else` | `(cond ...)` |
| `convert_form` | Type conversion | `v as T` | `(coerce v 'T)` |
| `access_form` | Access a part of a value | `v.field` | `(slot-value v 'field)` |
| `let_form` | Bind names in scope (Lisp-native) | (via `block_form`) | `(let ((x v)) body)` |
| `block_form` | Statement block (Algol-native) | `{ stmts }` | (via `let_form`) |
| `error_form` | Error handling | `try/catch`, `Result` | `(try ... (catch ...))` |
| `allocate_form` | Allocate output storage | `let out = zeros(n)` | `(make-array n)` |
| `loop_form` | Iterate over elements | `for i in items:` | `(dolist (i items) ...)` |
| `struct_form` | Define a composite type | `struct Foo { ... }` | `(defstruct foo ...)` |
| `field_form` | Declare a field in a type | `name: Type` | slot specification |
| `impl_form` | Group method implementations | `impl Foo { ... }` | (methods via `defmethod`) |
| `method_def_form` | Define a method | `fn foo(...) { body }` | `(defmethod foo ...)` |
| `constructor_form` | Construct an instance | `Foo { f: v }` | `(make-foo :f v)` |

> **Note:** Stack paradigm renderings are reserved for future implementation.

### Form Schema

The following schema defines all semantic forms. This schema MUST be maintained in `_resources/schema/semantic_forms.yml`.

```yaml
forms:
  bind_form:
    description: "Bind a name to a computed value"
    fields:
      name: { type: identifier, required: true }
      value: { type: form, required: true }
      mutable: { type: bool, default: false }

  invoke_form:
    description: "Apply an operation to arguments"
    fields:
      target: { type: invoke_target, required: true }
      arguments: { type: list<form>, required: true }
      result_binding: { type: identifier, required: false }

  yield_form:
    description: "Produce the method's result"
    fields:
      value: { type: form, required: false }
      wrapper: { type: string, required: false }

  sequence_form:
    description: "Execute forms in order (generic - derivations lower to paradigm form)"
    fields:
      forms: { type: list<form>, required: true }

  guard_form:
    description: "Conditional execution (binary choice)"
    fields:
      condition: { type: form, required: true }
      then_form: { type: form, required: true }
      else_form: { type: form, required: false }

  branch_form:
    description: "Multi-way conditional (if/elif/else chain)"
    fields:
      arms: { type: list<branch_arm>, required: true }
      otherwise: { type: form, required: false }

  branch_arm:
    description: "A condition-body pair in a branch_form"
    fields:
      condition: { type: form, required: true }
      body: { type: form, required: true }

  convert_form:
    description: "Type conversion"
    fields:
      source: { type: form, required: true }
      target_type: { type: type_ref, required: true }
      conversion_kind: { type: conversion_kind, required: true }

  access_form:
    description: "Access part of a compound value"
    fields:
      base: { type: form, required: true }
      accessor: { type: accessor, required: true }

  literal_form:
    description: "A literal value"
    fields:
      value: { type: any, required: true }
      value_type: { type: type_ref, required: true }  # Can be dtype_key, "str", "list", "void", etc.

  ref_form:
    description: "Reference to a binding"
    fields:
      name: { type: identifier, required: true }

  let_form:
    description: "Bind names in a lexical scope (Lisp-native form)"
    fields:
      bindings: { type: list<binding_pair>, required: true }
      body: { type: form, required: true }

  binding_pair:
    description: "A name-value binding for let_form"
    fields:
      name: { type: identifier, required: true }
      value: { type: form, required: true }

  block_form:
    description: "A block of statements (Algol-native form)"
    fields:
      statements: { type: list<form>, required: true }
      has_braces: { type: bool, default: true }

  error_form:
    description: "Error handling construct"
    fields:
      strategy: { type: error_strategy, required: true }
      try_form: { type: form, required: true }
      catch_form: { type: form, required: false }
      error_type: { type: type_ref, required: false }

  allocate_form:
    description: "Allocate storage for output"
    fields:
      name: { type: identifier, required: true }
      shape: { type: form, required: true }
      dtype: { type: dtype_key, required: true }
      initializer: { type: string, default: "zeros" }

  loop_form:
    description: "Iterate over elements"
    fields:
      iterator: { type: identifier, required: true }
      iterable: { type: form, required: true }
      body: { type: form, required: true }

  struct_form:
    description: "Define a composite type with fields"
    fields:
      name: { type: identifier, required: true }
      type_params: { type: list<identifier>, default: [] }
      fields: { type: list<field_form>, required: true }
      visibility: { type: visibility, default: "public" }

  field_form:
    description: "Declare a field within a struct"
    fields:
      name: { type: identifier, required: true }
      field_type: { type: type_ref, required: true }
      default: { type: form, default: null }
      visibility: { type: visibility, default: "private" }

  impl_form:
    description: "Group method implementations for a type"
    fields:
      target_type: { type: type_ref, required: true }
      type_params: { type: list<identifier>, default: [] }
      trait_name: { type: identifier, default: null }
      methods: { type: list<method_def_form>, required: true }

  method_def_form:
    description: "Define a method with signature and body"
    fields:
      name: { type: identifier, required: true }
      params: { type: list<param_def>, required: true }
      return_type: { type: type_ref, default: null }
      body: { type: form, required: true }
      visibility: { type: visibility, default: "public" }

  param_def:
    description: "A parameter in a method definition"
    fields:
      name: { type: identifier, required: true }
      param_type: { type: type_ref, required: true }
      default: { type: form, default: null }
      role: { type: param_role, default: regular }
      access_mode: { type: access_mode, required: false }

  constructor_form:
    description: "Construct an instance of a type"
    fields:
      type_name: { type: type_ref, required: true }
      field_values: { type: list<field_init>, required: true }

  field_init:
    description: "A field initializer in a constructor"
    fields:
      name: { type: identifier, required: true }
      value: { type: form, required: true }

# Discriminated union of all forms
form:
  discriminator: kind
  variants:
    - bind_form
    - invoke_form
    - yield_form
    - sequence_form
    - guard_form
    - branch_form
    - convert_form
    - access_form
    - literal_form
    - ref_form
    - let_form
    - block_form
    - error_form
    - allocate_form
    - loop_form
    - struct_form
    - field_form
    - impl_form
    - method_def_form
    - constructor_form

# Supporting types
error_strategy:
  enum: [try_catch, result, panic, option]

# Parameter role - semantic role in method signature
param_role:
  enum: [self, regular]

# Access mode - how parameter is accessed (borrow/ownership semantics)
access_mode:
  enum: [ref, mut_ref, owned, pointer]

# Invoke target - CLOSED discriminated union
invoke_target:
  discriminator: kind
  variants:
    ffi_call:
      c_name: { type: string, required: true }
      library: { type: string, required: false }
      safety: { type: safety_level, required: true }
    builtin:
      name: { type: string, required: true }
    method_call:
      receiver: { type: form, required: true }
      method: { type: string, required: true }
    operator:
      symbol: { type: string, required: true }
      arity: { type: int, required: true }

safety_level:
  enum: [unsafe, safe, extern]
```

### Paradigm Neutrality

Forms capture **computational relationships**, not syntactic structure:

- `bind_form` says "associate name with value" - how that's written varies by paradigm
- `yield_form` says "this is the result" - Algol returns it, Lisp leaves it as last form
- `sequence_form` says "do these in order" - derivations lower to paradigm-appropriate form
- `invoke_form` says "apply operation" - syntax is `f(x)` or `(f x)` or `x f`

Forms are a **semantic specification** that each paradigm interprets according to its conventions.

### Paradigm-Aware Lowering

Generic forms MUST be lowered to paradigm-renderable forms BEFORE rendering. This is performed by derivations, NOT stencils.

When a paradigm cannot directly render a generic form, derivations MUST produce a paradigm-specific variant:

| Generic Form | Algol Target | Lisp Target |
|--------------|--------------|-------------|
| `sequence_form` with bindings | `block_form` with `bind_form` children | `let_form` with bindings + body |
| `sequence_form` without bindings | `block_form` | `let_form` with empty bindings (renders as `do` or `progn` in Lisp) |
| `block_form` | Direct render | Lower to `let_form` with empty bindings |
| `let_form` | Lower to `block_form` | Direct render |

**Example derivation for paradigm-aware lowering:**

```python
@registry.register("lowered_body", Scope.METHOD,
    inputs={"body": "method_body", "paradigm": "@target.paradigm"})
def lower_body_for_paradigm(body: dict, paradigm: str) -> dict:
    """Lower generic sequence_form to paradigm-appropriate form."""
    if body["kind"] != "sequence_form":
        return body  # Already specific form

    if paradigm == "algol":
        return {
            "kind": "block_form",
            "statements": body["forms"],
            "has_braces": False
        }
    elif paradigm == "lisp":
        bindings = []
        non_bindings = []

        for form in body["forms"]:
            if form["kind"] == "bind_form":
                bindings.append({
                    "name": form["name"],
                    "value": form["value"]
                })
            else:
                non_bindings.append(form)

        body_form = non_bindings[-1] if non_bindings else {
            "kind": "literal_form", "value": "nil", "value_type": "void"
        }

        return {
            "kind": "let_form",
            "bindings": bindings,
            "body": body_form
        }
    else:
        return body  # Unknown paradigm, pass through
```

**Key insight:** Stencils become pure formatting with NO structural inference. The derivation performs the paradigm-aware transformation; the stencil just renders the result.

### Required Forms Per Paradigm

Each paradigm requires stencils for a specific subset of forms. Some forms are universal (all paradigms need them), while others are paradigm-specific.

**Universal Forms (all paradigms need stencils):**

| Form | Purpose |
|------|---------|
| `invoke_form` | Apply operation to arguments |
| `guard_form` | Conditional execution (binary) |
| `branch_form` | Multi-way conditional |
| `loop_form` | Iteration over elements |
| `literal_form` | Literal values |
| `ref_form` | Reference to binding |
| `access_form` | Access part of compound value |
| `convert_form` | Type conversion |
| `error_form` | Error handling |
| `allocate_form` | Allocate output storage |

**Algol-Specific Forms:**

| Form | Purpose |
|------|---------|
| `bind_form` | Explicit binding statements |
| `block_form` | Statement sequences |
| `yield_form` | Explicit return |

**Lisp-Specific Forms:**

| Form | Purpose |
|------|---------|
| `let_form` | Lexical binding with body |
| `yield_form` | (Optional - for explicit early returns; normally last form is value) |

**Never Rendered (always lowered first):**

| Form | Lowered To |
|------|------------|
| `sequence_form` | `block_form` (Algol) or `let_form` (Lisp) |

### Minimal Stencil Sets

Each paradigm MUST provide a minimum set of stencils for complete form coverage.

**Algol Minimal Set (13 stencils):**

```
paradigms/algol/stencils/
  1. bind_form.stencil.j2       # Explicit binding
  2. invoke_form.stencil.j2     # Function/FFI calls
  3. yield_form.stencil.j2      # Return statements
  4. block_form.stencil.j2      # Statement blocks
  5. guard_form.stencil.j2      # Binary conditionals (if/else)
  6. branch_form.stencil.j2     # Multi-way conditionals (if/elif/else)
  7. literal_form.stencil.j2    # Literal values
  8. ref_form.stencil.j2        # Variable references
  9. access_form.stencil.j2     # Field/index access
  10. convert_form.stencil.j2   # Type conversions
  11. error_form.stencil.j2     # Error handling
  12. allocate_form.stencil.j2  # Output allocation
  13. loop_form.stencil.j2      # Iteration
```

**Lisp Minimal Set (12 stencils):**

```
paradigms/lisp/stencils/
  1. let_form.stencil.j2       # Lexical bindings
  2. invoke_form.stencil.j2    # Function calls
  3. guard_form.stencil.j2     # Binary conditionals (when/if)
  4. branch_form.stencil.j2    # Multi-way conditionals (cond)
  5. literal_form.stencil.j2   # Literal values
  6. ref_form.stencil.j2       # Symbol references
  7. access_form.stencil.j2    # Slot/element access
  8. convert_form.stencil.j2   # Type coercion
  9. error_form.stencil.j2     # Error handling (try/catch)
  10. allocate_form.stencil.j2 # Array allocation
  11. yield_form.stencil.j2    # (Optional - for explicit early returns)
  12. loop_form.stencil.j2     # Iteration
```

> **Note:** Lisp's `yield_form` stencil is optional because the last form in a body is implicitly the return value. However, it MAY be provided for cases requiring explicit early returns.

---

## Runtime Forms

Runtime algorithms (broadcasting, striding, view validation, index normalization) are specified in `_resources/schema/runtime.yml` using **Runtime Forms**. These forms are a separate, statement/expression DSL that is always rendered as imperative code and is not part of the semantic form model.

**Design rationale:** Semantic forms describe *intent* (bind, invoke, yield) and undergo paradigm-aware lowering. Runtime forms describe *computation* (loops, conditionals, arithmetic) and render directly to imperative code. This separation exists because runtime algorithms are inherently imperative—they mutate output arrays element by element—and forcing them through semantic form lowering would add complexity without benefit.

### Runtime Form Semantics

#### `loop` Statement

Iterates a variable over a range with explicit bounds and step.

```yaml
loop:
  var: i                    # Loop variable name
  range:
    start: { kind: literal, value: 0 }
    end: { kind: var, name: n }
    step: { kind: literal, value: 1 }
  body: [...]               # Statements to execute
```

**Semantics:** Equivalent to `for i in range(start, end, step)` in Python or `for (int i = start; i < end; i += step)` in C. The range is half-open: `[start, end)`. Step may be negative, in which case the condition is `i > end`.

#### `for_indices` Statement

Iterates over all valid indices of an n-dimensional shape, producing a **flat linear index**.

```yaml
for_indices:
  shape: { kind: var, name: shape }  # runtime int[] (int64) of dimension sizes
  index_var: flat_idx                # Bound to linear index 0..product(shape)-1
  body: [...]
```

**Semantics:**
- `index_var` is bound to integers `0, 1, 2, ..., product(shape) - 1`
- Iteration order is **unspecified** (backend may optimize for cache locality)
- To obtain multi-dimensional coordinates from `flat_idx`, use runtime intrinsics:
  - `unravel_index(flat_idx, shape, order)` → `runtime int[]` of coordinates
  - `order` is `"C"` (row-major, last axis fastest) or `"F"` (column-major, first axis fastest)

**Why flat indices?** Flat iteration decouples the *traversal* from the *coordinate computation*:
1. Backends can choose optimal iteration order without changing algorithm semantics
2. Coordinate computation respects `backend.layout_order` (a primitive fact)
3. Algorithms remain layout-agnostic; layout dependency is isolated to `unravel_index` calls

**Example:** Broadcasting two arrays
```yaml
# body of broadcast_shapes algorithm
- kind: for_indices
  shape: { kind: var, name: result_shape }
  index_var: i
  body:
    - kind: assign
      target: { kind: var, name: coords }
      value: { kind: call, callee: unravel_index, arguments: [...] }
    # ... compute source indices, copy element
```

#### `if` Statement

Conditional execution with optional else branch.

```yaml
if:
  condition: { kind: gt, left: ..., right: ... }
  then: [...]               # Statements if true
  else: [...]               # Optional: statements if false
```

#### `assign` Statement

Assigns a value to a variable or array element.

```yaml
# Variable assignment
assign:
  target: { kind: var, name: x }
  value: { kind: literal, value: 0 }

# Array element assignment
assign:
  target: { kind: index, base: { kind: var, name: arr }, index: { kind: var, name: i } }
  value: { kind: var, name: v }
```

#### `call` Statement

Calls a runtime intrinsic, optionally capturing multiple outputs.

```yaml
call:
  callee: divmod            # Intrinsic name
  arguments: [...]          # Input expressions
  targets:                  # Optional: assignment targets for outputs
    - { kind: var, name: quot }
    - { kind: var, name: rem }
```

**Runtime intrinsics** are language-provided or library functions that stencils render to native calls. Examples: `divmod`, `min`, `max`, `abs`, `unravel_index`, `ravel_multi_index`.

#### `error` Statement

Raises a runtime error (validation failure, bounds check, etc.).

```yaml
error:
  message: "axis out of bounds"
```

Rendered as language-appropriate error mechanism (`raise`, `panic!`, `throw`, etc.).

### Worked Example: `normalize_indices` (excerpt)

**Runtime form (simplified):**
```yaml
- kind: loop
  var: axis
  range:
    start: { kind: literal, value: 0 }
    end: { kind: length, value: { kind: var, name: shape } }
    step: { kind: literal, value: 1 }
  body:
    - kind: assign
      target: { kind: var, name: dim }
      value:
        kind: index
        base: { kind: var, name: shape }
        index: { kind: var, name: axis }
    - kind: if
      condition: { kind: lt, left: { kind: var, name: idx }, right: { kind: literal, value: 0 } }
      then:
        - kind: assign
          target: { kind: var, name: idx }
          value: { kind: add, left: { kind: var, name: idx }, right: { kind: var, name: dim } }
```

**Rendered Python (excerpt):**
```python
for axis in range(0, len(shape), 1):
    dim = shape[axis]
    if idx < 0:
        idx = idx + dim
```

### Runtime Stencil Contract

**Contract:** A language supporting runtime algorithm generation MUST provide stencils for all `FormStatement` and `FormExpression` kinds used by algorithms in `runtime.yml`.

**Required runtime stencils (minimum set):**

```
languages/<lang>/runtime/
  stmt/
    loop.stencil.j2          # for-range loops over RuntimeRange
    for_indices.stencil.j2   # multi-dimensional index iteration
    if.stencil.j2            # conditional execution
    assign.stencil.j2        # variable or array element assignment
    call.stencil.j2          # intrinsic calls (supports multi-output)
    error.stencil.j2         # runtime error raising
  expr/
    literal.stencil.j2       # constant values
    var.stencil.j2           # variable references
    binop.stencil.j2         # arithmetic/comparison (may be unified)
    call.stencil.j2          # intrinsic call expressions
    index.stencil.j2         # array element access
    length.stencil.j2        # array length
    array_alloc.stencil.j2   # allocate array with fill value
```

Runtime stencils follow the same rules as semantic stencils: no computation, only formatting of precomputed facts.

### Implementation Status

**Status:** Aspirational (spec complete, implementation in progress)

| Language | Runtime Stencils | Notes |
|----------|------------------|-------|
| Python (ctypes/cffi/pyo3) | Complete | Algol runtime stencils implemented |
| Rust | In progress | Runtime helpers updated; stencils pending |
| Go | In progress | Runtime helpers updated; stencils pending |
| Zig | In progress | Runtime helpers updated; stencils pending |

**Gating criteria for "complete":**
1. All `FormStatement` kinds have stencils for the language
2. All `FormExpression` kinds have stencils
3. At least one algorithm from each ViewTransform category renders correctly
4. Generated code passes runtime tests with known-good inputs

### Runtime Intrinsics

Runtime algorithms call **intrinsics**-built-in functions with fixed semantics but language-specific implementations. All backends MUST provide implementations for canonical intrinsics.

**Type note:** `int` in the signatures below means the runtime index type (int64).

| Intrinsic | Signature | Description |
|-----------|-----------|-------------|
| `min(a, b)` | `(int, int) → int` | Minimum of two values |
| `max(a, b)` | `(int, int) → int` | Maximum of two values |
| `abs(x)` | `(int) → int` | Absolute value |
| `divmod(a, b)` | `(int, int) → (int, int)` | Quotient and remainder |
| `product(arr)` | `(int[]) → int` | Product of array elements |
| `unravel_index(i, shape, order)` | `(int, int[], str) → int[]` | Flat index to coordinates |
| `ravel_multi_index(coords, shape, order)` | `(int[], int[], str) → int` | Coordinates to flat index |
| `broadcast_shape(a, b)` | `(int[], int[]) → int[]` | Compute broadcast-compatible shape |

**Purity:** All canonical intrinsics are pure (no side effects). Backends MAY optimize by hoisting, CSE, or reordering pure intrinsic calls.

**Layout order parameter:** The `order` parameter to `unravel_index` and `ravel_multi_index` is `"C"` (row-major, last axis fastest) or `"F"` (column-major, first axis fastest). This value comes from `backend.layout_order_string`, which is derived from `backend.layout_order` (an enum with values `row_major`, `column_major`, `any`). The mapping is: `row_major` -> `"C"`, `column_major` -> `"F"`, `any` -> `"C"` (default).

**Intrinsic stencil resolution:** Given `{ kind: call, callee: "divmod", ... }`, the stencil system:
1. Looks up `languages/<lang>/runtime/intrinsics/divmod.stencil.j2`
2. Falls back to paradigm default if not found
3. Renders language-appropriate code (e.g., `divmod(a, b)` in Python, `(a / b, a % b)` in C)

**Extensibility:** Backends MAY define additional intrinsics in `languages/<lang>/runtime/intrinsics.yml`. Custom intrinsics MUST specify inputs, outputs, and whether they are pure.

---

## The Stencil System

### File Organization

Stencils MUST be organized by paradigm, with language-specific overrides:

```
_resources/
  schema/
    semantic_forms.yml        # Form definitions

  paradigms/
    algol/
      stencils/
        bind.stencil.j2
        invoke.stencil.j2
        yield.stencil.j2
        block.stencil.j2
        guard.stencil.j2
        convert.stencil.j2
        access.stencil.j2
        literal.stencil.j2
        ref.stencil.j2
        error.stencil.j2
        allocate.stencil.j2
      config.yml
      overlay_schema.yml

    lisp/
      stencils/
        let.stencil.j2
        invoke.stencil.j2
        yield.stencil.j2
        guard.stencil.j2
        error.stencil.j2
        ...
      config.yml
      overlay_schema.yml

  languages/
    python/
      paradigm: algol
      overlays/
        bind_form.yml
        invoke_form.yml
      bindings/
        ctypes/
          overlays/
            invoke_form.yml
        pyo3/
          ...
    rust/
      paradigm: algol
      bindings/
        unsafe_ffi/
          ...
    clojure/
      paradigm: lisp
      bindings/
        cffi/
          ...
```

### Stencil Design Principles

**Principle 1: Stencils are paradigm-level, not language-level.**

Most Algol languages share the same stencils. Language-specific differences MUST be handled by overlays or rare overrides.

```jinja
{# paradigms/algol/stencils/yield.stencil.j2 #}
{# Works for Python, Rust, Go - language differences in overlays #}

{%- if form.value is none -%}
{{ ctx.doc.text("return") }}{{ ctx.overlay(form_kind="yield_form", key="void_value") }}
{%- elif form.wrapper -%}
{{ ctx.doc.text("return ") }}{{ ctx.doc.text(form.wrapper) }}{{ ctx.doc.text("(") }}{{ ctx.render(form.value) }}{{ ctx.doc.text(")") }}
{%- else -%}
{{ ctx.doc.text("return ") }}{{ ctx.render(form.value) }}
{%- endif -%}
```

**Principle 2: Stencils test discriminators, not compute.**

Testing whether a field is set is ALLOWED - it's a pre-computed fact. Computing whether the field should be set is FORBIDDEN - that belongs in derivations.

**Principle 3: Stencils produce Doc, not strings.**

Stencils MUST emit structured documents that are later pretty-printed:

```jinja
{# paradigms/algol/stencils/block.stencil.j2 #}

{%- for stmt in form.statements -%}
{{ ctx.render(stmt) }}{{ ctx.doc.line() }}
{%- endfor -%}
```

**Principle 4: Stencils compose through explicit rendering.**

```jinja
{# paradigms/lisp/stencils/let.stencil.j2 #}
{# Pure formatting - no computation, no filtering, no set #}

{{ ctx.doc.text("(let [") }}
{%- for binding in form.bindings -%}
{{ ctx.doc.text(binding.name) }}{{ ctx.doc.text(" ") }}{{ ctx.render(binding.value) }}
{%- if not loop.last %}{{ ctx.doc.text(" ") }}{% endif -%}
{%- endfor -%}
{{ ctx.doc.text("]") }}{{ ctx.doc.line() }}
{{ ctx.doc.indent(2) }}{{ ctx.render(form.body) }}{{ ctx.doc.dedent() }}
{{ ctx.doc.text(")") }}
```

### Paradigm Configuration

Each paradigm MUST declare its characteristics and overlay schema:

```yaml
# _resources/paradigms/algol/config.yml

name: algol
description: "Statement-expression languages (C, Rust, Python, Go, etc.)"

characteristics:
  has_statements: true
  has_return: true
  requires_semicolons: varies  # Overlay per language
  block_delimiters: varies     # Overlay per language

defaults:
  statement_separator: "\n"
  block_open: "{"
  block_close: "}"
```

```yaml
# _resources/paradigms/lisp/config.yml

name: lisp
description: "Expression-only languages (Clojure, Scheme, Common Lisp)"

characteristics:
  has_statements: false
  has_return: false  # Last form is value
  requires_semicolons: false
  block_delimiters: parentheses

defaults:
  form_wrapper: "({inner})"
```

---

## The Dispatch Mechanism

### Three-Level Dispatch

Dispatch occurs in three stages:

```
(form.kind, paradigm, target) -> stencil
```

1. **Form Kind**: `bind_form`, `invoke_form`, `let_form`, `block_form`, etc.
2. **Paradigm**: `algol`, `lisp` (Stack reserved for future)
3. **Target**: `(python, ctypes)`, `(rust, pyo3)`, etc.

Most dispatch SHOULD resolve at paradigm level. Target-specific overrides SHOULD be rare.

### Resolution Order

Stencils MUST be resolved in this order:

```
1. Target-specific override:  languages/{lang}/bindings/{binding}/overrides/{form}.stencil.j2
2. Language override:         languages/{lang}/stencils/{form}.stencil.j2
3. Paradigm default:          paradigms/{paradigm}/stencils/{form}.stencil.j2
```

If found at level N, use it. If not found at any level, generation MUST fail with an error.

### Dispatch Implementation

```python
@dataclass(frozen=True)
class Target:
    language: str
    binding: str
    paradigm: str  # Resolved from language config

class FormDispatcher:
    def __init__(self, stencil_loader: StencilLoader):
        self._loader = stencil_loader
        self._cache: dict[tuple[str, str, str, str], Stencil] = {}

    def dispatch(self, form: SemanticForm, target: Target) -> Stencil:
        """Select stencil for form and target."""
        key = (form["kind"], target.paradigm, target.language, target.binding)

        if key not in self._cache:
            self._cache[key] = self._resolve(form["kind"], target)

        return self._cache[key]

    def _resolve(self, form_kind: str, target: Target) -> Stencil:
        """Resolve stencil using fallback chain."""
        paths = [
            f"languages/{target.language}/bindings/{target.binding}/overrides/{form_kind}.stencil.j2",
            f"languages/{target.language}/stencils/{form_kind}.stencil.j2",
            f"paradigms/{target.paradigm}/stencils/{form_kind}.stencil.j2",
        ]

        for path in paths:
            if self._loader.exists(path):
                return self._loader.load(path)

        raise DispatchError(
            f"No stencil for {form_kind} in paradigm {target.paradigm}. "
            f"Searched: {paths}"
        )
```

### Exhaustiveness Validation

At build time, the system MUST validate coverage:

```python
def validate_dispatch_coverage() -> list[CoverageError]:
    """Ensure all (form_kind, paradigm) pairs have stencils."""
    errors = []

    form_kinds = load_form_kinds_from_schema()
    paradigms = load_paradigm_configs()

    for paradigm in paradigms:
        required_forms = get_required_forms_for_paradigm(paradigm)

        for form_kind in required_forms:
            path = f"paradigms/{paradigm}/stencils/{form_kind}.stencil.j2"
            if not stencil_exists(path):
                errors.append(CoverageError(
                    form_kind=form_kind,
                    paradigm=paradigm,
                    message=f"Missing paradigm stencil: {path}"
                ))

    return errors
```

---

## The Doc Algebra

### Purpose

Stencils SHALL NOT perform whitespace math. Indentation bugs are common when templates manage spacing directly. Stencils MUST emit structure; a pretty-printer converts to text.

### Doc Elements

The Doc algebra is defined in `_resources/schema/doc_algebra.yml`. Summary:

| Element | Fields | Description |
|---------|--------|-------------|
| `Text` | `content: string` | Literal text content - rendered as-is |
| `Line` | (none) | Line break that respects current indentation |
| `Indent` | `amount: int`, `content: Doc` | Increase indentation for nested content |
| `Concat` | `elements: list<Doc>` | Concatenate multiple doc elements in sequence |
| `Group` | `content: Doc`, `break_mode: enum` | Group that can be flattened if it fits on one line |

`Doc` is a discriminated union of these five elements (discriminator: `kind`).

**Break modes for Group:**
- `auto` - flatten if fits, break if not (default)
- `always` - always break (force multi-line)
- `never` - never break (force single-line, may overflow)

### Stencil Context

Stencils access Doc building through the render context:

```python
class RenderContext:
    def __init__(self, dispatcher: FormDispatcher, target: Target, overlays: dict):
        self._dispatcher = dispatcher
        self._target = target
        self._overlays = overlays
        self.doc = DocBuilder()

    def render(self, form: dict) -> Doc:
        """Render a form to Doc by dispatching to appropriate stencil."""
        stencil = self._dispatcher.dispatch(form, self._target)
        return stencil.render(form, self)

    def overlay(self, form_kind: str, key: str) -> str:
        """Look up overlay value with canonical path."""
        path = f"{self._target.paradigm}.{form_kind}.{key}"
        return self._resolve_overlay(path)

class DocBuilder:
    """Helper for building Doc elements in stencils."""

    def text(self, content: str) -> Doc:
        return Text(content)

    def line(self) -> Doc:
        return Line()

    def indent(self, amount: int = 2) -> Doc:
        # Returns indent marker
        ...

    def dedent(self) -> Doc:
        # Returns dedent marker
        ...
```

### Pretty Printer

```python
def pretty_print(doc: Doc, width: int = 80, indent_str: str = "    ") -> str:
    """Convert Doc to string with proper indentation."""
    lines = []
    current_line = []
    indent_level = 0

    def emit(d: Doc):
        nonlocal indent_level
        if isinstance(d, Text):
            current_line.append(d.content)
        elif isinstance(d, Line):
            lines.append(indent_str * indent_level + "".join(current_line))
            current_line.clear()
        elif isinstance(d, Indent):
            indent_level += d.amount
            emit(d.content)
            indent_level -= d.amount
        elif isinstance(d, Concat):
            for elem in d.elements:
                emit(elem)
        elif isinstance(d, Group):
            emit(d.content)

    emit(doc)
    if current_line:
        lines.append(indent_str * indent_level + "".join(current_line))

    return "\n".join(lines)
```

### Benefits

- Stencils do NOT do whitespace math - they emit structure
- Indentation bugs eliminated - pretty-printer handles all spacing
- Formatting is a post-pass - can switch styles without changing stencils
- Easier to add new paradigms - no formatting concerns in stencil logic

---

## Enforcement

### The Problem

Jinja2 is Turing-complete. Computation in templates cannot be structurally prevented. Enforcement uses:

1. **Whitelist Environment** - Allow only specific capabilities
2. **Stencil Linting** - Detect violations statically
3. **Derivation Linting** - Detect operation name switching in derivations

### Whitelist Jinja Environment

Stencils MUST use a restricted Jinja environment:

```python
from jinja2.sandbox import SandboxedEnvironment

def create_stencil_environment() -> SandboxedEnvironment:
    """Create environment that prevents computation via WHITELIST."""

    env = SandboxedEnvironment(
        undefined=StrictUndefined,
        autoescape=False,
    )

    # WHITELIST: Only these filters allowed
    env.filters = {
        "indent": indent_filter,
    }

    # WHITELIST: Only these tests allowed
    env.tests = {
        "none": lambda x: x is None,
        "defined": lambda x: x is not None,
    }

    # WHITELIST: Only these globals allowed
    env.globals = {}  # None - all data comes through form and ctx

    return env
```

### Stencil Linting Rules

The following patterns are FORBIDDEN in stencils:

```python
FORBIDDEN_PATTERNS = [
    # Arithmetic operations
    (r'{{.*[+\-*\/\%].*}}', "arithmetic in interpolation"),

    # String value comparisons (except discriminators)
    (r'{%\s*if\s+(?!form\.(kind|\w+_kind)).*==\s*["\']', 
     "string comparison (use discriminator field)"),

    # Numeric comparisons
    (r'{%\s*if\s+.*[<>]=?',
     "numeric comparison (pre-compute boolean in derivation)"),

    # Assignments
    (r'{%\s*set\s+', "{% set %} (all computation in derivations)"),

    # Filter operations that compute
    (r'\|\s*map\s*\(', "map filter (pre-compute in derivation)"),
    (r'\|\s*selectattr\s*\(', "selectattr filter"),
    (r'\|\s*rejectattr\s*\(', "rejectattr filter"),
    (r'\|\s*sort\s*\(', "sort filter"),
    (r'\|\s*unique", "unique filter"),
    (r'\|\s*list", "list filter"),
    (r'\|\s*first", "first filter"),
    (r'\|\s*last", "last filter"),
    (r'\|\s*dictsort", "dictsort filter"),

    # Macro definitions
    (r'{%\s*macro\s+', "{% macro %}"),
    (r'{%\s*call\s+', "{% call %}"),
    (r'{%\s*filter\s+', "{% filter %}"),
    (r'{%\s*with\s+', "{% with %}"),
]
```

The following patterns are ALLOWED:

```python
ALLOWED_IF_PATTERNS = [
    # Testing form discriminators
    r'{%\s*if\s+form\.kind\s*==\s*["\']',
    r'{%\s*if\s+form\.\w+\.kind\s*==\s*["\']',

    # Testing boolean fields
    r'{%\s*if\s+form\.\w+\s*%}',
    r'{%\s*if\s+form\.\w+\.\w+\s*%}',

    # Testing none
    r'{%\s*if\s+form\.\w+\s+is\s+(not\s+)?none',

    # Loop conditionals
    r'{%\s*if\s+(not\s+)?loop\.(first|last)',
]
```

### Derivation Linting

Derivations MUST NOT switch on operation names. The linter MUST detect:

```python
FORBIDDEN_IN_DERIVATIONS = [
    r'op\.name\s*==',
    r'op\[.name.\]\s*==',
    r'operation\.name\s*==',
    r"if\s+.*\.name\s*in\s*["",
    r"if\s+.*\.name\s*in\s*\(",
    r"if\s+.*\.name\s*in\s*\{",

    # Hardcoded operation name strings
    r'["\']dot["\']\s*:',
    r'["\']gemm["\']\s*:',
    r'["\']gesv["\']\s*:',
]
```

See `derivation-registry.md` for derivation rules.

### Allowed vs Forbidden Summary

| Allowed | Example | Reason |
|---------|---------|--------|
| Test discriminators | `{% if form.kind == "bind_form" %}` | Selecting syntax for pre-decided type |
| Test presence | `{% if form.wrapper %}` | Pre-computed by derivation |
| Iterate children | `{% for f in form.forms %}` | Structural traversal |
| Call ctx.render | `{{ ctx.render(form.value) }}` | Delegated rendering |
| Call ctx.overlay | `{{ ctx.overlay(form_kind="bind", key="keyword") }}` | Pre-defined data lookup |
| Call ctx.doc.* | `{{ ctx.doc.text("return") }}` | Doc algebra construction |
| Format strings | `{{ form.name }}` | Simple interpolation |
| Test loop.first/last | `{% if not loop.last %}` | Loop structure |

| Forbidden | Example | Fix |
|-----------|---------|-----|
| Value comparisons | `{% if dtype.size > 4 %}` | Add `dtype.is_large` boolean in derivation |
| Name comparisons | `{% if op.name == "dot" %}` | NEVER - violates core invariant |
| Arithmetic | `{{ count + 1 }}` | Compute in derivations |
| Method calls | `{{ items.sort() }}` | Sort in derivations |
| Complex logic | `{% if a and b or c %}` | Combine in derivations |
| set statements | `{% set x = ... %}` | Compute in derivations |
| selectattr/rejectattr | `{{ items | selectattr(...) }}` | Filter in derivations |

---

## Overlay System

### Canonical Overlay Resolution

Overlays MUST use a single, consistent API:

```python
# CORRECT
ctx.overlay(form_kind="yield_form", key="void_value")

# FORBIDDEN - ambiguous
ctx.overlay("yield", "void_value")
ctx.overlay("paradigm.defaults.sequence_separator")
```

### Overlay Schema Validation

Each paradigm MUST define what overlays are valid:

```yaml
# _resources/paradigms/algol/overlay_schema.yml

overlay_schema:
  yield_form:
    void_value:
      type: string
      default: ""
      description: "Value to return for void functions"
    keyword:
      type: string
      default: "return"
      description: "Return keyword"

  bind_form:
    keyword:
      type: string
      default: "let"
      description: "Binding keyword"
    mutable_keyword:
      type: string
      default: "let mut"
      description: "Mutable binding keyword"
    separator:
      type: string
      default: " = "
      description: "Name-value separator"

  invoke_form:
    ffi_prefix:
      type: string
      default: ""
      description: "Prefix for FFI calls"
    unsafe_wrapper:
      type: string
      default: "unsafe {{ }}"
      description: "Wrapper for unsafe calls"

  block_form:
    open:
      type: string
      default: "{"
      description: "Block opening delimiter"
    close:
      type: string
      default: "}"
      description: "Block closing delimiter"
```

### Overlay Resolution Chain

Overlays MUST be resolved in this order:

```
1. binding-specific: languages/{lang}/bindings/{binding}/overlays/{form_kind}.yml
2. language-specific: languages/{lang}/overlays/{form_kind}.yml
3. paradigm default: paradigms/{paradigm}/defaults/{form_kind}.yml
```

**Example overlay files:**

```yaml
# languages/rust/bindings/unsafe_ffi/overlays/invoke_form.yml
ffi_prefix: ""
unsafe_wrapper: "unsafe { {inner} }"

# languages/python/overlays/bind_form.yml
keyword: ""           # Python has no let keyword
separator: " = "

# languages/go/overlays/bind_form.yml
keyword: ""
separator: " := "     # Go uses := for inference
```

---

## Concrete Examples

### Example: BLAS sdot

**Input: YAML Annotation**

```yaml
# cblas_level1.yml
sdot:
  level: 1
  category: dot_product
  dtypes: [f32]
  params:
    - name: x
      role: input_array
    - name: y
      role: input_array
  result:
    kind: scalar
```

**Derivations Compute the Code Model**

```python
@registry.register("method_body", Scope.METHOD)
def derive_method_body(variant: Variant, params: list[Param], result: Result) -> dict:
    """Construct the semantic form tree for method body."""
    forms = []

    # Bind dimension
    forms.append({
        "kind": "bind_form",
        "name": "n",
        "value": {
            "kind": "invoke_form",
            "target": {"kind": "builtin", "name": "len"},
            "arguments": [{"kind": "ref_form", "name": params[0].name}]
        }
    })

    # Build FFI call
    ffi_args = derive_ffi_arguments(variant, params)

    forms.append({
        "kind": "bind_form",
        "name": "result",
        "value": {
            "kind": "invoke_form",
            "target": {
                "kind": "ffi_call",
                "c_name": variant.c_name,
                "library": "cblas",
                "safety": "unsafe"
            },
            "arguments": ffi_args
        }
    })

    # Yield result
    forms.append({
        "kind": "yield_form",
        "value": {"kind": "ref_form", "name": "result"}
    })

    return {"kind": "sequence_form", "forms": forms}
```

**Paradigm-Aware Lowering**

For Algol (Python/Rust/Go):
```yaml
block_form:
  kind: block_form
  statements:
    - kind: bind_form
      name: n
      value: { kind: invoke_form, target: { kind: builtin, name: len }, ... }
    - kind: bind_form
      name: result
      value: { kind: invoke_form, target: { kind: ffi_call, c_name: cblas_sdot, ... }, ... }
    - kind: yield_form
      value: { kind: ref_form, name: result }
```

For Lisp (Clojure):
```yaml
let_form:
  kind: let_form
  bindings:
    - name: n
      value: { kind: invoke_form, target: { kind: builtin, name: len }, ... }
    - name: result
      value: { kind: invoke_form, target: { kind: ffi_call, c_name: cblas_sdot, ... }, ... }
  body:
    kind: yield_form
    value: { kind: ref_form, name: result }
```

**Output (Python/ctypes):**
```python
n = len(x)
result = lib.cblas_sdot(n, x, 1, y, 1)
return result
```

**Output (Clojure/cffi):**
```clojure
(let [n (count x)
      result (ffi/cblas_sdot n x 1 y 1)]
  result)
```

### Example: Error Handling Form

**The Form:**

```yaml
error_form:
  kind: error_form
  strategy: result
  try_form:
    kind: invoke_form
    target: { kind: ffi_call, c_name: LAPACKE_dgesv, safety: unsafe }
    arguments: [...]
  catch_form:
    kind: invoke_form
    target: { kind: builtin, name: "error" }
    arguments: [{ kind: literal_form, value: "LAPACK error", value_type: str }]
  error_type: "LapackError"
```

**Algol Rendering (Rust with Result):**

```jinja
{# paradigms/algol/stencils/error.stencil.j2 #}

{%- if form.strategy == "result" -%}
{{ ctx.doc.text("let __info = ") }}{{ ctx.render(form.try_form) }}{{ ctx.doc.text(";") }}{{ ctx.doc.line() }}
{{ ctx.doc.text("if __info != 0 {") }}{{ ctx.doc.line() }}
{{ ctx.doc.text("    return Err(") }}{{ ctx.doc.text(form.error_type) }}{{ ctx.doc.text("::from_info(__info));") }}{{ ctx.doc.line() }}
{{ ctx.doc.text("}") }}
{%- elif form.strategy == "try_catch" -%}
{{ ctx.doc.text("try {") }}{{ ctx.doc.line() }}
{{ ctx.doc.text("    ") }}{{ ctx.render(form.try_form) }}{{ ctx.doc.line() }}
{{ ctx.doc.text("} catch (e) {") }}{{ ctx.doc.line() }}
{{ ctx.doc.text("    ") }}{{ ctx.render(form.catch_form) }}{{ ctx.doc.line() }}
{{ ctx.doc.text("}") }}
{%- elif form.strategy == "panic" -%}
{{ ctx.render(form.try_form) }}
{%- endif -%}
```

---

## invoke_target Variants

The `invoke_target` discriminated union is CLOSED. Only these variants are valid:

| Variant | Fields | Example |
|---------|--------|---------|
| `ffi_call` | c_name, library, safety | `cblas_ddot`, `LAPACKE_dgesv` |
| `builtin` | name | `len`, `count`, `sizeof` |
| `method_call` | receiver, method | `x.as_ptr()`, `arr.len()` |
| `operator` | symbol, arity | `+`, `*`, `[]` |

---

## Semantic Forms Reference

| Form | Fields | Intent |
|------|--------|--------|
| `bind_form` | name, value, mutable | Associate name with value |
| `invoke_form` | target, arguments, result_binding | Apply operation |
| `yield_form` | value, wrapper | Produce method result |
| `sequence_form` | forms | Order sub-forms (generic - lowered by derivation) |
| `guard_form` | condition, then_form, else_form | Conditional execution |
| `convert_form` | source, target_type, conversion_kind | Type conversion |
| `access_form` | base, accessor | Access compound value |
| `literal_form` | value, value_type | Literal value |
| `ref_form` | name | Reference to binding |
| `let_form` | bindings, body | Lexical bindings (Lisp-native) |
| `block_form` | statements, has_braces | Statement block (Algol-native) |
| `error_form` | strategy, try_form, catch_form, error_type | Error handling |
| `allocate_form` | name, shape, dtype, initializer | Allocate output storage |
| `loop_form` | iterator, iterable, body | Iterate over elements |
| `struct_form` | name, type_params, fields, visibility | Define composite type |
| `field_form` | name, field_type, default, visibility | Declare field in type |
| `impl_form` | target_type, type_params, trait_name, methods | Group method implementations |
| `method_def_form` | name, params, return_type, body, visibility | Define a method |
| `param_def` | name, param_type, default, role, access_mode | Parameter in method definition |
| `constructor_form` | type_name, field_values | Construct type instance |

---

## param_def Fields

The `param_def` form represents a parameter in a method definition. Beyond basic type information, it captures semantic intent that paradigm stencils interpret appropriately.

### Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | identifier | (required) | Parameter name |
| `param_type` | type_ref | (required) | Parameter type |
| `default` | form | null | Default value expression |
| `role` | param_role | `regular` | Semantic role in method |
| `access_mode` | access_mode | null | How parameter is accessed (borrow semantics) |

### role Field

Marks the semantic role of the parameter:

| Value | Meaning |
|-------|---------|
| `self` | This parameter is the receiver/dispatch target (what the method operates on) |
| `regular` | Normal parameter (default) |

The `role` field captures semantic intent without prescribing syntax. Paradigm stencils interpret it:

- **Algol paradigm (Rust, Go)**: `role: self` renders as receiver syntax (`&self`, `(a *Array)`)
- **Lisp paradigm (CLOS, Clojure)**: `role: self` may be ignored or treated as the first regular param

### access_mode Field

For languages with borrow/ownership semantics, this field specifies how the parameter is accessed:

| Value | Meaning | Rust Example | Go Example |
|-------|---------|--------------|------------|
| `ref` | Immutable borrow | `&self` | `(a *Array)` (read) |
| `mut_ref` | Mutable borrow | `&mut self` | `(a *Array)` (write) |
| `owned` | Take ownership | `self` | `(a Array)` by value |
| `pointer` | Raw pointer | `*const Self` | `*Array` |

When `access_mode` is null, paradigm stencils use language-specific defaults.

### Combined Rendering

The combination of `role` and `access_mode` determines how a parameter renders in method signatures:

| role | access_mode | Rust | Go |
|------|-------------|------|-----|
| `self` | `ref` | `&self` | `(a *Array)` |
| `self` | `mut_ref` | `&mut self` | `(a *Array)` |
| `self` | `owned` | `self` | `(a Array)` |
| `regular` | `ref` | `x: &T` | `x *T` |
| `regular` | `mut_ref` | `x: &mut T` | `x *T` |
| `regular` | `owned` | `x: T` | `x T` |

### Example

```yaml
# Method definition with self receiver
method_def_form:
  name: dot
  params:
    - name: self
      param_type: { kind: primitive_ref, name: Self }
      role: self
      access_mode: ref
    - name: other
      param_type: { kind: primitive_ref, name: Array }
      role: regular
      access_mode: ref
  return_type: { kind: dtype_ref, dtype: f64 }
  body: { ... }
```

**Rust output:**
```rust
fn dot(&self, other: &Array) -> f64 { ... }
```

**Go output:**
```go
func (a *Array) Dot(other *Array) float64 { ... }
```

---

## Pattern Code Shapes

Each `OperationPattern` declares code generation characteristics beyond computational metadata:

### Code Shape Properties

| Property | Type | Description |
|----------|------|-------------|
| `call_style` | CallStyle | How the method body invokes FFI |
| `output_mode` | OutputMode | What the method returns |
| `iteration_kind` | IterationKind | How iteration is structured |

### CallStyle Values

| Value | Description | Example |
|-------|-------------|---------|
| `direct_array` | Pass arrays directly to FFI | BLAS sdot, sgemm |
| `loop_scalar` | Allocate output, loop elements, call scalar FFI | SLEEF exp, tanh |
| `vectorized_batch` | Call vectorized FFI with array chunks | Future optimization |
| `no_ffi` | Pure language implementation | View operations |

### OutputMode Values

| Value | Description |
|-------|-------------|
| `scalar` | Returns scalar value |
| `self` | Modifies and returns self |
| `new_array` | Allocates and returns new array |
| `tuple` | Returns multiple values |

### IterationKind Values

| Value | Description |
|-------|-------------|
| `none` | No iteration (single FFI call) |
| `elementwise` | Simple element-by-element |
| `elementwise_broadcast` | With broadcasting logic |

### Pattern Code Shape Assignments

| Pattern | call_style | output_mode | iteration_kind |
|---------|------------|-------------|----------------|
| reduction | direct_array | scalar | none |
| unary_reduction | direct_array | scalar | none |
| transform | direct_array | self | none |
| elementwise_unary | loop_scalar | new_array | elementwise |
| elementwise_binary | loop_scalar | new_array | elementwise_broadcast |
| matrix_vector | direct_array | new_array | none |
| matrix_matrix | direct_array | new_array | none |

---

## Cross-References

- **Pipeline:** See `pipeline.md` - Where Form Lowering fits in the generation pipeline
- **Derivation Registry:** See `derivation-registry.md` - How form-producing derivations are registered
- **Substrates:** See `substrates.md` - Language-specific overlays and type mappings
- **Wrapper Transformations:** See `wrapper-transformations.md` - How transformations are expressed as forms
- **Glossary:** See `glossary.md` - General terminology definitions
