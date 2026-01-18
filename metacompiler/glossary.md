# Glossary

**Status:** Reference
**Version:** 0.9-candidate

Quick reference for metacompiler terminology. Each term links to the document where it's defined.

---

## A

**Availability**
Whether an operation/variant can be used with a given (backend, language, platform) combination. Computed during the Availability stage. See `pipeline.md`.

**Array Layer**
The user-facing API layer that implements methods like `arr.dot(other)`. Sits atop the Wrapper layer. See `composition.md`.

---

## B

**Backend**
*Deprecated terminology.* See **Provider** for the entity that maps modules to native libraries. The term "backend" may still appear in CLI flags (e.g., `--backend openblas`) for historical reasons, but the canonical entity name is Provider.

**Binding**
The FFI mechanism connecting a language to native libraries (ctypes, cgo, JNI, etc.). One of the 14 entities. See `entities.md`.

---

## C

**Call Style**
How the Array layer invokes BLAS operations: `direct`, `wrapped`, or `generic_dispatch`. Determined by binding configuration. See `composition.md`.

**Consume (phase type)**
A protocol phase that takes ownership of a handle and releases its resources. See `protocol-algebra.md`.

**Create (phase type)**
A protocol phase that allocates a resource and returns a handle. See `protocol-algebra.md`.

---

## D

**Derivation**
A pure function that computes a field value from other fields. Registered in the derivation registry and executed in topological order. See `derivation-registry.md`.

**Derived Field**
A field computed from primitives via principled rules, never stated in YAML. Contrast with Primitive Field. See `annotation-fields.md`.

**Derivation Registry**
The unified registry of derivations, their inputs, and execution order (DAG with scopes). See `derivation-registry.md`.

**DType**
Data type entity with language-specific representations: `f32`, `f64`, `c64`, `c128`, etc. Each DType has core facts (size, alignment, groups) and derived fields (rust_type, python_numpy, go_type) computed per generation target. One of the 14 entities. See `entities.md`.

**Doc**
A structured document element from the Doc algebra (Text, Line, Indent, Concat, Group). Stencils produce Doc elements; the pretty-printer converts them to text. See `stencils.md` section "The Doc Algebra".

---

## E

**Enrichment**
The second pipeline stage where derived fields are computed and facts are generated. See `pipeline.md`.

**Entity**
One of 14 conceptual types in the metacompiler model: Library, Operation, Variant, DType, Interface, InterfaceBinding, Protocol, Method, Provider, NativeLibrary, Substrate, Language, Binding, Platform. See `entities.md`.

**Evaluated Field**
A field whose value requires effectful computation (e.g., calling numpy). Processed separately from pure derivations. See `annotation-fields.md`.

---

## F

**Fact**
A language-agnostic statement about what a method does (preconditions, result shape, etc.). Rendered differently per substrate. See `facts.md`.

**FFI Layer**
The lowest code layer: raw bindings to C ABI functions. See `composition.md`.

**Fixture**
Test data with known inputs and expected outputs, computed at generation time using numpy as oracle. See `annotation-fields.md`.

**Form Lowering**
The process of transforming paradigm-neutral semantic forms (e.g., `sequence_form`) into paradigm-specific forms (e.g., `block_form` for Algol, `let_form` for Lisp) before rendering. Occurs in pipeline Stage 4.5. See `stencils.md` section "Paradigm-Aware Lowering" and `pipeline.md`.

---

## G

**GenerationTarget**
The tuple `(PackageSpec, Language, Binding, Platform)` that fully determines a generation run. PackageSpec contains the resolved Provider configuration. See `entities.md` and `pipeline.md`.

---

## H

**Handle**
An opaque pointer or resource reference managed by a protocol. Has visibility (public/internal) and lifetime (heap/stack/global). See `protocol-algebra.md`.

---

## G

**Global State (protocol shape)**
A protocol with no handles that mutates process-global or thread-local state (e.g., `set_num_threads`). See `protocol-algebra.md`.

---

## I

**Interface**
A named ABI contract for accessing operations within a library (e.g., `blas/cblas`, `lapack/lapacke`, `lapack/fortran_lapack`). Different interfaces provide different symbol names, calling conventions, and parameter sets. One of the 14 entities. See `entities.md` and `interfaces.md`.

**InterfaceBinding**
FFI signatures for operations on a specific interface. Provides the concrete C names, parameter types, and return types for calling an operation via a particular interface. One of the 14 entities. See `entities.md` and `interfaces.md`.

---

## L

**Library**
A named collection of related operations (BLAS, LAPACK). One of the 14 entities. See `entities.md`.

**Loading**
The first pipeline stage where YAML files are parsed and validated. See `pipeline.md`.

---

## M

**Manifest**
The output of the Availability stage: a map of what's available/unavailable for a given target. See `pipeline.md`.

**Method**
A user-facing Array API function that maps to BLAS/LAPACK operations. One of the 14 entities. See `entities.md`.

**Module**
A coherent set of operations with a unified interface (blas, math, fft). Configuration entity for organizing providers. See `module-composition.md`.

---

## N

**NativeLibrary**
A physical native library artifact that provides BLAS/LAPACK implementations (e.g., OpenBLAS, MKL, BLIS). Declares which interfaces it provides and its integer model (LP64 vs ILP64). One of the 14 entities. See `entities.md`.

---

## O

**Operation**
A logical computation independent of dtype or ABI (dot, gemm, gesv). One of the 14 entities. See `entities.md`.

**Overlay**
Paradigm-specific or language-specific data that provides concrete values for semantic form rendering (e.g., binding keywords, block delimiters). Overlays are pure data, never logic. Accessed via `ctx.overlay(form_kind, key)` in stencils. See `stencils.md` section "Overlay System".

---

## P

**Pattern**
Semantic classification of an operation: reduction, transform, solve, matrix_vector, matrix_matrix, etc. Drives test shape derivation. See `annotation-fields.md`.

**Phase**
A step in a protocol's lifecycle (Create, Use, Configure, Consume, Query). See `protocol-algebra.md`.

**Phase Type**
One of six protocol phase categories: Create, Use, Configure, Consume, Query, MutateGlobal. See `protocol-algebra.md`.

**Pipeline**
The 6-stage generation process: Loading → Enrichment → Availability → Re-Enrichment → Form Lowering → Rendering. Each stage is mechanical and deterministic. See `pipeline.md`.

**Paradigm**
A family of languages sharing fundamental execution semantics. Current paradigms: `algol` (statement/expression languages like Python, Rust, Go), `lisp` (expression-only languages like Clojure), `stack` (postfix languages). Paradigms determine which stencils are used for rendering. See `stencils.md`.

**Platform**
Runtime constraints (native, wasm, embedded). One of the 14 entities. See `entities.md`.

**Precondition**
A condition that must hold before calling an operation (lengths_equal, dtypes_equal, is_square, etc.). See `facts.md`.

**Primitive Field**
A field that must be stated in YAML - cannot be derived. Contrast with Derived Field. See `annotation-fields.md`.

**Protocol**
A lifecycle and state management pattern for handles (query, global_state, plan-execute, session, etc.). One of the 14 entities. See `protocol-algebra.md`.

**Protocol Shape**
Classification of a protocol's handle pattern: QUERY, GLOBAL_STATE, RAII_TYPE, INTERNAL_WORKSPACE, SESSION_WITH_CHILDREN, LEAKY_HANDLE, BORROWED_HANDLE. See `protocol-algebra.md`.

**Provider**
An implementation unit that maps modules (blas, lapack, fft) to NativeLibraries. Providers are composed in PackageSpecs to determine which native libraries supply each module. One of the 14 entities. See `module-composition.md` and `entities.md`.

---

## Q

**Query (protocol shape)**
A protocol with no handles representing pure read operations with no side effects. Most BLAS operations are queries. Like HTTP GET or SQL SELECT. See `protocol-algebra.md`.

---

## R

**RAII_TYPE (protocol shape)**
A protocol with public Create and Consume phases - generates wrapper struct with Drop/destructor. See `protocol-algebra.md`.

**Rendering**
The fourth pipeline stage where templates produce language-specific code. See `pipeline.md`.

**Runtime Forms**
A statement/expression DSL for runtime algorithms in `schema/runtime.yml` (broadcasting, strides, view transforms). Rendered directly via runtime stencils and not subject to semantic form lowering. See `stencils.md` and `pipeline.md`.

**Runtime Intrinsic**
A built-in function available in runtime algorithms with fixed semantics but language-specific implementation. Examples: `min`, `max`, `divmod`, `unravel_index`, `ravel_multi_index`. Intrinsics are declared in `schema/types.yml` under `runtime_intrinsics.canonical_intrinsics`. See `stencils.md`.

**Role**
Semantic classification of a parameter: input_array, output_array, dimension, stride, etc. See `annotation-fields.md`.

---

## S

**Scope**
The entity level at which a derivation operates: OPERATION, VARIANT, PROTOCOL, METHOD. See `derivation-registry.md`.

**Substrate**
The set of conventions, type mappings, and idioms that make generated code idiomatic for a language. One of the 14 entities. See `substrates.md`.

**Semantic Form**
A paradigm-neutral description of computational intent. Forms describe WHAT happens, not HOW it's written in a particular language. Core forms: `bind_form`, `invoke_form`, `yield_form`, `sequence_form`, `guard_form`. Forms are produced by derivations and consumed by stencils. See `stencils.md` section "The Semantic Form Model".

**Stencil**
A small Jinja template fragment that renders ONE semantic form for ONE paradigm. Stencils have no logic - they only format pre-computed data using the Doc algebra. File extension: `.stencil.j2`. Stencils are organized by paradigm under `_resources/paradigms/{paradigm}/stencils/`. See `stencils.md`.

---

## T

**Test Shape**
Classification of how to test an operation: scalar_reduction, inplace_vector, matrix_multiply, etc. Derived from pattern and return type. See `annotation-fields.md`.

**Tier**
Coarse operation classification: `vector` (Level 1), `matrix` (Level 2/3), `special`. Derived from BLAS level. See `annotation-fields.md`.

---

## U

**Unavailable Policy**
What to do when an operation isn't supported: `omit` (don't generate) or `stub` (generate error-raising function). Language configuration. See `pipeline.md`.

**Use (phase type)**
A protocol phase that borrows a handle for computation without consuming it. See `protocol-algebra.md`.

---

## V

**Variant**
A concrete ABI function with specific dtype (sdot, ddot, cdotu). One of the 14 entities. See `entities.md`.

**ViewTransform**
A first-class entity defining how view operations (slice, transpose, reshape, broadcast, reverse) compute output shape, strides, and offset. ViewTransforms are pure computations (no side effects) that resolve to runtime algorithms based on backend layout order. Types declared in `_resources/schema/types.yml`, algorithms in `_resources/schema/runtime.yml`. See `entities.md` and `stencils.md`.

---

## W

**Wrapper Layer**
The middle code layer providing ergonomic functions with simplified signatures. See `composition.md`.

---

## Cross-Reference Index

| Concept | Primary Document |
|---------|-----------------|
| Entities (10 types) | `entities.md` |
| Fields (primitive, derived, evaluated) | `annotation-fields.md` |
| Derivation mechanism | `derivation-registry.md` |
| Pipeline stages | `pipeline.md` |
| Protocol phases & shapes | `protocol-algebra.md` |
| Language idioms | `substrates.md` |
| Code layers | `composition.md` |
| Module/provider system | `module-composition.md` |
| Fact types | `facts.md` |
| Error handling | `error-model.md` |
| Testing approach | `testing-strategy.md` |
| Concrete example | `walkthrough.md` |
| Semantic forms & stencils | `stencils.md` |
| Form lowering | `stencils.md`, `pipeline.md` |
| Doc algebra | `stencils.md` |
| Paradigms | `stencils.md` |
| Overlays | `stencils.md`, `substrates.md` |
