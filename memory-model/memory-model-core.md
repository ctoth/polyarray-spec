# Polyarray Memory Model: Core Specification

**Version:** 1.0
**Status:** Normative

This document defines the universal, language-agnostic memory model for Polyarray arrays. All implementations MUST conform to these definitions and invariants.

---

## Normative References

This specification depends on:

- **DLPack v1.0** ([dlpack.org](https://dmlc.github.io/dlpack/latest/)): The `DLTensor` structure and device types. Polyarray requires support for `DLTensor.strides` (element strides, not bytes) and `DLTensor.byte_offset`.

Implementations MAY support newer DLPack versions provided they remain backwards-compatible with v1.0 semantics.

---

## Core Representation

Every Polyarray array is represented as a **view tuple** over a **storage descriptor**:

```
Storage = (pointer, storage_size_bytes, device_kind, device_id)
View    = (offset, shape, strides, dtype)
Array   = (Storage, View)
```

Where:
- `pointer`: Stable handle that permits address computation (representation varies by language)
- `storage_size_bytes`: Total bytes addressable by this storage (int64, non-negative)
- `device_kind`: CPU, CUDA, ROCm, Metal, WebGPU, etc.
- `device_id`: Integer identifier (0 for single-device systems)
- `offset`: Byte offset from storage base (int64, non-negative)
- `shape`: Dimension sizes (int64[], each element >= 0)
- `strides`: Byte strides per dimension (int64[], signed)
- `dtype`: Element type with size (>= 1 byte) and alignment

### Required Scalar Dtypes

All bindings MUST support at least the following scalar dtypes and alignments:

| Dtype | Size | Alignment (min) | Description |
|-------|------|-----------------|-------------|
| `int8` | 1 byte | 1 | Signed 8-bit integer |
| `int16` | 2 bytes | 2 | Signed 16-bit integer |
| `int32` | 4 bytes | 4 | Signed 32-bit integer |
| `int64` | 8 bytes | 8 | Signed 64-bit integer |
| `uint8` | 1 byte | 1 | Unsigned 8-bit integer |
| `uint16` | 2 bytes | 2 | Unsigned 16-bit integer |
| `uint32` | 4 bytes | 4 | Unsigned 32-bit integer |
| `uint64` | 8 bytes | 8 | Unsigned 64-bit integer |
| `bool` | 1 byte | 1 | Boolean (values 0 or 1 only) |
| `float32` | 4 bytes | 4 | IEEE-754 single precision |
| `float64` | 8 bytes | 8 | IEEE-754 double precision |
| `complex64` | 8 bytes | 4 | Complex: 2× float32 (real, imag) |
| `complex128` | 16 bytes | 8 | Complex: 2× float64 (real, imag) |

**Naming note:** The core spec uses `int8`/`uint8` style names. The metacompiler schema uses canonical names `i8`/`u8`, with aliases defined in `type-system.md` (e.g., `int8` → `i8`, `uint16` → `u16`). Implementations MAY accept either spelling in user-facing APIs, but interop MUST preserve the full required set.

**Complex dtype layout:** Complex types are stored as two consecutive floats in memory: real part at offset 0, imaginary part at offset `sizeof(component)`. This matches C99 `_Complex`, C++ `std::complex`, NumPy, and Fortran conventions.

**Alignment note:** Complex types require alignment of their component type (4 bytes for complex64, 8 bytes for complex128), not their total size. This matches C99/C++ ABI requirements.

Unless a binding documents stricter alignment, the required alignment equals the values above. Bindings MAY support additional dtypes (bfloat16, int128, etc.) but interoperability is only guaranteed for the required set. Any additional dtype MUST declare its alignment explicitly.

### Alignment Policy (Normative)

- **Minimum contract:** Storage and element addresses MUST satisfy the dtype alignment listed above. This is the portability and interop floor.
- **Optional stronger alignment:** Bindings MAY offer opt-in allocator hints (e.g., 32/64-byte SIMD-friendly), but MUST NOT reject or mis-handle inputs that only satisfy the dtype alignment. Interop and canonicalization are defined relative to the minimum, not any optional hint.
- **Exports/copies:** When canonicalizing or exporting, implementations MUST succeed (or fail explicitly) based on dtype alignment alone; stronger alignment MAY be dropped unless both sides explicitly negotiated it.

### Pointer Abstraction

A `pointer` is any representation for which `base_addr(pointer)` is defined and returns the logical base address of the storage region as a 64-bit integer in the model's address space.

Language profiles MUST define:
1. What their `pointer` type is (raw pointer, `(ArrayBuffer, byteOffset)`, `MemorySegment`, etc.)
2. How `base_addr(pointer)` is realized in that language
3. Whether `base_addr(pointer)` is stable enough for export (e.g., DLPack) and when export MUST be rejected or canonicalized

The core specification uses `base_addr(pointer)` throughout; the actual representation is language-specific. See `memory-model-profiles.md` for per-language definitions.

---

## Invariants

All implementations MUST enforce these invariants:

```
len(shape) == len(strides) == rank
stride[k] % dtype.size == 0                    # Stride alignment
(base_addr(pointer) + offset) % dtype.alignment == 0  # Element alignment
shape[k] >= 0 for all k                        # Non-negative dimensions
storage_size_bytes >= 0                        # Non-negative storage
```

### Rank-0 Arrays (Scalars)

A scalar array has:
- `shape = []`, `strides = []`, `rank = 0`
- `total_elements = 1` (empty product)
- Single element at address = `base_addr(pointer) + offset`

### Overflow Protection

```
total_elements = product(shape[k] for all k)
total_elements * dtype.size <= INT64_MAX
```

Implementations MUST detect overflow when computing `total_elements` and `total_elements * dtype.size` **and** when computing each `shape[k] * stride[k]` and the accumulated min/max address sums. All arithmetic involved in bounds or offset computations MUST use checked add/multiply; if any intermediate overflows, the array MUST be rejected as invalid. Profiles MAY impose stricter numeric ceilings (e.g., JavaScript safe-integer 2^53-1); those stricter limits override the INT64_MAX bound for that profile’s public API surface.

### Storage Bounds

For views with non-trivial strides:

```
addr_min = min(offset + sum(i[k] * stride[k])) over all valid index tuples
addr_max = max(offset + sum(i[k] * stride[k])) over all valid index tuples

Invariant: addr_min >= 0 AND addr_max + dtype.size <= storage_size_bytes
```

View construction MUST reject if this cannot be verified with checked arithmetic.

**Sufficient check (computable):** Implementations MAY use a bounding-box approximation:

```
For each axis k:
  if shape[k] == 0:
    # Zero-length dimensions contain no elements and contribute nothing to extent
    min_k = 0
    max_k = 0
  elif stride[k] >= 0:
    min_k = 0
    max_k = (shape[k] - 1) * stride[k]
  else:
    min_k = (shape[k] - 1) * stride[k]
    max_k = 0

addr_min = offset + sum(min_k for all k)
addr_max = offset + sum(max_k for all k)
```

This bounding-box check is O(rank) and conservative—it may reject some valid exotic stride patterns, but it never accepts an out-of-bounds view. Implementations choosing a tighter check MUST still satisfy the semantic invariant above.

**What gets rejected?** In practice, very little. The bounding-box approximation is tight for:
- All contiguous arrays (C or F order)
- All sliced views (subsets of contiguous arrays)
- Transposed views
- Reversed views
- Broadcast views

The approximation is loose only for pathological stride combinations where axes have "compensating" strides (e.g., large positive stride on axis 0, large negative stride on axis 1) that never actually reach the bounding-box corners. Such patterns are rare in practice and typically arise from manual `as_strided()` tricks rather than normal operations. If your use case hits this limitation, you likely know what you're doing—use the exact check or accept the rejection.

---

## Element Access Formula

```
address(i0, i1, ..., in) = base_addr(pointer) + offset + sum(i[k] * stride[k])
```

This single formula enables all zero-copy operations.

**Logical vs physical addressing:** The address formula operates in a logical 64-bit address space relative to the storage region. Storage Adapters map this logical address to actual machine pointers, buffer indices, or segment offsets.

---

## Error Semantics

The specification distinguishes three error categories:

### 1. Invalid Array/Operation

Violates an invariant (overflow, out-of-bounds, broadcast write). Implementations MUST reject these. The meaning of "reject" is binding-specific:
- Raise an exception
- Return an error type
- Return an error code

No memory corruption occurs; the caller simply requested something unsupported.

### 2. Unspecified but Memory-Safe

The operation succeeds but produces unspecified results *within array bounds*. This applies to:
- Aliased writes (overlapping views during mutation)
- Race conditions in safe APIs

The result may be garbage, but it is garbage contained within the array's allocated region. No memory corruption, buffer overruns, or use-after-free occurs.

**Example:** Writing to `A` while reading from `B` where `A` and `B` overlap produces unspecified element values, but all writes land within valid storage bounds.

### 3. Unsafe Undefined Behavior

Applicable ONLY to explicitly unsafe APIs. Memory corruption, use-after-free, and buffer overruns are possible. Safe APIs in any language MUST NOT exhibit unsafe behavior - they must reject invalid operations or produce unspecified-but-safe results instead.

---

## Architecture: View + Storage

Every array consists of two distinct entities:

```
+--------------------------------------------------------------+
|  LOGICAL VIEW (The Math Layer)                                |
|  - Pointer: stable handle for address computation             |
|  - Offset: int64 bytes from base                              |
|  - Shape: int64[] dimensions                                  |
|  - Strides: int64[] BYTE strides (signed)                     |
|  - Flags: contiguity, writeable, ownership                    |
|                                                               |
|  Math: addr = ptr + offset + i*stride[0] + j*stride[1] ...    |
+---------------+-------------------------------+---------------+
                |                               |
    +-----------v-----------+       +-----------v-----------+
    |  STORAGE ADAPTER      |       |  STORAGE ADAPTER      |
    |  (Language-specific)  |       |  (Language-specific)  |
    |  - Owns the memory    |       |  - Owns the memory    |
    |  - Handles lifetime   |       |  - Handles lifetime   |
    +-----------------------+       +-----------------------+
```

**View:** Lightweight, pure math. Can be copied freely.

**Storage:** Heavy, language-managed. Handles ownership and lifetime.

### Lifetime Invariant

Any live View MUST keep its Storage alive via language-appropriate mechanism. Dangling views are forbidden.

When a Storage is backed by a GC-managed object from another runtime, the Storage Adapter MUST ensure that the backing object remains alive for at least as long as any live View that can access it.

### Storage Bound Invariant

Every Storage has a logical size (`storage_size_bytes >= 0`). For any valid View over that Storage, all addresses computed by the element access formula MUST lie within `[0, storage_size_bytes)` relative to the storage base.

### Device and Placement

Each Storage has:
- `device_kind`: CPU, CUDA, ROCm, Metal, WebGPU, etc.
- `device_id`: Integer identifier (0 for single-device systems)

Views are tied to exactly one Storage and thus one device. A single View MUST address memory on exactly one device.

Any change in `device_kind` or `device_id` requires data movement (copy) at the Storage level.

### Public API Exposure

- Safe, idiomatic bindings MAY expose only shape/dtype and hide strides/offset in their default surface.
- Strides/offset exposure MUST be behind an advanced/opt-in API, and all invariants (bounds, overflow, alignment) still apply in that path.
- Hiding strides in the default surface does not change the core representation; it only affects what the binding chooses to surface to users by default.

---

## Contiguity Predicates

### DENSE

Memory has no gaps. Formally: there exists a permutation pi of axes such that `|stride[pi[last]]| = dtype.size` and for each j from last-1 down to 0: `|stride[pi[j]]| = |stride[pi[j+1]]| * shape[pi[j+1]]`. Strides may be negative.

### C_CONTIGUOUS

DENSE with row-major axis order (pi = [0,1,...,rank-1]) and all strides positive. Innermost stride = dtype.size.

### F_CONTIGUOUS

DENSE with column-major axis order (pi = [rank-1,...,0]) and all strides positive. Outermost stride = dtype.size.

### RESHAPABLE

DENSE and all strides positive. This is the predicate for zero-copy reshape operations. Implementations MUST NOT allow zero-copy reshape unless RESHAPABLE is true.

**Why positive strides?** Positive strides are required so that reshaped layouts remain compatible with BLAS-style leading-dimension storage and frameworks that assume monotonically increasing addresses.

### WRITEABLE

API permission to mutate (promise, not capability). If base storage is read-only, all views MUST have WRITEABLE=false. A view MAY mark itself read-only even if storage is writeable.

### COVERS_STORAGE

Optimization hint indicating this view covers the entire storage region. True iff: offset=0, no slicing, view's shape matches storage allocation. False for any slice, alias, or view with non-zero offset.

**This is NOT NumPy's OWNDATA:**
- NumPy OWNDATA: "this array owns the underlying buffer (can free it)"
- Polyarray COVERS_STORAGE: "this view spans all of storage (no offset, no subset)"

Storage Adapter ALWAYS owns memory. COVERS_STORAGE=true does NOT mean "free on drop"—it's a geometric property of the view, not an ownership assertion.

### Zero-Length Dimensions

Zero-length dimensions are allowed. For arrays with `total_elements == 0`, DENSE/RESHAPABLE predicates may hold even when some strides are zero; reshape remains zero-copy.

### Zero Stride Semantics

| Condition | Meaning | Write Behavior |
|-----------|---------|----------------|
| `shape[k]=0` | Empty dimension, no elements | N/A (nothing to access) |
| `shape[k]>1 && stride[k]=0` | Broadcast | Read-only (writes invalid) |

---

## Zero-Copy Operations

| Operation | Formula | Zero-Copy? |
|-----------|---------|------------|
| **Slice** | `new_offset = offset + start * stride[axis]` | As view |
| **Transpose** | `new_shape[k] = old_shape[perm[k]]` | As view |
| **Reshape** (RESHAPABLE) | Recompute strides from new shape | Yes |
| **Reshape** (not RESHAPABLE) | N/A | No - must copy |
| **Broadcast** | `stride[broadcasted_dim] = 0` | As view |
| **Reverse** | `stride[axis] = -stride[axis]`, adjust offset | As view |

### View Creation Rules

**Slice (with step):**
```
precondition: valid index range, step != 0
new_offset: old_offset + start * stride[axis]
new_shape[axis]: ceil((stop - start) / step)  # or (stop - start + step - 1) / step for positive step
new_strides[axis]: old_stride[axis] * step
```

For `arr[start:stop:step]` on a single axis. Other axes unchanged. Step may be negative (combined with reverse).

**Transpose (axis permutation):**
```
precondition: perm is a valid permutation of [0, 1, ..., rank-1]
new_offset: unchanged
new_shape[k]: old_shape[perm[k]]
new_strides[k]: old_strides[perm[k]]
```

The common `.T` operation is shorthand for `transpose([rank-1, rank-2, ..., 0])` (reverse all axes). For 2D arrays this swaps rows and columns; for ND arrays it reverses the axis order entirely.

**Broadcast:**
```
precondition: compatible shapes (1 or N)
new_strides: 0 for dims where shape was 1
```

**Reverse (axis k):**
```
new_stride[k]: -old_stride[k]
new_offset: old_offset + max(0, shape[k] - 1) * old_stride[k]
new_shape: unchanged
```

For zero-length dimensions (`shape[k] = 0`), the offset adjustment is 0 since there are no elements to reverse.

---

## Broadcast Semantics

Broadcasting extends smaller dimensions to match larger ones by setting strides to zero. Multiple logical indices map to the same physical address.

**Write semantics:** Zero-stride dimensions are read-only. Writing to a broadcasted view where stride=0 is an invalid operation.

**Binding behavior:** For any view with `stride[k] = 0` and `shape[k] > 1`, direct in-place writes MUST be rejected as an invalid operation.

**Rationale:** Silent materialization (copying to a non-broadcasted buffer and writing there) would cause debugging nightmares: the user thinks they're writing to a broadcast view, but the original storage remains unchanged. This violates the principle of least surprise. Explicit rejection forces the user to decide whether they want `out = broadcasted.copy(); out[...] = value` or a different approach entirely.

**Relationship to aliasing:** A broadcasted view is a special case of self-aliasing (multiple logical indices → same physical address). The broadcast write prohibition is stricter than general aliasing rules: aliased writes produce unspecified results, but broadcast writes are invalid operations that MUST be rejected.

**See also:** [broadcasting.md](../metacompiler/broadcasting.md) for shape compatibility rules and element-wise operations.

---

## Aliasing

### Formal Definition

Two views alias iff their address sets intersect:

```
Address_set(view) = {base + offset + sum(i[k] * stride[k]) : 0 <= i[k] < shape[k]}
views_alias(A, B) = Address_set(A) intersection Address_set(B) != empty
```

### Aliasing Sources

- Overlapping slices: `A[:, 1:]` and `A[:, :-1]`
- Broadcast zero-strides: multiple indices map to same address
- Reverse views: different logical order, same physical cells
- Self-assignment: `A = A * B` where A and B overlap

### Single-Threaded Rule

For any mutating operation, if the output view aliases any input view, behavior is undefined unless that operation explicitly documents its aliasing semantics.

### Concurrency Rule

Concurrent writes to aliased regions produce undefined results. Concurrent reads of aliased regions are safe.

For languages with a data-race memory model (Rust, Java, Go, TypeScript with workers), concurrent unsynchronized writes to aliased regions constitute a data race in that language's memory model.

### Safe Binding Guarantee

Even when aliasing produces undefined/unspecified results, safe bindings MUST NOT exhibit memory-unsafe behavior (buffer overruns, use-after-free, corruption of unrelated memory). The result may be garbage, but garbage contained within array bounds.

---

## Canonical Form

### Normative Definition of `canonical(array)`

Returns array `B` such that:
- `B.shape == array.shape` (identical dimensions)
- `B.dtype == array.dtype` (identical element type)
- `B` is `C_CONTIGUOUS` (row-major, no gaps)
- `B.offset == 0` (starts at storage base)
- All `B.strides[k] > 0` (positive, computed from shape in C-order)
- `B[i] == array[i]` for all valid index tuples (elementwise equal)

**Behavior:**
- If `array` is already canonical, binding MAY return `array` itself (no copy)
- Otherwise, binding MUST allocate new storage and copy elements

**Zero-element arrays:** For arrays with `total_elements == 0` (any dimension is zero), `canonical()` returns an array with the same shape, C-contiguous strides computed normally from shape (e.g., shape `(0, 3)` → strides `(3*dtype.size, dtype.size)`), offset 0, and zero-byte storage. The "copy elements" step is vacuously satisfied. A binding MAY return the input unchanged if it already meets all canonical criteria.

All bindings MUST provide `canonical()` or equivalent.

---

## DLPack Mapping (Normative)

Polyarray's internal model maps to DLPack's DLTensor:

```
dl_tensor.data       = base_addr(pointer)   # Storage's base address
dl_tensor.device     = Storage.device_kind + device_id
dl_tensor.ndim       = rank
dl_tensor.shape[k]   = shape[k]
dl_tensor.strides[k] = strides[k] / dtype.size  # Elements, not bytes
dl_tensor.byte_offset = offset
dl_tensor.dtype      = encoded from dtype (code, bits, lanes)
```

### Requirements

- `dl_tensor.data` MUST equal `base_addr(pointer)` from the Storage
- `strides[k] % dtype.size == 0` (already an invariant) ensures clean division
- **Exporting:** Implementations MUST NOT put byte strides into DLTensor.strides
- **Importing:** Strides are in elements and MUST be multiplied by dtype.size to get byte strides
- Device info comes from Storage Adapter, not View
- **Stability requirement:** If a binding cannot produce a stable `base_addr(pointer)` for a storage (e.g., an opaque GC handle without raw address, or an ArrayBuffer that is not shared with the consumer), it MUST either canonicalize (copy) before export or reject the export with an error. Silent export of unstable addresses is forbidden.
- **Importing `storage_size_bytes`:** When importing from DLPack, `storage_size_bytes` is computed as the minimal required size: `byte_offset + max_extent * element_size`, where `max_extent` is derived from shape and strides. This assumes exactly sufficient backing storage for the described view. DLPack does not carry storage size information, so the conservative assumption is minimal required storage.

### Negative Strides

DLPack allows negative strides (int64), but many consumers assume non-negative.

**Normative requirement:** If a binding cannot statically determine that the downstream consumer supports negative strides, it MUST either:
1. Canonicalize the array first (call `canonical()`), or
2. Reject the export with an error

A binding MUST NOT silently export a negative-stride DLTensor to a consumer that expects monotonically increasing addresses.

**Rationale:** Silent export of negative strides causes "weird data" bugs that are difficult to diagnose. Failing fast or canonicalizing prevents interoperability surprises.

### Interop Surface (Normative)

- **Primary format:** DLPack is the normative interop surface.
- **Optional formats:** Language-native protocols (e.g., Python Buffer Protocol) are profile-level options. Using them does not change core invariants.
- **Export gate:** For any export path, if `base_addr` is unstable or the stride pattern cannot be represented safely by the consumer (negative strides with unknown support), the implementation MUST canonicalize or reject—never silently degrade.

---

## Reference Semantics (Normative Pseudocode)

All bindings MUST match these semantics for 1D access:

```python
def getitem_1d(array, idx: int64) -> element:
    """Get element at flat index (1D case)."""
    if idx < 0:
        idx += array.shape[0]
    if not (0 <= idx < array.shape[0]):
        raise IndexError("index out of bounds")
    byte_addr = array.offset + idx * array.strides[0]
    return load(array.pointer, byte_addr, array.dtype)

def setitem_1d(array, idx: int64, value):
    """Set element at flat index (1D case)."""
    if not array.WRITEABLE:
        raise RuntimeError("array is read-only")
    if array.strides[0] == 0 and array.shape[0] > 1:
        raise RuntimeError("cannot write to broadcasted view")
    if idx < 0:
        idx += array.shape[0]
    if not (0 <= idx < array.shape[0]):
        raise IndexError("index out of bounds")
    byte_addr = array.offset + idx * array.strides[0]
    store(array.pointer, byte_addr, value, array.dtype)
```

---

## Explicit Out-of-Scope (v1)

The following are NOT covered by Polyarray v1's memory model:

1. **Structured/compound dtypes:** All v1 dtypes are plain-old-data with fixed size and alignment.

2. **Device memory coherence:** The spec defines `device_kind` and `device_id` but makes NO guarantees about host/device synchronization.

3. **Non-trivially-copyable types:** Copy semantics assume bitwise copy is valid.

4. **Elementwise equality guarantees:** The spec does not define behavior for NaN comparison, subnormal handling, or floating-point reproducibility.

5. **Bit-packed dtypes:** All v1 dtypes have size >= 1 byte.

---

## Cross-References

- **Language-specific requirements:** See `memory-model-profiles.md`
- **Design rationale:** See `memory-model-rationale.md` (non-normative)
