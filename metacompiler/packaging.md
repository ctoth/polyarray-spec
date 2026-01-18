# Packaging Architecture

**Status:** Draft
**Version:** 0.3

This document specifies the packaging model for polyarray: entities, rules, and constraints. For template mechanics and CLI integration, see `packaging-implementation.md`.

---

## Overview

Polyarray is a **numpy replacement**, not a wrapper. We own the entire stack from Array type down to FFI bindings. External dependencies are limited to native compute libraries (OpenBLAS, FFTW, SLEEF).

```
ΓöîΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÉ
Γöé  Language API                               Γöé  ΓåÉ Generated (Python, Rust, JS, ...)
Γöé  (import polyarray; arr.dot(other))         Γöé
Γö£ΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöñ
Γöé  Array Layer                                Γöé  ΓåÉ Our code (core module)
Γöé  (Array type, methods, broadcasting)        Γöé
Γö£ΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöñ
Γöé  Ufunc Engine                               Γöé  ΓåÉ Our code + optional SLEEF
Γöé  (sin, cos, exp, vectorized dispatch)       Γöé
Γö£ΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöñ
Γöé  Linalg/FFT Wrappers                        Γöé  ΓåÉ Generated (wrapper layer)
Γöé  (dot, gemm, solve, fft - safe wrappers)    Γöé
Γö£ΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöñ
Γöé  FFI Layer                                  Γöé  ΓåÉ Generated (ffi layer)
Γöé  (raw cblas_sdot, fftw_plan_dft, etc.)      Γöé
Γö£ΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöñ
Γöé  Native Compute Libraries                   Γöé  ΓåÉ External deps
Γöé  (OpenBLAS, FFTW, SLEEF, libm)              Γöé
ΓööΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÿ
```

---

## Entity Model

Four entities define the packaging model:

| Entity | What It Is | Key Relationships |
|--------|-----------|-------------------|
| **Module** | Functional area of the API | Has operations, has default provider |
| **Provider** | Implementation of a module | Belongs to one module, requires native libraries |
| **NativeLibrary** | External library metadata | Per-platform install info, declares interfaces |
| **BuildProfile** | Build configuration | (Binding ├ù PackageManager), enforces constraints |

```
ΓöîΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÉ
Γöé   Module    Γöé  ΓåÉ Functional area (core, ufuncs, linalg, fft)
Γöé             Γöé     default_provider: which provider when none selected
ΓööΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓö¼ΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÿ
       Γöé implemented_by (1:many)
       Γû╝
ΓöîΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÉ
Γöé  Provider   Γöé  ΓåÉ Specific implementation (openblas, sleef, pure-ufuncs)
Γöé             Γöé     license_tier: determines bundling/default eligibility
ΓööΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓö¼ΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÿ
       Γöé requires (0:many)
       Γû╝
ΓöîΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÉ
ΓöéNativeLibraryΓöé  ΓåÉ External library (per-platform availability)
ΓööΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÿ

ΓöîΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÉ
ΓöéBuildProfile Γöé  ΓåÉ (Binding ├ù PackageManager)
Γöé             Γöé     constraints: platform, allowed modules/providers
Γöé             Γöé     bundling_policy: system | bundled | static
ΓööΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÇΓöÿ
```

### No Feature Entity

Users select **Providers** directly, not abstract "features". This is simpler:
- Mutual exclusion is natural: one provider per module
- No indirection layer to confuse implementers
- Presets (named provider sets) handle "give me everything" use cases

---

## Module

A **Module** is a functional area of the Array API.

```yaml
# Schema
module:
  name: string                    # Unique identifier
  description: string             # Human-readable description
  type: source | ffi_wrapper      # We implement vs we wrap
  operations: [string]            # Operations in this module
  always_included: bool           # Present in every package
  default_provider: string | null # Provider when none explicitly selected
```

### Defined Modules

```yaml
core:
  name: core
  description: "Array memory, indexing, slicing, broadcasting, views"
  type: source
  operations: []
  always_included: true
  default_provider: null  # No provider needed, we implement directly

ufuncs:
  name: ufuncs
  description: "Element-wise math functions (sin, cos, exp, etc.)"
  type: source
  operations: [sin, cos, tan, exp, log, sqrt, ...]
  always_included: true
  default_provider: pure-ufuncs  # Scalar fallback always available

linalg:
  name: linalg
  description: "Linear algebra (BLAS/LAPACK)"
  type: ffi_wrapper
  operations: [dot, gemm, gesv, gesvd, ...]
  always_included: false
  default_provider: openblas  # Most portable high-performance option

fft:
  name: fft
  description: "Fast Fourier Transform"
  type: ffi_wrapper
  operations: [fft, ifft, rfft, irfft, ...]
  always_included: false
  default_provider: pocketfft  # Pure implementation, no native deps

random:
  name: random
  description: "Random number generation"
  type: source
  operations: [random, randint, normal, ...]
  always_included: false
  default_provider: pcg  # Only provider, no external deps

sparse:
  name: sparse
  description: "Sparse matrix operations"
  type: ffi_wrapper
  operations: [csr_matrix, sparse_dot, ...]
  always_included: false
  default_provider: null  # No default, must explicitly enable
```

---

## Provider

A **Provider** is a specific implementation of a module. Each module can have multiple providers with different performance, licensing, and platform characteristics.

```yaml
# Schema
provider:
  name: string              # Unique identifier
  module: string            # Module this implements
  type: native | pure       # Wraps native lib vs our implementation
  native_deps: [string]     # NativeLibrary names required (empty for pure)
  coverage: full | partial  # Implements all module operations?
  license: string           # SPDX identifier
  license_tier: 1 | 2 | 3   # See License Tiers below
  platforms: [string]       # Platforms where available (null = all)
  notes: string             # Additional info
```

### License Tiers

License tier determines bundling eligibility and default selection:

| Tier | Licenses | Bundling | Can Be Default | Notes |
|------|----------|----------|----------------|-------|
| 1 | MIT, BSD, Apache-2.0, BSL-1.0, ISC | Yes | Yes | Permissive, no restrictions |
| 2 | LGPL-2.1, LGPL-3.0 | Dynamic link only | Yes | Must preserve dynamic linking |
| 3 | GPL-2.0, GPL-3.0 | No | No | Viral, requires explicit opt-in |

**Rules:**
- Tier 1: May bundle statically, may be module default
- Tier 2: May link dynamically (system lib), may be module default, must document LGPL notice
- Tier 3: Never bundle, never default, user must explicitly select, document license implications

### Linalg Providers

```yaml
openblas:
  name: openblas
  module: linalg
  type: native
  native_deps: [openblas]
  coverage: full
  license: BSD-3-Clause
  license_tier: 1
  platforms: null  # All platforms
  notes: "Open-source BLAS/LAPACK. Good general-purpose performance."

mkl:
  name: mkl
  module: linalg
  type: native
  native_deps: [mkl]
  coverage: full
  license: ISSL
  license_tier: 1  # Intel Simplified Software License is permissive
  platforms: [linux-x86_64, darwin-x86_64, windows-x86_64]  # No ARM
  notes: "Intel MKL. Best on Intel CPUs."

blis:
  name: blis
  module: linalg
  type: native
  native_deps: [blis]
  coverage: partial  # BLAS only, no LAPACK
  license: BSD-3-Clause
  license_tier: 1
  platforms: null
  notes: "BLAS only. Pair with libflame for LAPACK."

accelerate:
  name: accelerate
  module: linalg
  type: native
  native_deps: [accelerate]
  coverage: full
  license: Apple-proprietary
  license_tier: 1  # Free to use on Apple platforms
  platforms: [darwin-x86_64, darwin-arm64]
  notes: "Apple Accelerate. macOS/iOS only."

netlib:
  name: netlib
  module: linalg
  type: native
  native_deps: [netlib-blas, netlib-lapack]
  coverage: full
  license: BSD-3-Clause
  license_tier: 1
  platforms: null
  notes: "Reference implementation. Unoptimized but correct."
```

### FFT Providers

```yaml
fftw:
  name: fftw
  module: fft
  type: native
  native_deps: [fftw]
  coverage: full
  license: GPL-2.0
  license_tier: 3  # GPL - never bundle, never default
  platforms: null
  notes: "Fastest FFT. GPL license requires explicit opt-in."

mkl-fft:
  name: mkl-fft
  module: fft
  type: native
  native_deps: [mkl]
  coverage: full
  license: ISSL
  license_tier: 1
  platforms: [linux-x86_64, darwin-x86_64, windows-x86_64]
  notes: "Intel MKL FFT."

pocketfft:
  name: pocketfft
  module: fft
  type: pure
  native_deps: []
  coverage: full
  license: BSD-3-Clause
  license_tier: 1
  platforms: null  # Works everywhere including WASM
  notes: "Pure implementation. No deps, good performance."
```

### Ufunc Providers

```yaml
sleef:
  name: sleef
  module: ufuncs
  type: native
  native_deps: [sleef]
  coverage: full
  license: BSL-1.0
  license_tier: 1
  platforms: null  # But not WASM (see BuildProfile constraints)
  notes: "SIMD vectorized math. Significant speedup."

mkl-vml:
  name: mkl-vml
  module: ufuncs
  type: native
  native_deps: [mkl]
  coverage: full
  license: ISSL
  license_tier: 1
  platforms: [linux-x86_64, darwin-x86_64, windows-x86_64]
  notes: "Intel Vector Math Library."

pure-ufuncs:
  name: pure-ufuncs
  module: ufuncs
  type: pure
  native_deps: []
  coverage: full
  license: MIT
  license_tier: 1
  platforms: null  # Works everywhere
  notes: "Scalar libm. Always available as fallback."
```

### Other Providers

```yaml
pcg:
  name: pcg
  module: random
  type: pure
  native_deps: []
  coverage: full
  license: MIT
  license_tier: 1
  platforms: null
  notes: "PCG random generator. Fast, excellent statistics."

suitesparse:
  name: suitesparse
  module: sparse
  type: native
  native_deps: [suitesparse]
  coverage: full
  license: LGPL-2.1  # Core components
  license_tier: 2
  platforms: [linux-x86_64, linux-aarch64, darwin-x86_64, darwin-arm64]
  notes: "Sparse matrix suite. LGPL core, some components GPL."
```

### Partial Coverage Providers

When a provider has `coverage: partial`, it does not implement all operations in its module.

**Rule:** For operations not covered by the selected provider:
1. If another provider for that module is pure and has full coverage, fall back to it
2. Otherwise, the operation is unavailable and must be pruned from generation

**Example:** `blis` provides BLAS but not LAPACK.
- `dot`, `gemm`, `gemv` ΓåÆ available via blis
- `gesv`, `gesvd`, `potrf` ΓåÆ unavailable (LAPACK), unless paired with another provider

The resolution algorithm must track which operations each provider covers and compute effective availability.

---

## NativeLibrary

A **NativeLibrary** describes an external native library with per-platform availability.

```yaml
# Schema
native_library:
  name: string              # Unique identifier
  description: string
  homepage: string
  license: string           # SPDX

  # Interfaces this library provides (see entities.md for Interface definition)
  interfaces:
    - id: string            # Interface ID: "blas/cblas", "lapack/lapacke"
      headers: [string]     # Headers for this interface: ["cblas.h"]

  # Integer model for FFI correctness (critical for BLAS/LAPACK)
  integer_model: lp64 | ilp64 | detect
  #   lp64: 32-bit blasint (default for most BLAS builds)
  #   ilp64: 64-bit blasint (MKL with -DMKL_ILP64, OpenBLAS with INTERFACE64=1)
  #   detect: probe library at build time

  platforms:
    <platform_key>:         # linux-x86_64, darwin-arm64, windows-x86_64, etc.
      available: bool       # Is this platform supported at all?
      library: string       # Shared library filename
      headers: string       # Header to check for
      pkg_config: string    # pkg-config name (if available)

      # Package manager install commands (for error messages / docs)
      install_hint:
        apt: string
        yum: string
        pacman: string
        homebrew: string
        vcpkg: string
        conda: string
```

### Platform Keys

Standard platform keys follow `{os}-{arch}` convention:
- `linux-x86_64`, `linux-aarch64`
- `darwin-x86_64`, `darwin-arm64`
- `windows-x86_64`
- `wasm32` (special case, see BuildProfile constraints)

### Defined Native Libraries

```yaml
openblas:
  name: openblas
  description: "Optimized BLAS/LAPACK"
  homepage: https://www.openblas.net/
  license: BSD-3-Clause
  platforms:
    linux-x86_64:
      available: true
      library: libopenblas.so.0
      headers: cblas.h
      pkg_config: openblas
      install_hint:
        apt: libopenblas-dev
        yum: openblas-devel
        conda: openblas
    linux-aarch64:
      available: true
      library: libopenblas.so.0
      pkg_config: openblas
      install_hint:
        apt: libopenblas-dev
        conda: openblas
    darwin-x86_64:
      available: true
      library: libopenblas.dylib
      install_hint:
        homebrew: openblas
        conda: openblas
    darwin-arm64:
      available: true
      library: libopenblas.dylib
      install_hint:
        homebrew: openblas
        conda: openblas
    windows-x86_64:
      available: true
      library: libopenblas.dll
      install_hint:
        vcpkg: openblas
        conda: openblas
    wasm32:
      available: false

mkl:
  name: mkl
  description: "Intel Math Kernel Library"
  homepage: https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl.html
  license: ISSL
  platforms:
    linux-x86_64:
      available: true
      library: libmkl_rt.so
      pkg_config: mkl-dynamic-lp64-seq
      install_hint:
        apt: intel-mkl
        conda: mkl
    darwin-x86_64:
      available: true
      library: libmkl_rt.dylib
      install_hint:
        conda: mkl
    darwin-arm64:
      available: false  # MKL not available on Apple Silicon
    windows-x86_64:
      available: true
      library: mkl_rt.dll
      install_hint:
        conda: mkl
    wasm32:
      available: false

fftw:
  name: fftw
  description: "Fastest Fourier Transform in the West"
  homepage: https://www.fftw.org/
  license: GPL-2.0
  platforms:
    linux-x86_64:
      available: true
      library: libfftw3.so.3
      pkg_config: fftw3
      install_hint:
        apt: libfftw3-dev
        yum: fftw-devel
        conda: fftw
    linux-aarch64:
      available: true
      library: libfftw3.so.3
      install_hint:
        apt: libfftw3-dev
        conda: fftw
    darwin-x86_64:
      available: true
      library: libfftw3.dylib
      install_hint:
        homebrew: fftw
        conda: fftw
    darwin-arm64:
      available: true
      library: libfftw3.dylib
      install_hint:
        homebrew: fftw
        conda: fftw
    windows-x86_64:
      available: true
      library: libfftw3-3.dll
      install_hint:
        vcpkg: fftw3
        conda: fftw
    wasm32:
      available: false

sleef:
  name: sleef
  description: "SIMD Library for Evaluating Elementary Functions"
  homepage: https://sleef.org/
  license: BSL-1.0
  platforms:
    linux-x86_64:
      available: true
      library: libsleef.so
      install_hint:
        apt: libsleef-dev
        conda: sleef
    linux-aarch64:
      available: true
      library: libsleef.so
      install_hint:
        conda: sleef
    darwin-x86_64:
      available: true
      library: libsleef.dylib
      install_hint:
        homebrew: sleef
        conda: sleef
    darwin-arm64:
      available: true
      library: libsleef.dylib
      install_hint:
        homebrew: sleef
        conda: sleef
    windows-x86_64:
      available: true
      library: sleef.dll
      install_hint:
        vcpkg: sleef
        conda: sleef
    wasm32:
      available: false

suitesparse:
  name: suitesparse
  description: "Suite of sparse matrix algorithms"
  homepage: https://people.engr.tamu.edu/davis/suitesparse.html
  license: LGPL-2.1
  platforms:
    linux-x86_64:
      available: true
      library: libsuitesparseconfig.so
      install_hint:
        apt: libsuitesparse-dev
        conda: suitesparse
    linux-aarch64:
      available: true
      library: libsuitesparseconfig.so
      install_hint:
        apt: libsuitesparse-dev
        conda: suitesparse
    darwin-x86_64:
      available: true
      library: libsuitesparseconfig.dylib
      install_hint:
        homebrew: suite-sparse
        conda: suitesparse
    darwin-arm64:
      available: true
      library: libsuitesparseconfig.dylib
      install_hint:
        homebrew: suite-sparse
        conda: suitesparse
    windows-x86_64:
      available: false  # Complex to build on Windows
    wasm32:
      available: false
```

---

## BuildProfile

A **BuildProfile** defines how to build a package for a specific (Binding, PackageManager) combination. Critically, it also defines **constraints** that restrict which providers are allowed.

```yaml
# Schema
  build_profile:
    name: string              # Unique identifier
    binding: string           # Binding this applies to
    package_manager: string   # Target package manager

    # Bundling behavior
    bundling_policy: system | bundled | static
  #   system: expect native libs installed on system (dlopen/ctypes)
  #   bundled: ship native libs with package (maturin wheels)
  #   static: link statically (Rust *-src crates)

  # Constraints - what this profile allows
  constraints:
    # Platform restrictions
    platforms: [string] | null      # Allowed platforms (null = all)

    # Provider restrictions
    allow_native_providers: bool    # Can use providers with native_deps?
      allowed_modules: [string] | null  # Modules available (null = all)        
      max_license_tier: 1 | 2 | 3     # Highest license tier allowed

    # Defaults when user doesn't specify modules/providers
    default_modules: [string] | null
    default_providers: {module: provider} | null

    # Build tooling
    build_tool: string        # maturin, setuptools, cargo, wasm-pack, etc.     
    toolchain: {name: version_constraint, ...}

  # Manifest templates to generate
  manifests: [{template: string, output: string}, ...]
```

### Defined Build Profiles

```yaml
  pyo3-pip:
    name: pyo3-pip
    binding: pyo3
    package_manager: pip
    bundling_policy: bundled  # Maturin bundles libs into wheel
    default_modules: [core, ufuncs, linalg]
    constraints:
    platforms: null  # All native platforms
    allow_native_providers: true
    allowed_modules: null
    max_license_tier: 2  # No GPL in wheels (bundling issue)
  build_tool: maturin
  toolchain:
    rust: ">=1.70"
    python: ">=3.10"
    maturin: ">=1.0"

pyo3-conda:
  name: pyo3-conda
  binding: pyo3
  package_manager: conda
  bundling_policy: system  # Conda manages native deps separately
  constraints:
    platforms: null
    allow_native_providers: true
    allowed_modules: null
    max_license_tier: 3  # Conda can handle GPL (separate packages)
  build_tool: conda-build
  toolchain:
    rust: ">=1.70"
    python: ">=3.10"
    conda-build: ">=3.0"

ctypes-pip:
  name: ctypes-pip
  binding: ctypes
  package_manager: pip
  bundling_policy: system  # User installs native libs
  constraints:
    platforms: null
    allow_native_providers: true
    allowed_modules: null
    max_license_tier: 3  # Not bundling, so GPL OK
  build_tool: null  # Pure Python
  toolchain:
    python: ">=3.10"

ctypes-conda:
  name: ctypes-conda
  binding: ctypes
  package_manager: conda
  bundling_policy: system
  constraints:
    platforms: null
    allow_native_providers: true
    allowed_modules: null
    max_license_tier: 3
  build_tool: conda-build
  toolchain:
    python: ">=3.10"

unsafe-ffi-cargo:
  name: unsafe-ffi-cargo
  binding: unsafe-ffi
  package_manager: cargo
  bundling_policy: static  # Use *-src crates
  constraints:
    platforms: null
    allow_native_providers: true
    allowed_modules: null
    max_license_tier: 2  # Careful with GPL in static linking
  build_tool: cargo
  toolchain:
    rust: ">=1.70"

wasm-npm:
  name: wasm-npm
  binding: wasm
  package_manager: npm
  bundling_policy: static  # Everything compiled to WASM
  constraints:
    platforms: [wasm32]  # Only WASM
    allow_native_providers: false  # CRITICAL: No dlopen in WASM
    allowed_modules: [core, ufuncs, fft, random]  # No linalg, sparse
    max_license_tier: 1  # Keep it simple for npm
  build_tool: wasm-pack
  toolchain:
    rust: ">=1.70"
    wasm-pack: ">=0.12"
    node: ">=18"
```

### WASM Constraints

WASM (`wasm-npm` profile) is fundamentally different from native platforms:
- No `dlopen` / shared library loading
- No system libraries
- Everything must compile to WASM or be pure implementation

The `allow_native_providers: false` constraint enforces this. Only providers with empty `native_deps` are allowed:
- `pure-ufuncs` Γ£ô
- `pocketfft` Γ£ô
- `pcg` Γ£ô
- `openblas` Γ£ù (requires native lib)
- `sleef` Γ£ù (requires native lib)

---

## Presets

**Presets** are named collections of provider selections. They're not entities - just convenience shortcuts that expand to provider lists.

```yaml
# packaging/presets.yml

presets:
  minimal:
    description: "Core + pure implementations only, no native deps"
    providers: []  # Just use module defaults (pure-ufuncs, pocketfft, pcg)
    modules: [ufuncs, fft, random]

  default:
    description: "Balanced defaults for most users"
    providers: [openblas]  # Override linalg default
    modules: [ufuncs, linalg, fft, random]

  full:
    description: "All modules with high-performance providers"
    providers: [openblas, sleef]
    modules: [ufuncs, linalg, fft, random, sparse]

  mkl-all:
    description: "Everything via Intel MKL"
    providers: [mkl, mkl-fft, mkl-vml]
    modules: [ufuncs, linalg, fft, random]

  wasm:
    description: "WASM-compatible subset"
    providers: []  # All defaults are pure
    modules: [ufuncs, fft, random]
```

Presets expand to explicit provider + module lists before resolution.

---

## PackageSpec

A **PackageSpec** is the computed package configuration. It's the output of resolution, not user input.

```yaml
# Schema (computed, not user-authored)
package_spec:
  # Identity
  name: string              # Base package name
  version: string
  description: string

  # Authorship
  authors: [string]
  license: string           # Package license (our code)
  repository: string
  homepage: string

  # Target
  language: string
  binding: string
  platform: string

  # Build
  build_profile: string
  package_manager: string
  bundling_policy: system | bundled | static

  # What's included
  modules: [string]                    # Modules in this package
  providers: {module: provider, ...}   # Selected provider per module

  # Dependencies (aggregated from providers)
  native_deps: [NativeDepSpec]

  # Naming (computed per package manager conventions)
  registry_name: string     # Name on registry (PyPI, crates.io)
  import_name: string       # Import/use name in code
```

### NativeDepSpec (aggregated)

```yaml
# Per native dependency in the package
native_dep_spec:
  package: string           # NativeLibrary name
  required_by: [string]     # Which providers need this
  platform_info: {...}      # From NativeLibrary.platforms[platform]
  bundled: bool             # Will be bundled (from bundling_policy)
```

**Deduplication rule:** When multiple providers require the same native library, aggregate into one entry with all providers in `required_by`.

---

## Resolution Algorithm

```python
def resolve_package(
    generation_target: GenerationTarget,  # (PackageSpec, Language, Binding, Platform)
    build_profile: str,                   # Profile name
    modules: list[str],                   # Modules to include
    providers: dict[str, str] | None,     # Explicit provider overrides {module: provider}
) -> PackageSpec:
    """Resolve complete package specification."""

    profile = get_build_profile(build_profile)

    # 1. Validate profile supports this platform
    if profile.constraints.platforms:
        if generation_target.platform not in profile.constraints.platforms:
            raise PackageError(
                f"Profile '{build_profile}' does not support platform "
                f"'{generation_target.platform}'. Allowed: {profile.constraints.platforms}"
            )

    # 2. Filter modules by profile constraints
    allowed_modules = profile.constraints.allowed_modules or get_all_module_names()
    for mod in modules:
        if mod not in allowed_modules:
            raise PackageError(
                f"Module '{mod}' not allowed by profile '{build_profile}'. "
                f"Allowed: {allowed_modules}"
            )

    # 3. Resolve provider for each module
    providers = providers or {}
    resolved_providers = {}

    for mod_name in modules:
        module = get_module(mod_name)

        if mod_name in providers:
            # Explicit selection
            provider_name = providers[mod_name]
        elif module.default_provider:
            # Module default
            provider_name = module.default_provider
        else:
            raise PackageError(f"Module '{mod_name}' has no default provider and none specified")

        provider = get_provider(provider_name)

        # Validate provider belongs to this module
        if provider.module != mod_name:
            raise PackageError(
                f"Provider '{provider_name}' is for module '{provider.module}', "
                f"not '{mod_name}'"
            )

        # Validate provider allowed by profile
        if provider.native_deps and not profile.constraints.allow_native_providers:
            raise PackageError(
                f"Provider '{provider_name}' requires native deps but profile "
                f"'{build_profile}' does not allow native providers"
            )

        if provider.license_tier > profile.constraints.max_license_tier:
            raise PackageError(
                f"Provider '{provider_name}' has license tier {provider.license_tier} "
                f"but profile '{build_profile}' only allows tier <= {profile.constraints.max_license_tier}"
            )

        # Validate provider available on platform
        if provider.platforms and generation_target.platform not in provider.platforms:
            raise PackageError(
                f"Provider '{provider_name}' not available on '{generation_target.platform}'. "
                f"Available on: {provider.platforms}"
            )

        resolved_providers[mod_name] = provider_name

    # 4. Collect and validate native dependencies
    native_deps = {}  # package_name -> NativeDepSpec

    for mod_name, provider_name in resolved_providers.items():
        provider = get_provider(provider_name)

        for pkg_name in provider.native_deps:
            native_pkg = get_native_library(pkg_name)
            platform_info = native_pkg.platforms.get(generation_target.platform)

            if not platform_info or not platform_info.available:
                raise PackageError(
                    f"Native library '{pkg_name}' (required by provider '{provider_name}') "
                    f"not available on '{generation_target.platform}'"
                )

            # Aggregate (deduplicate)
            if pkg_name in native_deps:
                native_deps[pkg_name].required_by.append(provider_name)
            else:
                native_deps[pkg_name] = NativeDepSpec(
                    package=pkg_name,
                    required_by=[provider_name],
                    platform_info=platform_info,
                    bundled=(profile.bundling_policy != "system"),
                )

    # 5. Compute names
    registry_name = compute_registry_name(base_name, profile.package_manager)
    import_name = compute_import_name(base_name, generation_target.language)

    # 6. Build PackageSpec
    return PackageSpec(
        name=base_name,
        version=get_version(),
        # ... other fields ...
        modules=modules,
        providers=resolved_providers,
        native_deps=list(native_deps.values()),
        registry_name=registry_name,
        import_name=import_name,
    )
```

### Default Features Resolution

When the user provides no explicit modules or providers:

```python
def apply_defaults(
    modules: list[str] | None,
    providers: dict[str, str] | None,
    preset: str | None,
) -> tuple[list[str], dict[str, str]]:
    """Apply defaults when user doesn't specify."""

    if preset:
        preset_def = get_preset(preset)
        return preset_def.modules, {
            mod: prov for mod, prov in
            resolve_preset_providers(preset_def).items()
        }

    if modules is None:
        # Default: always-included modules only
        modules = [m.name for m in get_all_modules() if m.always_included]

    # providers=None means use module defaults (handled in resolution)
    return modules, providers or {}
```

---

## Naming Rules

### Registry Names

| Package Manager | Convention | Example |
|-----------------|------------|---------|
| pip | kebab-case | `polyarray` |
| conda | kebab-case | `polyarray` |
| cargo | snake_case | `polyarray` |
| npm | scoped kebab | `@polyarray/core` |

### Import Names

| Language | Convention | Example |
|----------|------------|---------|
| Python | snake_case, single canonical | `import polyarray` |
| Rust | snake_case | `use polyarray::*` |
| JavaScript | camelCase | `import { Array } from '@polyarray/core'` |

**Python import rule:** One canonical import name regardless of which providers are enabled. The import name does not encode provider choice. `import polyarray` always works; provider selection is a build-time or runtime configuration, not an import-time decision.

---

## Platform Availability Matrix

Summary of provider availability by platform:

| Provider | linux-x86_64 | linux-aarch64 | darwin-x86_64 | darwin-arm64 | windows-x86_64 | wasm32 |
|----------|--------------|---------------|---------------|--------------|----------------|--------|
| **Linalg** |
| openblas | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ù |
| mkl | Γ£ô | Γ£ù | Γ£ô | Γ£ù | Γ£ô | Γ£ù |
| blis | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ù |
| accelerate | Γ£ù | Γ£ù | Γ£ô | Γ£ô | Γ£ù | Γ£ù |
| **FFT** |
| fftw | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ù |
| mkl-fft | Γ£ô | Γ£ù | Γ£ô | Γ£ù | Γ£ô | Γ£ù |
| pocketfft | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ô |
| **Ufuncs** |
| sleef | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ù |
| mkl-vml | Γ£ô | Γ£ù | Γ£ô | Γ£ù | Γ£ô | Γ£ù |
| pure-ufuncs | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ô |
| **Random** |
| pcg | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ô |
| **Sparse** |
| suitesparse | Γ£ô | Γ£ô | Γ£ô | Γ£ô | Γ£ù | Γ£ù |

---

## Cross-References

- **Entity model:** See `entities.md` for Provider, NativeLibrary, Language, Binding, Platform
- **Generation pipeline:** See `pipeline.md` for code generation stages
- **Implementation details:** See `packaging-implementation.md` for templates, CLI, runtime discovery
