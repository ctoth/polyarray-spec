# Polyarray Memory Model: Language Profiles

**Version:** 1.0
**Status:** Normative (per-language requirements)

This document specifies language-specific requirements for Polyarray bindings. Each profile extends the core specification with binding-specific constraints.

See `memory-model-core.md` for the universal specification.

---

## Language Mapping Overview

| Language | Storage Backend | View Mechanism | Inspiration |
|----------|-----------------|----------------|-------------|
| **Python** | `PyObject` (Buffer Protocol) | `memoryview` / `__array_struct__` | NumPy |
| **Rust** | `Vec<T>` / `Arc<Vec<T>>` | `(ptr, dim, strides)` + lifetime | ndarray |
| **Go** | `[]T` backing slice | Struct with `Stride` field | Gonum |
| **Java** | `MemorySegment` (FFM API) | `long[]` packed metadata | ND4J |
| **C** | `malloc` pointer | Struct `(ptr, shape, strides)` | CBLAS |
| **TypeScript** | `TypedArray` / `ArrayBuffer` | Zero-copy within shared buffer | N/A |

---

## Required Dtypes

All language bindings MUST support the core required dtypes listed in `memory-model-core.md`, including the full unsigned integer set (`uint8`, `uint16`, `uint32`, `uint64`).

Implementations MAY use language-specific aliases for these names, but the public API MUST accept the canonical names and interop MUST preserve the core dtype set.

## Rust Profile

### Storage

- Use `Vec<T>` for owned storage, `Arc<Vec<T>>` for shared ownership
- Lifetime parameters tie View to Storage

### Safety Requirements

**Rust binding MUST:**
- Expose only non-aliasing mutable views via safe APIs
- Require `unsafe` for any operation that can create mutable aliasing
- Use the borrow checker for compile-time aliasing enforcement

### Aliasing Behavior

- Compile-time enforcement via borrow checker
- Safe APIs forbid mutable aliasing by construction
- `unsafe` blocks may bypass for expert users

### Error Handling

- Return `Result<T, E>` for fallible operations
- Panics are acceptable for invariant violations in debug builds

### Negative Strides

- Full support in internal representation
- No special restrictions

---

## Python Profile

### Storage

- Use `PyObject` with Buffer Protocol for interop
- `__array_struct__` for NumPy compatibility
- GC reference counting manages lifetime

### Safety Requirements

**Python binding MUST:**
- Reject attempts to write to a broadcasted (zero-stride) view
- Document that overlapping view semantics follow NumPy conventions
- Never corrupt memory regardless of user errors

### Aliasing Behavior

- Runtime checks where feasible
- NumPy-compatible semantics for overlapping views
- Reject broadcast writes rather than silent copy (per core spec)

### Error Handling

- Raise exceptions for invalid operations
- `IndexError` for bounds violations
- `ValueError` for invalid parameters
- `RuntimeError` for broadcast write attempts

### DLPack Support

- MUST support DLPack export/import
- MUST support Buffer Protocol export

---

## Go Profile

### Storage

- Use `[]T` backing slice for storage
- Separate `View` struct carries offset + strides

### Safety Requirements

**Go binding SHOULD:**
- Prefer copying over exposing negative strides in public API
- Document any aliasing risks when using slice-based views
- Use `View` struct separate from `[]T` to carry stride metadata

### Numeric Constraints

**Go binding MUST:**
- Use `int64` for shape, offset, stride, and index types in public APIs
- On 32-bit architectures, use explicit `int64` in all signatures (not `int`)

### Negative Stride Strategy

**Recommended approach:** Option (c) - Add a `View` struct separate from `[]T` that carries offset+stride. Gonum already uses this pattern.

**Alternatives considered:**
- (a) Ban negative strides - limits zero-copy reverse
- (b) Silent canonicalize on entry - hides performance cost
- (c) Separate View type - **recommended**, right trade-off for zero-copy reverse

### Aliasing Behavior

- Runtime checking optional (performance trade-off)
- Document aliasing risks in API docs
- May offer `.Debug()` mode with overlap checking

### Error Handling

- Return `error` for fallible operations
- Panic for invariant violations that indicate programmer error

---

## Java Profile

### Storage

- Use `MemorySegment` from Foreign Function & Memory API
- Tie to `Arena` or `MemorySession` for lifetime management
- Pack metadata into single `long[]` for cache efficiency

### Safety Requirements

**Java binding MUST:**
- Tie view lifetime to Arena/MemorySession scope
- Reject operations on views whose storage has been closed
- Throw exceptions rather than corrupt memory

### Packed Metadata

For performance, pack metadata into single allocation:

```java
long[] metadata = [rank, shape..., strides..., flags]
```

Single `long[]` block reduces cache misses during dimension lookups.

### Error Handling

- Throw `IndexOutOfBoundsException` for bounds violations
- Throw `IllegalArgumentException` for invalid parameters
- Throw `IllegalStateException` for closed arena access

### Aliasing Behavior

- Runtime checks where feasible
- Document aliasing limitations

---

## C Profile

### Storage

- Use `malloc`/`free` for allocation
- Caller is responsible for lifetime management
- Struct-based view representation

### Safety Requirements

**C binding MUST:**
- Document that aliasing and lifetime are caller's responsibility
- Provide `restrict`-annotated function variants where beneficial for optimization
- Return error codes for invalid operations (not silent corruption)

### Aliasing Behavior

- No runtime checking (performance critical)
- `restrict` annotations for optimization
- Caller assumes full responsibility

### Error Handling

- Return error codes (negative values or enum)
- Set `errno` where appropriate
- Null pointers for failed allocations

### Memory Alignment

- Respect dtype alignment requirements
- Consider `aligned_alloc` for SIMD optimization

---

## TypeScript Profile

### Storage

- Use `TypedArray` / `ArrayBuffer` for storage
- `(ArrayBuffer, byteOffset)` pair represents storage base
- View's offset field is added on top of storage byteOffset

### Numeric Constraints

**TypeScript binding MUST:**
- Ensure shape, offset, stride, and index values are representable as IEEE-754 safe integers (≤ 2^53 - 1)
- Reject arrays exceeding this limit at construction
- MAY offer BigInt-based expert APIs separately

**Reconciliation with core spec:** The core specification uses INT64_MAX as the overflow limit for `total_elements * dtype.size`. TypeScript bindings use the stricter 2^53 - 1 limit because:
1. All JS-visible quantities (shape entries, flat indices, byte sizes) must be safe integers
2. Internal implementations MAY use 64-bit integers (e.g., in WASM) as long as they reject operations that would require representing an unsafe integer in JS-visible APIs

**Construction check:** TypeScript bindings MUST reject at construction if `total_elements × dtype.size > Number.MAX_SAFE_INTEGER`.

### Cross-Address-Space Behavior

**Zero-copy:** Within WASM + JS sharing the same ArrayBuffer, zero-copy views are possible.

**Copies required:** At FFI boundaries crossing address spaces:
- JS calling into WASM
- WASM returning to JS with new data

### Safety Requirements

**TypeScript binding MUST:**
- Validate all indices before access
- Reject writes to broadcasted views
- Never expose raw memory addresses to untrusted code
- Enforce the 2^53 - 1 ceiling for every user-visible quantity (shape entries, flat indices, byte offsets/strides) even though the core model allows int64; the profile’s limit overrides the core bound for TypeScript APIs.

### Error Handling

- Throw `RangeError` for bounds violations
- Throw `TypeError` for type mismatches
- Throw `Error` for other invalid operations

---

## Cross-Language Interop

### GC Mismatch Prevention

When views cross language boundaries:

**Storage Adapter MUST handle keep-alive.** For example:
- Java wrapper holds reference to Python object
- Prevent premature collection by the source language's GC

### Pointer Representation

The `pointer` field varies by language:

| Language | Pointer Representation |
|----------|----------------------|
| C/Rust | Raw address |
| TypeScript | `(ArrayBuffer, byteOffset)` pair |
| Java | `MemorySegment` |
| Go | `unsafe.Pointer` |
| Python | `PyObject*` with buffer |

These compose with the view's `offset` field:
```
effective_address = storage_base + view_offset + sum(index * stride)
```

---

## Index Type Expectations

Public APIs in languages with smaller native index types (e.g., 32-bit int):
- MUST safely upcast to 64-bit for internal shape/stride representation
- MUST reject indices that do not fit in 64 bits

---

## Cross-References

- **Core specification:** See `memory-model-core.md`
- **Design rationale:** See `memory-model-rationale.md` (non-normative)
