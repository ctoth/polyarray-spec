# Module and Provider Composition

**Status:** Normative
**Version:** 0.9-candidate

This document defines how **library modules and providers** compose to form a complete array library.

**Naming note:** This document describes source organization and provider selection (Modules → Providers → NativeLibraries). For the runtime code structure (FFI → Wrapper → Array layers), see `composition.md`.

---

## Motivation

An array library needs operations from multiple sources:

| Need | Provider Options |
|------|------------------|
| Basic linear algebra | OpenBLAS, MKL, BLIS, Accelerate |
| Advanced linear algebra | LAPACK, MKL, OpenBLAS |
| Fast math (sin, cos, exp) | SLEEF, libmvec, compiler builtins |
| FFT | FFTW, MKL FFT, cuFFT |
| Random numbers | PCG, xoshiro, hardware RNG |

Each provider has different:
- Availability (platform, NativeLibrary)
- Performance characteristics
- API conventions
- Licensing

The Array layer shouldn't know or care which provider covers an operation.

---

## Core Concepts

### Module

A **Module** is a coherent set of operations with a unified interface.

```yaml
module:
  name: blas                    # Module identifier
  description: "Basic linear algebra operations"
  operations:
    - dot
    - gemm
    - gemv
    # ...
```

Modules define *what* operations are available, not *how* they're implemented.

### Provider

A **Provider** is an implementation unit that maps a Module to a NativeLibrary. Providers declare which modules they cover and reference NativeLibraries that contain the actual implementations.

```yaml
provider:
  name: openblas-linalg
  modules: [blas, lapack]       # Modules this provider covers
  native_deps:
    - library: openblas         # NativeLibrary reference
      purpose: "BLAS and LAPACK implementations"
  availability:
    blas: available             # Module-level shorthand
    lapack:
      coverage: full
      missing: [gesvdx]         # Expert routine not in all OpenBLAS versions
```

### Binding

A **Binding** maps module operations to provider implementations.

```yaml
binding:
  module: blas
  provider: openblas
  operations:
    dot:
      variants: [sdot, ddot, cdotu, zdotu]
      callable_pattern: "cblas_{variant}"
```

---

## Entity Status

Module is a **configuration entity** - it organizes operations but is not part of the core entity model defined in `entities.md`. Provider and NativeLibrary are **core entities** as of the Provider Takeover refactoring.

| Concept | Role | Relationship to Core Entities |
|---------|------|------------------------------|
| Module | Groups operations by domain | References Operation (by name) |
| Provider | Implementation unit mapping modules to NativeLibraries | Core entity with availability declarations |
| NativeLibrary | Physical native library artifact | Core entity with interfaces and integer_model |
| Binding | Maps operations to callables | Connects Module operations to Variant implementations |

**Why is Module not a core entity?** Modules describe *organization*, not *computation*. The core entities (Operation, Variant, Provider, NativeLibrary, etc.) define what operations exist and how they're implemented. Modules define how operations are grouped for documentation and configuration.

---

## Field Catalog

### Module Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Y | Unique module identifier |
| `description` | string | | Human-readable description |
| `operations` | list[string] | Y | Operation names (must exist in annotations) |
| `resolution.primary` | string | | Primary provider name |
| `resolution.fallbacks` | list[string] | | Fallback provider chain |
| `allow_missing` | bool | | If true, stub missing operations (default: false) |
| `extends` | string | | Parent module to inherit from |
| `categories` | dict | | Operation groupings for documentation |
| `version` | string | | API version for documentation |

### Provider Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Y | Unique provider identifier |
| `modules` | list[string] | Y | Modules this provider covers |
| `native_deps` | list[NativeDep] | Y | NativeLibrary dependencies |
| `native_deps[].library` | string | Y | NativeLibrary name |
| `native_deps[].purpose` | string | | Human-readable purpose |
| `availability` | dict | Y | Operation/dtype availability declarations |
| `availability.{module}` | string \| dict | | Module-level ("available") or per-operation map |
| `depends_on` | list[Dependency] | | Dependencies on other providers (see Provider Dependencies section) |

### Binding Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `module` | string | Y | Module being bound |
| `provider` | string | Y | Provider implementing it |
| `operations` | dict | Y | Per-operation binding details |
| `operations.{name}.variants` | list[string] | | Variant names |
| `operations.{name}.callable_pattern` | string | | Pattern for FFI callable name |

---

## Validation Rules

A module specification is well-formed if:

1. **Operation existence**: All `module.operations` entries must reference operations defined in annotations
2. **Provider validity**: `resolution.primary` and all `resolution.fallbacks` must reference defined providers
3. **No fallback cycles**: The fallback chain must be acyclic (A -> B -> A is invalid)
4. **Coverage consistency**: If `provider.modules.X.coverage = full`, then `missing` must be empty
5. **Missing subset**: `provider.modules.X.missing` must be a subset of the module's operations
6. **Extension validity**: If `module.extends` is set, the parent module must exist
7. **Binding completeness**: A binding must cover all operations in the module (or module must have `allow_missing: true`)
8. **Dependency satisfaction**: All provider dependencies must be satisfiable (see Provider Dependencies section)
9. **No dependency cycles**: The provider dependency graph must be acyclic

---

## Composition Model

### Direct Module Calls

The Array layer calls modules directly. No central dispatcher.

```python
# Generated Array class (conceptual)
class Array:
    def dot(self, other: Array) -> Scalar:
        # Direct call to blas module
        return _blas.dot(self._data, other._data)

    def sin(self) -> Array:
        # Direct call to math module
        return _math.sin(self._data)

    def fft(self) -> Array:
        # Direct call to fft module
        return _fft.fft_1d(self._data)
```

**Why direct calls:**
- No runtime dispatch overhead
- Clear dependency graph
- Each module can have different error handling
- Easier to test in isolation

### Module Resolution

At generation time, the generator resolves which provider covers each module.

```
┌─────────────────────────────────────────────────────────────────┐
│                     GENERATION TIME                              │
│                                                                  │
│  Target: (providers=[openblas-linalg], language=rust,           │
│           platform=native)                                       │
│                                                                  │
│  Module Resolution:                                              │
│    blas   → openblas-linalg (full coverage) → openblas lib      │
│    lapack → openblas-linalg (full coverage) → openblas lib      │
│    math   → sleef-math (primary) → zig_math (fallback)          │
│    fft    → fftw-provider (if available) → builtin (fallback)   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     GENERATED CODE                               │
│                                                                  │
│  mod _blas { /* OpenBLAS bindings */ }                          │
│  mod _math { /* SLEEF bindings */ }                             │
│  mod _fft  { /* FFTW bindings */ }                              │
│                                                                  │
│  impl Array {                                                    │
│      fn dot(&self, other: &Array) -> f64 { _blas::dot(...) }    │
│      fn sin(&self) -> Array { _math::sin(...) }                 │
│      fn fft(&self) -> Array { _fft::fft_1d(...) }               │
│  }                                                               │
└─────────────────────────────────────────────────────────────────┘
```

---

## Fallback Chains

When a primary provider is unavailable, fall back to alternatives.

### Specification

```yaml
# spec/modules/math.yml
module:
  name: math

  resolution:
    primary: sleef-math
    fallbacks:
      - zig_math           # Zig's std.math, via C ABI
      - cstdlib            # libc math functions
      - builtin            # Language builtins (slow but always available)
```

### Resolution Algorithm

```python
def resolve_provider(module: Module, target: Target) -> Provider:
    """Find best available provider for module."""
    candidates = [module.primary] + module.fallbacks

    for candidate in candidates:
        provider = get_provider(candidate)

        # Check provider covers this module
        if module.name not in provider.modules:
            continue

        # Check all required NativeLibraries are available on target platform
        native_libs_available = True
        for dep in provider.native_deps:
            native_lib = get_native_library(dep.library)
            if not native_lib.available_for(target.platform):
                native_libs_available = False
                break

        if not native_libs_available:
            continue  # Skip provider - NativeLibrary artifacts missing

        # Check operation coverage
        coverage = provider.coverage_for(module)
        if coverage in ("full", "partial"):
            return provider

    raise NoProviderError(f"No provider for {module.name} on {target}")
```

### Resolution Guarantees

- **Determinism**: Same (module, target) always resolves to same provider
- **Fail-fast**: NoProviderError raised at generation time, not runtime
- **Partial coverage propagates**: If resolved provider has partial coverage, downstream code generation handles stubs
- **NativeLibrary gating**: Providers are skipped when their required NativeLibrary artifacts are missing on the target platform

### Error Conditions

| Condition | Error | Recovery |
|-----------|-------|----------|
| No provider available | `NoProviderError` | Check target constraints, add fallback |
| NativeLibrary missing on platform | Skipped silently | Next fallback tried; if all fail, `NoProviderError` |
| Missing required operation | `MissingOperationError` | Set `allow_missing: true` or add provider |
| Fallback cycle detected | `CyclicFallbackError` | Fix fallback chain |

### Partial Coverage

When provider has partial coverage, generate stubs for missing operations:

```python
def resolve_operations(module: Module, provider: Provider) -> dict:
    """Map each operation to its implementation."""
    result = {}
    for op in module.operations:
        if op in provider.operations:
            result[op] = provider.binding_for(op)
        elif module.allow_missing:
            result[op] = Stub(f"{op} not available with {provider.name}")
        else:
            raise MissingOperationError(f"{provider.name} lacks {op}")
    return result
```

---

## Provider Dependencies

Some providers require operations from other providers to implement their functionality. This is common for emulation and builtin providers.

### Motivation

A `builtin` provider implementing emulated `f16` operations needs a real `f32` implementation to delegate to:

```
f16.dot(x, y) = f32_to_f16(f32.dot(f16_to_f32(x), f16_to_f32(y)))
```

The builtin provider cannot implement `f16.dot` unless the primary provider covers `f32.dot`.

### Schema

Providers declare dependencies on other providers' operations:

```yaml
provider:
  name: builtin_f16
  type: builtin

  depends_on:
    - provider: primary
      operations: [dot, gemm, gemv, axpy]
      dtypes: [f32]

  modules:
    blas:
      coverage: partial
      operations: [dot, gemm, gemv, axpy]  # Only what f16 emulation needs
      dtypes: [f16]
```

### Dependency Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `depends_on` | list[Dependency] | | Dependencies on other providers |
| `depends_on[].provider` | string | Y | Provider name (e.g., "primary", "openblas") |
| `depends_on[].operations` | list[string] | Y | Required operations |
| `depends_on[].dtypes` | list[string] | Y | Required dtypes for those operations |
| `depends_on[].optional` | bool | | If true, gracefully degrade when unavailable |

### Validation Rules

Provider dependencies must be validated at generation time:

1. **Dependency resolution**: All `depends_on[].provider` references must resolve to actual providers
2. **Operation availability**: For each dependency, the target provider must implement the specified operations
3. **Dtype availability**: The target provider must support the specified dtypes for those operations
4. **No cycles**: Dependency graph must be acyclic (A depends on B depends on A is invalid)
5. **Failure propagation**: If a required dependency is unavailable, the dependent provider becomes unavailable

### Resolution Algorithm

```python
def validate_provider_dependencies(provider: Provider, target: Target) -> bool:
    """Check if provider's dependencies are satisfied."""
    for dep in provider.depends_on:
        # Resolve the dependency provider
        dep_provider = resolve_provider_name(dep.provider, target)
        if not dep_provider:
            if dep.optional:
                continue  # Graceful degradation
            return False  # Required dependency unavailable

        # Check operation availability
        for op in dep.operations:
            for dtype in dep.dtypes:
                if not dep_provider.supports(op, dtype):
                    if dep.optional:
                        continue
                    return False

    return True
```

### Example: f16 Emulation

```yaml
# providers/builtin.yml
provider:
  name: builtin
  description: "Language-native implementations and emulation"

  depends_on:
    - provider: primary
      operations: [dot, gemm, gemv, axpy, scal, copy]
      dtypes: [f32]
      reason: "f16 emulation delegates to f32 implementations"

  modules:
    blas:
      coverage: partial
      operations: [dot, gemm, gemv, axpy, scal, copy]
      dtypes: [f16]  # Only provides emulated f16
```

**Generated delegation pattern:**

```rust
// Generated: src/modules/blas_builtin.rs
pub mod blas_builtin {
    use super::blas_openblas;  // Primary provider

    pub fn dot_f16(x: &[f16], y: &[f16]) -> f16 {
        // Convert to f32
        let x_f32: Vec<f32> = x.iter().map(|v| v.to_f32()).collect();
        let y_f32: Vec<f32> = y.iter().map(|v| v.to_f32()).collect();

        // Delegate to primary provider's f32 implementation
        let result_f32 = blas_openblas::dot_f32(&x_f32, &y_f32);

        // Convert back to f16
        f16::from_f32(result_f32)
    }
}
```

### Example: Math Functions with SIMD Fallback

```yaml
# providers/sleef.yml
provider:
  name: sleef

  depends_on:
    - provider: cstdlib
      operations: [sin, cos, exp, log]
      dtypes: [f64]
      optional: true
      reason: "Fallback for unsupported SIMD widths"

  modules:
    math:
      coverage: full
      operations: [sin, cos, exp, log]
      dtypes: [f32, f64, f32x4, f32x8]
```

**Usage:** If SLEEF doesn't support a specific SIMD width (e.g., `f32x16` on AVX-512), fall back to scalar `cstdlib` calls.

### Dependency Types

| Dependency Pattern | Example | Use Case |
|-------------------|---------|----------|
| **Emulation delegation** | `f16` → `f32` | Emulated types delegate to real implementations |
| **Partial implementation** | Custom BLAS → OpenBLAS | Custom provider implements some operations, delegates rest |
| **SIMD fallback** | SLEEF → cstdlib | SIMD provider falls back to scalar for unsupported widths |
| **Specialized acceleration** | cuBLAS → OpenBLAS | GPU provider falls back to CPU for small matrices |

### Error Messages

When a dependency is not satisfied:

```
Error: Provider 'builtin_f16' requires operation 'dot' for dtype 'f32' from provider 'primary' (resolved to 'openblas'), but openblas does not support f32.dot.

Resolution:
  1. Use a different primary provider that covers f32.dot
  2. Mark dependency as optional: depends_on[0].optional = true
  3. Remove f16.dot from builtin provider's coverage
```

### Implementation Notes

1. **Generation-time validation**: Dependencies are validated during code generation, not runtime
2. **Explicit delegation**: The generator produces explicit delegation code (no runtime dispatch)
3. **Cross-module dependencies**: Dependencies can span modules (e.g., builtin BLAS depending on primary LAPACK)
4. **Selective emulation**: A builtin provider can choose which operations to emulate based on what the primary provides

---

## Module Contract

Modules and Array layer agree on a contract:

### Module Promises

```yaml
module_contract:
  # Module promises to Array layer:
  accepts:
    - pointer: "Raw data pointer"
    - shape: "Array dimensions"
    - strides: "Memory strides (optional, assumes contiguous if omitted)"
    - dtype: "Data type tag"

  returns:
    - scalar: "For reductions"
    - pointer: "For in-place or new allocation"
    - error: "Backend-specific error info"

  guarantees:
    - "Handle dtype dispatch internally"
    - "Never access beyond bounds"
    - "Document aliasing requirements"
```

### Array Promises

```yaml
array_contract:
  # Array promises to module:
  provides:
    - "Valid, aligned data pointer"
    - "Accurate shape and strides"
    - "Sufficient output buffer (when applicable)"

  handles:
    - "Memory allocation for outputs"
    - "Lifetime management of returned views"
    - "Error translation to user-facing exceptions"
```

---

## Module Interface

Each generated module exports a standard interface.

### Rust

```rust
// Generated: src/modules/blas.rs
pub mod blas {
    use crate::ffi::openblas::*;
    use crate::types::{Array, Scalar, DType};

    /// Dot product of two vectors.
    pub fn dot<T: BlasFloat>(x: &[T], y: &[T]) -> T {
        assert_eq!(x.len(), y.len());
        unsafe {
            match T::DTYPE {
                DType::F32 => cblas_sdot(x.len() as i32, x.as_ptr(), 1, y.as_ptr(), 1),
                DType::F64 => cblas_ddot(x.len() as i32, x.as_ptr(), 1, y.as_ptr(), 1),
                // ...
            }
        }
    }

    /// General matrix-matrix multiply.
    pub fn gemm<T: BlasFloat>(
        a: &Array<T>, b: &Array<T>, c: &mut Array<T>,
        alpha: T, beta: T
    ) -> Result<(), BlasError> {
        // ...
    }
}
```

### Python

```python
# Generated: polyarray/modules/blas.py
from polyarray._ffi import openblas as _lib
from polyarray.types import Array, DType

def dot(x: Array, y: Array) -> float:
    """Dot product of two vectors."""
    if x.shape != y.shape:
        raise ValueError(f"Shape mismatch: {x.shape} vs {y.shape}")

    if x.dtype == DType.F32:
        return _lib.cblas_sdot(x.size, x.data, 1, y.data, 1)
    elif x.dtype == DType.F64:
        return _lib.cblas_ddot(x.size, x.data, 1, y.data, 1)
    # ...
```

---

## Multi-Provider Operations

Some operations can use different providers for different dtypes or sizes.

### Example: Math Functions

```yaml
module:
  name: math

  operations:
    sin:
      providers:
        f32x4: sleef      # SIMD optimized
        f32x8: sleef      # AVX optimized
        f32: cstdlib      # Scalar fallback
        f64: cstdlib      # Scalar fallback
```

### Example: Matrix Multiply

```yaml
module:
  name: blas

  operations:
    gemm:
      providers:
        small: builtin    # n < 32: simple loops
        medium: openblas  # 32 ≤ n < 1000: CPU BLAS
        large: cublas     # n ≥ 1000: GPU (if available)
```

**Note:** Size-based dispatch is a runtime concern, not generation-time. The generator produces code that can dispatch; the dispatch logic itself is in the generated wrapper.

---

## Extension Modules

Users can add custom modules that integrate with the Array layer.

### Specification

```yaml
# user-defined: modules/custom_math.yml
module:
  name: custom_math
  extends: math           # Inherit base operations

  operations:
    fast_sigmoid:         # Custom operation
      signature: "(x: Array) -> Array"
      implementation: custom  # User provides impl
```

### Integration

```python
# Generated Array class includes extension
class Array:
    def fast_sigmoid(self) -> Array:
        return _custom_math.fast_sigmoid(self._data)
```

### Non-BLAS Domains

Modules for domains outside BLAS/LAPACK (FFT, RNG, image processing) can use the same abstractions:

```yaml
# Example: FFT module
module:
  name: fft
  description: "Fast Fourier Transform"
  operations:
    - fft_1d
    - fft_2d
    - ifft_1d
  resolution:
    primary: fftw
    fallbacks: [mkl_fft, builtin]
```

**Integration approaches:**

| Approach | When to Use | Annotation Style |
|----------|-------------|------------------|
| **Full annotation** | Operations fit BLAS patterns (level, pattern, variants) | Standard `annotations/<domain>.yml` |
| **Custom module** | Operations don't fit BLAS patterns | `generation_mode: custom` with custom templates |
| **Hybrid** | Some operations fit, some don't | Mix standard and custom |

For operations that don't fit BLAS patterns (no `level`, different parameter roles), use `generation_mode: custom` and provide domain-specific templates in `languages/<lang>/<module>_*.j2`.

---

## Module Metadata

Each module carries metadata for documentation and tooling.

```yaml
module:
  name: blas
  version: "3.0"                   # API version
  description: "Basic Linear Algebra Subprograms"

  categories:
    level1:
      description: "Vector operations"
      operations: [dot, nrm2, asum, axpy, scal, copy, swap]
    level2:
      description: "Matrix-vector operations"
      operations: [gemv, trmv, trsv, ger, syr]
    level3:
      description: "Matrix-matrix operations"
      operations: [gemm, trmm, trsm, syrk, syr2k]

  references:
    - url: "https://www.netlib.org/blas/"
      description: "BLAS specification"
```

---

## Generated Module Map

The generator produces a module map for introspection:

```python
# Generated: polyarray/_modules.py
MODULE_MAP = {
    "blas": {
        "provider": "openblas",
        "operations": ["dot", "gemm", "gemv", ...],
        "version": "3.0",
    },
    "lapack": {
        "provider": "openblas",
        "operations": ["gesv", "getrf", "potrf", ...],
        "version": "3.12",
    },
    "math": {
        "provider": "sleef",
        "operations": ["sin", "cos", "exp", ...],
        "fallback_provider": "cstdlib",
    },
}

def get_provider(module: str) -> str:
    """Return provider name for module."""
    return MODULE_MAP[module]["provider"]
```

---

## Cross-References

- `entities.md` - Operation, Variant, Provider, NativeLibrary entities
- `composition.md` - FFI/Wrapper/Array layer model
- `substrates.md` - Language-specific module patterns
- `protocol-algebra.md` - Stateful module protocols (FFTW)
- `packaging.md` - Provider and NativeLibrary schema definitions
