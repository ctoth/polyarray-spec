# End-to-End Walkthrough: From Annotation to Generated Code

**Status:** Normative
**Version:** 0.9-candidate

This document traces a single operation (`dot`) from YAML annotation through the 4-stage pipeline to generated code. Every step is concrete and traceable.

---

## Overview: The Pipeline

```
Loading  -->  Enrichment  -->  Availability  -->  Rendering
(YAML)        (IR + facts)     (manifest)         (code)
```

We'll follow `dot` through each stage.

---

## Stage 1: Loading

### 1.1 The BLAS Annotation

Source: `annotations/cblas_level1.yml`

```yaml
operations:
  dot:
    description: "Compute dot product of two vectors: result = x * y"
    x_formula: "result = sum(x[i*incx] * y[i*incy] for i in range(n))"  # Extension field for docs
    level: 1                # <-- primitive: BLAS level (required)
    pattern: reduction      # <-- primitive: what kind of operation (carries benchmark metadata)

    variants:
      sdot:
        c_name: cblas_sdot
        dtype: float32
        return_type: float32
        params:
          n: {type: blasint, role: dimension}
          x: {type: float32*, role: input_array, shape: "n*incx"}
          incx: {type: blasint, role: stride, for: x}
          y: {type: float32*, role: input_array, shape: "n*incy"}
          incy: {type: blasint, role: stride, for: y}

      ddot:
        c_name: cblas_ddot
        dtype: float64
        return_type: float64
        params:
          n: {type: blasint, role: dimension}
          x: {type: float64*, role: input_array, shape: "n*incx"}
          incx: {type: blasint, role: stride, for: x}
          y: {type: float64*, role: input_array, shape: "n*incy"}
          incy: {type: blasint, role: stride, for: y}
```

**Primitives stated (not derived):**
- `level: 1` - BLAS level (required)
- `pattern: reduction` - semantic pattern (reduces arrays to scalar). Benchmark configuration derives from this pattern's metadata in `schema/types.yml`.
- `dtype`, `return_type` - concrete types per variant
- `params[].role` - dimension, input_array, stride (see entities.md)
- `x_formula` - extension field for documentation (optional)

### 1.2 The Array Spec

Source: `spec/array.yml`

```yaml
methods:
  dot:
    description: "Compute dot product of two vectors"
    operation: dot               # <-- links to BLAS operation
    array_method_pattern: chained
    preconditions:
      - type: lengths_equal
        arrays: [self, other]
      - type: dtypes_equal
        arrays: [self, other]
    params:
      - name: other
        kind: array
        dtype_constraint: same
    result:
      kind: scalar
```

**What this adds:**
- `operation: dot` links the Array method to the BLAS operation
- `array_method_pattern: chained` tells templates how to render the method shape
- `preconditions` define constraints to check before calling BLAS
- `result.kind: scalar` determines return type pattern

### 1.3 View Method (No Operation)

```yaml
methods:
  shape:
    description: "Return shape tuple"
    array_method_pattern: view
    preconditions: []
    params: []
    result:
      kind: expr
      expr: self.shape
```

This method has no `operation`. METHOD-scope derivations still compute:
- `preconditions_facts` (empty list)
- `method_params` (empty list)
- `result_facts` (`expr` with `self.shape`)
- `blas_op` = `null`
- `call_pattern` derived from binding (still needed for template dispatch)

### 1.4 Protocol Classification

The `dot` operation has no handles - it's a **Query** protocol (see protocol-algebra.md):

```
query = Query
```

Since `dot` reads arrays and returns a scalar without creating or consuming any handles and has no global side effects:
- **Phase type:** Query (pure computation, no handle effect)
- **Protocol shape:** QUERY (no handles, pure read, no mutation)

**What this means for templates:** No wrapper struct, no RAII cleanup. Just a function call.

---

## Stage 2: Enrichment

Enrichment operates on field values, never on operation names. It applies mechanical derivations.

### 2.1 Parameter Grouping

From `params[].role`, compute `param_groups`:

```python
# Input (from annotation):
params = {
    'n': {role: 'dimension'},
    'x': {role: 'input_array'},
    'incx': {role: 'stride', for: 'x'},
    'y': {role: 'input_array'},
    'incy': {role: 'stride', for: 'y'}
}

# Output (mechanical grouping by role):
variant['param_groups'] = {
    'dimensions': ['n'],
    'input_arrays': ['x', 'y'],
    'strides': {'x': 'incx', 'y': 'incy'}
}
```

### 2.2 Method Facts Computation

Combining array spec + annotations produces facts:

```python
facts['dot'] = MethodFacts(
    name='dot',
    description='Compute dot product of two vectors',
    params=[
        ParamFacts(name='other', kind='array', dtype_constraint='same')
    ],
    preconditions=[
        PreconditionFacts(fact='lengths_equal', arrays=['self', 'other']),
        PreconditionFacts(fact='dtypes_equal', arrays=['self', 'other'])
    ],
    blas_op=BlasOpFacts(
        name='dot',
        # Canonical dtype keys, values are full variant dicts
        f32={'name': 'sdot', 'dtype': 'f32', 'c_name': 'cblas_sdot', ...},
        f64={'name': 'ddot', 'dtype': 'f64', 'c_name': 'cblas_ddot', ...},
        arg_map={
            'n':    {'kind': 'length', 'source': 'self'},
            'x':    {'kind': 'data', 'source': 'self'},
            'incx': {'kind': 'literal', 'value': 1},
            'y':    {'kind': 'data', 'source': 'other'},
            'incy': {'kind': 'literal', 'value': 1}
        }
    ),
    result=ResultFacts(kind='scalar'),
    call=CallFacts(
        style='generic_dispatch',  # Computed from binding.call_style
        dispatcher_name='dot'
    ),
    protocol=ProtocolFacts(
        shape='query',  # Computed from protocol classification
        phase_type='Query'
    )
)
```

**Key insight:** `call.style` is computed from binding configuration, not specified in YAML. This is "push logic into codegen."

### 2.3 Fixtures

Test fixtures are computed mechanically by evaluating numpy expressions:

```python
# Fixture definition (stated in spec or computed from pattern):
fixture_inputs = {'x': [1.0, 2.0, 3.0], 'y': [4.0, 5.0, 6.0]}
fixture_expr = "np.dot(x, y)"

# Mechanical evaluation:
fixtures['dot'] = {
    'inputs': fixture_inputs,
    'expected': 32.0  # 1*4 + 2*5 + 3*6 = 32
}
```

### 2.4 Fixtures Caching

Fixtures are cached by a hash of:
- Operation primitives (spec content)
- Generator version
- NumPy version

Changing any of these invalidates the cache; no template logic decides cache invalidation.

### 2.5 LAPACK + Protocol Example (gesv)

**Annotation (simplified):**

```yaml
operations:
  gesv:
    level: null
    pattern: solve
    variants:
      dgesv:
        c_name: LAPACKE_dgesv
        dtype: f64
        return_type: int
        params:
          n: {type: blasint, role: dimension}
          nrhs: {type: blasint, role: dimension}
          a: {type: double*, role: inout_array}
          lda: {type: blasint, role: leading_dim, for: a}
          ipiv: {type: blasint*, role: output_array}
          b: {type: double*, role: inout_array}
          ldb: {type: blasint, role: leading_dim, for: b}
          info: {type: blasint*, role: output_scalar}
        error_model: lapack_info
        info_param: info
        info_meanings:
          0: success
          negative: { kind: invalid_argument, message: "arg {-info} invalid" }
          positive: { kind: singular_matrix, message: "matrix singular at {info}" }
```

**Array method (spec/array.yml):**

```yaml
methods:
  solve:
    operation: gesv
    array_method_pattern: chained
    preconditions:
      - type: is_matrix
        array: self
    params:
      - name: rhs
        kind: array
    result:
      kind: new_array
      dtype_from: self
```

**Derivation outcomes:**
- VARIANT: Benchmark configuration derives from `pattern: solve` metadata, `supported = true` (all variants supported), `needs_output_scalar_wrapper = true` if output_scalar pattern is present, error semantics supplied by `info_meanings`.
- METHOD: `blas_op` maps dtype to `dgesv`, `result_facts` = `new_array`, `call_pattern` from binding.
- PROTOCOL: Not needed for `gesv` (query shape: pure computation), but protocol-attached operations flow through the same enrichment path.

---

## Stage 3: Availability

Availability is computed per (backend, language, binding, platform) tuple.

### 3.1 Backend Availability

From `backends/openblas.yml`:

```yaml
backend:
  name: openblas
  extends: base_cblas
  libraries:
    blas:
      availability: available
```

`dot` is standard CBLAS, so it's available on OpenBLAS.

### 3.2 Manifest Entry

```python
manifest.variants['sdot'] = {
    'status': 'available',
    'c_name': 'cblas_sdot'
}
manifest.variants['ddot'] = {
    'status': 'available',
    'c_name': 'cblas_ddot'
}
manifest.methods['dot'] = {
    'status': 'available',
    'underlying': ['sdot', 'ddot']
}
```

### 3.3 Unavailable Operations

For comparison, if a backend lacked `dot`:

```python
manifest.variants['sdot'] = {
    'status': 'unavailable',
    'reason': 'backend does not provide dot'
}
```

The language's `unavailable_policy` determines what happens:
- `omit`: Don't generate the function
- `stub`: Generate a function that raises an error at runtime

---

## Stage 5: Rendering

Templates receive facts and render language-specific code.

### 4.1 Template Selection

Since `protocol.shape == 'query'`, templates select the query rendering path:

```jinja2
{% if protocol.shape == 'query' %}
    {{ render_query(op) }}
{% elif protocol.shape == 'global_state' %}
    {{ render_global_mutation(op, protocol) }}
{% elif protocol.shape == 'raii_type' %}
    {{ render_raii_wrapper(op, protocol) }}
...
{% endif %}
```

### 4.2 Rust FFI Layer

Template: `languages/rust/blas.rs.j2`

```rust
#[link(name = "openblas")]
extern "C" {
    /// Compute dot product of two vectors: result = x * y
    pub fn cblas_sdot(
        n: c_int,
        x: *const c_float,
        incx: c_int,
        y: *const c_float,
        incy: c_int,
    ) -> c_float;

    /// Compute dot product of two vectors: result = x * y
    pub fn cblas_ddot(
        n: c_int,
        x: *const c_double,
        incx: c_int,
        y: *const c_double,
        incy: c_int,
    ) -> c_double;
}
```

Generated by iterating over available variants:

```jinja2
{% for variant in op.variants.values() if variant.available %}
    pub fn {{ variant.c_name }}(
        {% for param_name, param in variant.params.items() %}
        {{ param_name }}: {{ config.types[param.type].ffi }},
        {% endfor %}
    ){% if variant.return_type != 'void' %} -> {{ config.types[variant.return_type].ffi }}{% endif %};
{% endfor %}
```

### 4.3 Rust Safe Wrappers

For query protocols, generate simple wrapper functions:

```rust
pub fn sdot(x: &[f32], y: &[f32]) -> f32 {
    let n = x.len().min(y.len());
    unsafe {
        cblas_sdot(n as c_int, x.as_ptr(), 1, y.as_ptr(), 1)
    }
}

pub fn ddot(x: &[f64], y: &[f64]) -> f64 {
    let n = x.len().min(y.len());
    unsafe {
        cblas_ddot(n as c_int, x.as_ptr(), 1, y.as_ptr(), 1)
    }
}
```

### 4.4 Rust Generic Dispatcher

The `generic_dispatch` call style generates a trait-based dispatcher:

```rust
pub trait BlasScalar: Copy {
    fn dot(x: &[Self], y: &[Self]) -> Self;
}

impl BlasScalar for f32 {
    fn dot(x: &[Self], y: &[Self]) -> Self { sdot(x, y) }
}

impl BlasScalar for f64 {
    fn dot(x: &[Self], y: &[Self]) -> Self { ddot(x, y) }
}

pub fn dot<T: BlasScalar>(x: &[T], y: &[T]) -> T {
    T::dot(x, y)
}
```

### 4.5 Rust Array Layer

Facts render to Array methods:

```rust
impl<T: BlasScalar> Array<T> {
    /// Compute dot product of two vectors
    pub fn dot(&self, other: &Array<T>) -> T {
        // Precondition: lengths_equal
        assert_eq!(self.len(), other.len(), "Array lengths must match");
        // Precondition: dtypes_equal - enforced by type system

        // Call dispatcher (generic_dispatch style)
        blas::dot(self.data(), other.data())
    }
}
```

**Substrate applied:**
- Error handling: `assert_eq!` (panic for preconditions)
- Generic `<T>` enforces dtype equality at compile time
- Dispatch is compile-time via trait monomorphization

### 4.6 Python Output

Same facts, different substrate:

```python
def dot(self, other: 'Array') -> float:
    """Compute dot product of two vectors"""
    # Precondition: lengths_equal
    if len(self) != len(other):
        raise ValueError("Array lengths must match")
    # Precondition: dtypes_equal
    if self._dtype != other._dtype:
        raise TypeError("Array dtypes must match")

    # Dtype dispatch (wrapped call style)
    if self._dtype == 'float32':
        return _blas.sdot(self._data, other._data)
    else:
        return _blas.ddot(self._data, other._data)
```

**Substrate applied:**
- Error handling: `raise ValueError(...)` (exceptions)
- Dtype dispatch at runtime in Array layer

### 4.7 Test Generation

Fixtures render to test assertions:

```rust
#[test]
fn test_dot() {
    let x = vec![1.0f32, 2.0, 3.0];
    let y = vec![4.0f32, 5.0, 6.0];
    let result = blas::dot(&x, &y);
    assert!((result - 32.0).abs() < 1e-6);
}
```

```python
def test_dot():
    x = np.array([1.0, 2.0, 3.0], dtype=np.float32)
    y = np.array([4.0, 5.0, 6.0], dtype=np.float32)
    result = dot(x, y)
    assert abs(result - 32.0) < 1e-6
```

---

## The Complete Data Flow

```
annotations/cblas_level1.yml          spec/array.yml
         |                                   |
         v                                   v
    [LOADING]                           [LOADING]
         |                                   |
         +-----------> [ENRICHMENT] <--------+
                            |
                            v
                   facts['dot'] = MethodFacts(
                       preconditions=[...],
                       blas_op={f32: <variant>, f64: <variant>},  # variant dicts
                       result={kind: scalar},
                       call={style: generic_dispatch},
                       protocol={shape: query}
                   )
                            |
                            v
                     [AVAILABILITY]
                            |
                            v
                   manifest.methods['dot'] = available
                            |
                            v
                      [RENDERING]
                            |
         +------------------+------------------+
         v                  v                  v
     Rust FFI          Python FFI          Zig FFI
         |                  |                  |
         v                  v                  v
   Rust Wrappers      Python Wrappers    Zig Wrappers
         |                  |                  |
         v                  v                  v
   Array<T>::dot()    Array.dot()        Array.dot()
         |                  |                  |
         v                  v                  v
    test_dot()         test_dot()         test_dot()
```

---

## Protocol Shapes and Template Dispatch

The protocol shape (computed during enrichment) determines code structure:

| Shape | Handle Pattern | Generated Code Structure |
|-------|----------------|-------------------------|
| `QUERY` | No handles, pure read | Direct function, no wrapper |
| `GLOBAL_STATE` | No handles, mutates global | Direct function, marked unsafe |
| `RAII_TYPE` | Create/Use/Consume | Struct with Drop |
| `INTERNAL_WORKSPACE` | Hidden allocation | Function with internal buffer |
| `SESSION_WITH_CHILDREN` | Nested handles | Struct with child-creating methods |

For `dot`, `shape = QUERY` means no struct, no Drop, just functions.

---

## Contrast: Plan-Execute Protocol (FFTW)

To show how protocol shape changes code generation, here's how a plan-execute protocol differs:

**Annotation:**

```yaml
protocol:
  name: plan_execute
  handles:
    - name: Plan
      c_type: fftw_plan
      lifetime_backend: heap  # Must be freed
      visibility: public

  phases:
    - name: create
      type: Create
      handles: [Plan]
      may_fail: true
      failure_mode: null_handle

    - name: execute
      type: Use
      handles: [Plan]
      multiplicity: many

    - name: destroy
      type: Consume
      handles: [Plan]
```

**Protocol classification:**
- Public handle with Create and Consume: `shape = RAII_TYPE`
- Phase types: Create, Use (repeatable), Consume

**Generated Rust (RAII pattern):**

```rust
pub struct FftPlan {
    handle: fftw_plan,
}

impl FftPlan {
    pub fn new(n: usize) -> Result<Self, Error> {
        let h = unsafe { fftw_plan_dft_1d(n, ...) };
        if h.is_null() { return Err(Error::CreationFailed); }
        Ok(Self { handle: h })
    }

    pub fn execute(&self, input: &[Complex], output: &mut [Complex]) {
        // Use phase - can be called many times
        unsafe { fftw_execute_dft(self.handle, ...) }
    }
}

impl Drop for FftPlan {
    fn drop(&mut self) {
        // Consume phase - handle cleanup
        unsafe { fftw_destroy_plan(self.handle); }
    }
}
```

**Generated Python (with destroyed flag):**

```python
class FftPlan:
    def __init__(self, n):
        self._handle = fftw_plan_dft_1d(n, ...)
        if self._handle is None:
            raise RuntimeError("Plan creation failed")
        self._destroyed = False

    def execute(self, input, output):
        if self._destroyed:
            raise RuntimeError("Plan already destroyed")
        fftw_execute_dft(self._handle, input, output)

    def close(self):
        if not self._destroyed:
            fftw_destroy_plan(self._handle)
            self._destroyed = True

    def __del__(self):
        self.close()
```

The protocol algebra ensures both generate valid lifecycle management despite different language idioms.

---

## Adding a New Operation: Checklist

1. **Add BLAS annotation** to `annotations/cblas_level*.yml`:
   - Set primitives: `category`, `pattern`, `dtype`, `return_type`
   - Define `params` with `role` for each parameter
   - Protocol is implicit for BLAS (query = pure read)

2. **Add Array method** to `spec/array.yml`:
   - Set `implements: [blas.op_name]`
   - Define `preconditions` (lengths_equal, dtypes_equal, etc.)
   - Define `params` and `result`

3. **Enrichment handles the rest:**
   - Parameter grouping (mechanical)
   - Facts computation (mechanical)
   - Call pattern from binding config (mechanical)

4. **Templates iterate over facts:**
   - No template changes needed if operation fits existing patterns
   - Protocol shape selects appropriate template branch

5. **Verify:**
   ```bash
   make rust python go
   make test-rust test-python test-go
   ```

---

## Cross-References

- **Entity model:** See `entities.md` for the 10 entities
- **Facts system:** See `facts.md` for fact types and rendering
- **Pipeline stages:** See `pipeline.md` for stage details
- **Protocol algebra:** See `protocol-algebra.md` for phase types and protocol shapes
