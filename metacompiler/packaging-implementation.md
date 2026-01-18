# Packaging Implementation Guide

**Status:** Draft
**Version:** 0.1

This document covers implementation details for the packaging model defined in `packaging.md`: template mechanics, CLI integration, runtime discovery, and data population guidelines.

---

## Template Context

Templates receive a context built from the resolved PackageSpec:

```python
def build_template_context(
    package_spec: PackageSpec,
    generation_target: GenerationTarget,
    enriched_spec: EnrichedSpec,
) -> dict:
    """Build context for manifest templates."""
    profile = get_build_profile(package_spec.build_profile)

    return {
        # Package metadata
        "package": {
            "name": package_spec.name,
            "version": package_spec.version,
            "description": package_spec.description,
            "authors": package_spec.authors,
            "license": package_spec.license,
            "repository": package_spec.repository,
            "homepage": package_spec.homepage,
            "registry_name": package_spec.registry_name,
            "import_name": package_spec.import_name,
        },

        # Build configuration
        "build": {
            "profile": package_spec.build_profile,
            "package_manager": package_spec.package_manager,
            "binding": package_spec.binding,
            "language": package_spec.language,
            "platform": package_spec.platform,
            "bundling_policy": package_spec.bundling_policy,
        },

        # What's included
        "modules": package_spec.modules,
        "providers": package_spec.providers,  # {module: provider_name}

        # Dependencies (NativeLibrary references from provider native_deps)
        "native_deps": package_spec.native_deps,

        # Provider details (for conditional logic)
        "provider_details": {
            name: get_provider(name)
            for name in package_spec.providers.values()
        },

        # NativeLibrary details (for linking info, headers, interfaces)
        "native_libraries": {
            dep.library: get_native_library(dep.library)
            for dep in package_spec.native_deps
        },

        # From enriched spec (operations, methods, etc.)
        "spec": enriched_spec,

        # Target info
        "target": generation_target,
    }
```

---

## Manifest Templates

### pyproject.toml.j2 (Python)

```jinja2
[build-system]
{% if build.binding == "pyo3" %}
requires = ["maturin>=1.0,<2.0"]
build-backend = "maturin"
{% elif build.binding == "ctypes" %}
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"
{% endif %}

[project]
name = "{{ package.registry_name }}"
version = "{{ package.version }}"
description = "{{ package.description }}"
readme = "README.md"
license = { text = "{{ package.license }}" }
authors = [
{% for author in package.authors %}
    { name = "{{ author }}" },
{% endfor %}
]
requires-python = ">=3.10"
classifiers = [
    "Development Status :: 3 - Alpha",
    "Intended Audience :: Science/Research",
    "License :: OSI Approved :: MIT License",
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: 3.10",
    "Programming Language :: Python :: 3.11",
    "Programming Language :: Python :: 3.12",
    "Topic :: Scientific/Engineering",
]

[project.urls]
Homepage = "{{ package.homepage }}"
Repository = "{{ package.repository }}"
Documentation = "{{ package.homepage }}/docs"

[project.optional-dependencies]
# Development dependencies
dev = [
    "pytest>=7.0",
    "pytest-benchmark",
    "numpy>=1.20",  # Oracle for testing only
    "hypothesis",
]
docs = [
    "sphinx",
    "sphinx-rtd-theme",
    "myst-parser",
]

{% if build.binding == "pyo3" %}
[tool.maturin]
features = ["pyo3/extension-module"]
python-source = "python"
module-name = "{{ package.import_name }}._core"
{% endif %}
```

**Note on Python extras:** The `[project.optional-dependencies]` section defines pip extras. These are **metadata only** - they don't drive build-time feature toggles. Provider selection happens at package generation time, not pip install time. A user who wants a different provider must use a different package or build from source with different options.

### Cargo.toml.j2 (Rust)

```jinja2
[package]
name = "{{ package.registry_name | replace('-', '_') }}"
version = "{{ package.version }}"
edition = "2021"
description = "{{ package.description }}"
license = "{{ package.license }}"
repository = "{{ package.repository }}"
homepage = "{{ package.homepage }}"
readme = "README.md"
keywords = ["array", "blas", "lapack", "linear-algebra", "scientific-computing"]
categories = ["science", "mathematics"]

[lib]
{% if build.binding == "pyo3" %}
name = "{{ package.import_name | replace('-', '_') }}"
crate-type = ["cdylib"]
{% else %}
name = "{{ package.import_name | replace('-', '_') }}"
crate-type = ["lib"]
{% endif %}

[features]
default = []

[dependencies]
{% if build.binding == "pyo3" %}
pyo3 = { version = "0.20", features = ["extension-module"] }
numpy = "0.20"
{% endif %}

# Native library bindings (from NativeLibrary definitions)
{% for dep in native_deps %}
{% set lib = native_libraries[dep.library] %}
{% if lib.name == "openblas" %}
{% if build.bundling_policy == "static" %}
openblas-src = { version = "0.10", features = ["static"] }
{% else %}
openblas-src = { version = "0.10", features = ["system"] }
{% endif %}
blas = "0.22"
lapack = "0.19"
{% elif lib.name == "mkl" %}
intel-mkl-src = { version = "0.8", features = ["mkl-dynamic-lp64-seq"] }
blas = "0.22"
lapack = "0.19"
{% elif lib.name == "fftw" %}
{% if build.bundling_policy == "static" %}
fftw-src = { version = "0.8", features = ["static"] }
{% else %}
fftw-src = { version = "0.8", features = ["system"] }
{% endif %}
fftw = "0.8"
{% elif lib.name == "sleef" %}
sleef-sys = "0.3"
{% endif %}
{% endfor %}

[dev-dependencies]
criterion = "0.5"
approx = "0.5"

[[bench]]
name = "benchmarks"
harness = false
```

**Cargo feature note:** Unlike pip extras, Cargo features *can* be build-time toggles. However, our model pre-selects providers at generation time, so the generated Cargo.toml has fixed dependencies. Cargo features could be used for optional runtime behavior, not provider selection.

### meta.yaml.j2 (Conda)

```jinja2
{% set name = package.registry_name %}
{% set version = package.version %}

package:
  name: {{ name }}
  version: {{ version }}

source:
  path: ..

build:
  number: 0
{% if build.binding == "pyo3" %}
  script: {{ PYTHON }} -m pip install . -vv
{% else %}
  script: {{ PYTHON }} -m pip install . -vv --no-deps
{% endif %}

requirements:
  build:
{% if build.binding == "pyo3" %}
    - {{ compiler('rust') }}
    - maturin >=1.0
{% endif %}
    - python
    - pip

  host:
    - python
    - pip
{% for dep in native_deps %}
{% set lib = native_libraries[dep.library] %}
{% if lib.name == "openblas" %}
    - openblas
    - openblas-devel
{% elif lib.name == "mkl" %}
    - mkl
    - mkl-devel
{% elif lib.name == "fftw" %}
    - fftw
{% elif lib.name == "sleef" %}
    - sleef
{% endif %}
{% endfor %}

  run:
    - python
{% for dep in native_deps %}
{% set lib = native_libraries[dep.library] %}
{% if lib.name == "openblas" %}
    - openblas
{% elif lib.name == "mkl" %}
    - mkl
{% elif lib.name == "fftw" %}
    - fftw
{% elif lib.name == "sleef" %}
    - sleef
{% endif %}
{% endfor %}

test:
  imports:
    - {{ package.import_name }}
  requires:
    - pytest
    - numpy
  commands:
    - pytest --pyargs {{ package.import_name }}

about:
  home: {{ package.homepage }}
  license: {{ package.license }}
  license_file: LICENSE
  summary: {{ package.description }}
  dev_url: {{ package.repository }}
```

---

## CLI Integration

### Commands

```bash
# Generate with explicit providers
polyarray generate \
  --providers openblas-linalg \
  --language python \
  --binding pyo3 \
  --profile pyo3-pip \
  --out dist/

# Generate with multiple providers (one per module)
polyarray generate \
  --providers mkl-linalg,pocketfft-fft \
  --language python \
  --binding pyo3 \
  --profile pyo3-pip \
  --out dist/

# Generate using a preset (predefined provider sets)
polyarray generate \
  --preset full \
  --language python \
  --binding pyo3 \
  --profile pyo3-pip \
  --out dist/

# List available providers for a module
polyarray providers list --module linalg

# Show provider details (includes native_deps and availability)
polyarray providers show openblas-linalg

# List available presets
polyarray presets list

# Validate a configuration without generating
polyarray validate \
  --providers openblas-linalg \
  --language python \
  --binding pyo3 \
  --profile pyo3-pip \
  --platform linux-x86_64
```

### Error Messages with Install Hints

When a native library isn't found at runtime (ctypes binding), provide actionable error messages using the `install_hint` data from NativeLibrary:

```python
def library_not_found_error(lib_name: str, platform: str) -> str:
    """Generate helpful error message when library not found."""
    native_lib = get_native_library(lib_name)
    platform_info = native_lib.platforms.get(platform)

    if not platform_info or not platform_info.available:
        return f"{lib_name} is not available on {platform}"

    hints = platform_info.install_hint
    lines = [f"{native_lib.description} not found."]
    lines.append("")
    lines.append("Install with:")

    # Platform-appropriate hints
    if platform.startswith("linux"):
        if hints.get("apt"):
            lines.append(f"  Ubuntu/Debian: sudo apt install {hints['apt']}")
        if hints.get("yum"):
            lines.append(f"  RHEL/CentOS:   sudo yum install {hints['yum']}")
    elif platform.startswith("darwin"):
        if hints.get("homebrew"):
            lines.append(f"  Homebrew: brew install {hints['homebrew']}")
    elif platform.startswith("windows"):
        if hints.get("vcpkg"):
            lines.append(f"  vcpkg: vcpkg install {hints['vcpkg']}")

    # Conda always works
    if hints.get("conda"):
        lines.append(f"  Conda: conda install {hints['conda']}")

    return "\n".join(lines)
```

---

## Runtime Library Discovery

For ctypes/cffi bindings, native libraries must be found at runtime.

### Discovery Strategy

```python
import ctypes
import ctypes.util
import os
import sys
from pathlib import Path

def find_native_library(lib_name: str, platform: str) -> str | None:
    """Find native library path using multiple strategies."""
    native_lib = get_native_library(lib_name)
    platform_info = native_lib.platforms.get(platform)

    if not platform_info:
        return None

    library_name = platform_info.library

    # Strategy 1: ctypes.util.find_library (uses ldconfig, etc.)
    base_name = extract_base_name(library_name)  # libfoo.so.3 -> foo
    found = ctypes.util.find_library(base_name)
    if found:
        return found

    # Strategy 2: Check standard paths
    standard_paths = get_standard_library_paths(platform)
    for path in standard_paths:
        candidate = Path(path) / library_name
        if candidate.exists():
            return str(candidate)

    # Strategy 3: Environment variable override
    env_var = f"POLYARRAY_{lib_name.upper()}_PATH"
    if env_var in os.environ:
        return os.environ[env_var]

    # Strategy 4: pkg-config (if available)
    if platform_info.pkg_config:
        try:
            import subprocess
            result = subprocess.run(
                ["pkg-config", "--libs-only-L", platform_info.pkg_config],
                capture_output=True, text=True
            )
            if result.returncode == 0:
                lib_dir = result.stdout.strip().replace("-L", "")
                candidate = Path(lib_dir) / library_name
                if candidate.exists():
                    return str(candidate)
        except FileNotFoundError:
            pass  # pkg-config not installed

    return None


def get_standard_library_paths(platform: str) -> list[str]:
    """Standard library search paths by platform."""
    if platform.startswith("linux"):
        return [
            "/usr/lib",
            "/usr/lib64",
            "/usr/local/lib",
            "/usr/lib/x86_64-linux-gnu",
            "/usr/lib/aarch64-linux-gnu",
        ]
    elif platform.startswith("darwin"):
        return [
            "/usr/local/lib",
            "/opt/homebrew/lib",
            "/opt/homebrew/opt/*/lib",  # Homebrew keg-only
        ]
    elif platform.startswith("windows"):
        # Windows searches PATH automatically
        # Also check common install locations
        return [
            r"C:\Program Files\OpenBLAS\bin",
            r"C:\vcpkg\installed\x64-windows\bin",
        ]
    return []
```

### Windows Path Handling

Windows paths require special handling:
- Backslashes must be escaped in strings or use raw strings
- DLL search uses PATH environment variable
- Explicit paths should use forward slashes (Python handles conversion)

```python
# In generated code, use forward slashes for portability
WINDOWS_LIBRARY_PATHS = [
    "C:/Program Files/OpenBLAS/bin",
    "C:/vcpkg/installed/x64-windows/bin",
]

# When loading, let Python/ctypes handle path conversion
lib = ctypes.CDLL("C:/Program Files/OpenBLAS/bin/libopenblas.dll")
```

---

## Data Population Guidelines

### Adding a New NativeLibrary

1. Create entry in `packaging/native/{name}.yml`
2. Define interfaces the library provides (e.g., `blas/cblas`, `lapack/lapacke`)
3. Set `integer_model` to `lp64`, `ilp64`, or `detect`
4. For each supported platform:
   - Verify library filename (check package manager contents)
   - Test pkg-config name if claimed
   - Verify install commands work
   - Mark unsupported platforms with `available: false`

5. Update Platform Availability Matrix in `packaging.md`

### Adding a New Provider

1. Add entry to `packaging/providers.yml`
2. Define `modules` list (which modules this provider covers)
3. Define `native_deps` referencing NativeLibraries
4. Define `availability` (per-module or per-operation/dtype)
5. Assign correct license tier (see License Tiers in `packaging.md`)
6. List platform restrictions if any (derived from NativeLibrary availability)
7. Update Platform Availability Matrix

### Adding a New Build Profile

1. Create entry in `packaging/profiles/{name}.yml`
2. Define bundling policy
3. Define constraints:
   - Platform restrictions (especially for WASM)
   - `allow_native_providers` (false for WASM)
   - Module restrictions if needed
   - Maximum license tier
4. List required toolchain versions
5. Define manifest templates to generate

---

## Testing Package Generation

### Validation Tests

```python
def test_wasm_rejects_native_providers():
    """WASM profile must reject providers with native deps."""
    with pytest.raises(PackageError, match="does not allow native providers"):
        resolve_package(
            generation_target=GenerationTarget(platform="wasm32", ...),
            build_profile="wasm-npm",
            modules=["linalg"],
            providers={"linalg": "openblas"},
        )

def test_gpl_rejected_in_bundled_profile():
    """Bundled profiles must reject GPL providers."""
    with pytest.raises(PackageError, match="license tier"):
        resolve_package(
            generation_target=GenerationTarget(platform="linux-x86_64", ...),
            build_profile="pyo3-pip",  # max_license_tier: 2
            modules=["fft"],
            providers={"fft": "fftw"},  # GPL, tier 3
        )

def test_platform_unavailable_provider():
    """Provider must be available on target platform."""
    with pytest.raises(PackageError, match="not available"):
        resolve_package(
            generation_target=GenerationTarget(platform="darwin-arm64", ...),
            build_profile="pyo3-pip",
            modules=["linalg"],
            providers={"linalg": "mkl"},  # Not on Apple Silicon
        )

def test_native_dep_aggregation():
    """Multiple providers using same native package should aggregate."""
    spec = resolve_package(
        generation_target=GenerationTarget(platform="linux-x86_64", ...),
        build_profile="pyo3-pip",
        modules=["linalg", "fft", "ufuncs"],
        providers={"linalg": "mkl", "fft": "mkl-fft", "ufuncs": "mkl-vml"},
    )

    # Should have single MKL entry, required by all three
    mkl_deps = [d for d in spec.native_deps if d.package == "mkl"]
    assert len(mkl_deps) == 1
    assert set(mkl_deps[0].required_by) == {"mkl", "mkl-fft", "mkl-vml"}
```

---

## Cross-References

- **Packaging model:** See `packaging.md` for Provider, NativeLibrary, PackageSpec definitions
- **Entity model:** See `entities.md` for Operation, Variant, Provider, NativeLibrary entities
- **Generation pipeline:** See `pipeline.md` for code generation stages
- **Module composition:** See `module-composition.md` for provider resolution and fallback chains
