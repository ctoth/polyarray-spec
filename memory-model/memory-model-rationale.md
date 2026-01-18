# Polyarray Memory Model: Design Rationale

**Version:** 1.0
**Status:** NON-NORMATIVE

---

**This document is NON-NORMATIVE.** It explains design decisions and trade-offs but does not define requirements. Implementers may skip this document; it is provided for context and future reference.

See `memory-model-core.md` for the normative specification.

---

## The Trilemma

Every language makes a trade-off between three competing concerns:

```
        Safety
         /\
        /  \
       /    \
      /      \
     /________\
Performance   Simplicity
```

| Language | Trade-off | How |
|----------|-----------|-----|
| **Rust** | Safety + Performance | Complex types, lifetimes |
| **Python** | Simplicity + Performance | Runtime checks, GIL |
| **Go** | Simplicity + Safety | Accepts some copies |
| **Java** | Performance + Safety | Arena lifetime, verbose |

**Design principle:** Polyarray doesn't fight this. Each binding is as safe as *that language can support*. The goal isn't to make every language act like NumPy. It's to make each language's Array as powerful as that language can safely support.

---

## Why Signed Byte Strides

**Sources:** NumPy, Rust ndarray

### Why Bytes (not elements) Internally

**Objection raised:** "Why not use element strides throughout? You already require `stride[k] % dtype.size == 0`. The conversion at every interop point is friction and a bug surface."

**Answer:** Byte strides are the ground truth. Element strides bake in an assumption about which dtype you're accessing through.

Consider viewing a complex128 array as 2× float64 (extracting real parts):
- Byte stride of 16 between complex elements
- View as float64 with byte stride 16 → every other float64 (real parts only)
- Element stride would be 2 (elements), but that's dtype-dependent

Byte strides also enable:
- Viewing interleaved RGB as separate R, G, B planes
- Structured array access patterns
- Any "reinterpret this memory region as a different type" operation

The invariant `stride[k] % dtype.size == 0` ensures the conversion to element strides is always clean when needed (DLPack export). The conversion is one line: `elem_stride = byte_stride / dtype.size`. This is not a significant bug surface.

**Why DLPack uses element strides:** DLPack's design assumes single-dtype access, which is the common case for tensor frameworks. The conversion at the DLPack boundary is explicit and documented.

**Decision:** Keep byte strides internally. The flexibility is worth the single conversion point at DLPack boundaries.

### Why Signed

- Enables negative indexing (`arr[::-1]`)
- Zero-copy reversal is a common operation
- Gonum's positive-only increments limit view capabilities

**Trade-off accepted:** Slightly more complex arithmetic in exchange for full view expressiveness.

---

## Why COVERS_STORAGE (not OWNDATA)

NumPy's `OWNDATA` means "this array owns the underlying buffer and is responsible for freeing it."

Polyarray's `COVERS_STORAGE` means "this view covers all of storage (no offset, no slicing)."

**Rationale:** In Polyarray's View + Storage architecture, Storage ALWAYS owns memory. The Storage Adapter handles allocation and deallocation. Views are always lightweight references with no ownership semantics.

The `COVERS_STORAGE` flag is an optimization hint: if true, the view spans the entire storage region and certain operations (like in-place mutation) may be faster.

**Why not OWNDATA?** Using NumPy's name with different semantics would be shipping known confusion as "compatibility." The semantics explicitly differ, so the name should too.

---

## Why Aliasing is "User's Problem"

**Source:** C, Rust (implicitly via borrow checker)

Detecting aliasing (`A = A * B`) is O(N) in Go/Python. For N-dimensional arrays with arbitrary strides, checking whether two address sets intersect requires iterating all valid indices or solving a complex constraint system.

**Decision:**
- Default: Fast path, no aliasing checks
- Optional: `.debug()` mode enables overlap checking
- Rust: Compile-time enforcement via borrow checker
- Other languages: May layer stronger guarantees per-binding

**The guarantee we DO make:** Safe bindings produce garbage, not memory corruption. Aliased writes may give undefined results, but those results are contained within array bounds.

---

## Known Risks

### 1. GC Mismatch (Cross-Language Views)

**Problem:** A view created in Python, passed to Java. Python GC frees the buffer while Java is still reading.

**Solution:** Storage Adapter must handle keep-alive. Java wrapper holds reference to Python object. Prevent premature collection.

**Implementation note:** This requires language-specific bridging code and careful attention to reference semantics across FFI boundaries.

### 2. Vector Special Case

**Problem:** Gonum has separate `Vector` struct. NumPy treats vectors as `shape=(N,)`.

**Decision:** Follow NumPy. Vector is 1D Array. Gonum bindings wrap to `mat.VecDense` on demand, accepting loss of negative stride capability in Go specifically.

**Trade-off:** Slightly less ergonomic Go API in exchange for uniform semantics across languages.

### 3. TypeScript/WASM Boundary

**Problem:** WASM linear memory and JS heap are separate address spaces. Data crossing this boundary requires copying.

**Nuance:** Within WASM + JS sharing the same ArrayBuffer, zero-copy views are possible. Copies are required at FFI boundaries crossing address spaces.

**Decision:** Accept copies at true address-space boundaries. Optimize copy paths, batch operations, document the limitation.

**Options for advanced users:**
- Keep arrays in WASM, only copy results
- SharedArrayBuffer (limited support, security concerns)
- Design APIs to minimize boundary crossings

---

## BLAS Stride Requirements

BLAS has limited stride support compared to Polyarray's general model:

| BLAS Level | Stride Support | Polyarray Strategy |
|------------|----------------|-------------------|
| Level 1 (vectors) | `incx`, `incy` - single stride per vector | Pass stride directly (works for any 1D view) |
| Level 2/3 (matrices) | `lda`, `ldb`, `ldc` - leading dimension only | Requires C or F contiguous with positive strides |

### For Non-Compliant Views

1. Copy to contiguous temp buffer before BLAS call
2. Execute BLAS operation
3. Copy back if result is in temp buffer
4. Bindings should do this automatically (not error)

**Important:** "Option C" (passing arbitrary stride patterns to BLAS) is NOT available for Level 2/3 operations. BLAS cannot accept general strided 2D views.

### Why This Matters

- BLAS requires monotonically forward strides
- A reversed array is DENSE but not C_CONTIGUOUS
- BLAS calls require a copy even though memory has no gaps
- The RESHAPABLE predicate captures what BLAS can actually accept

---

## Implementation Tiers

Recommended implementation order for new bindings:

### Tier 1: Foundation
1. Add stride metadata to Array structs (all languages)
2. Add offset field for view support
3. Track contiguity flags
4. Implement element access formula

### Tier 2: Basic Views
5. Slice views (highest ROI)
6. Transpose views (swap strides)
7. Contiguous reshape

### Tier 3: Advanced
8. Broadcasting (stride=0 pattern)
9. Non-contiguous detection and copy
10. Negative stride support (reverse views)

### Tier 4: Optimization
11. Packed metadata (Java, Go)
12. Memory pooling for hot paths
13. Debug mode with aliasing checks

### Tier 5: Interop
14. DLPack export (Python)
15. FFI stride passing (C, Rust)
16. WASM boundary optimization

---

## Current Polyarray Gap Analysis

| Language | Has Strides | Has Views | Has Offset | Gap |
|----------|-------------|-----------|------------|-----|
| Python | via numpy | via numpy | via numpy | Expose it |
| Rust | No | No | No | Major |
| Go | No | slices | No | Medium |
| Java | No | possible | No | Medium |
| C | No | possible | No | Medium |
| TypeScript | No | No | No | Zero-copy within buffer; copies at FFI |

**Priority recommendation:** Rust has the largest gap and would benefit most from stride support. Go and Java are medium effort with good payoff.

---

## Resolved Decisions (formerly Open Questions)

### 1. Public API Exposure of Strides/Offset

- **Decision:** Two-tier surface. Default, safe API MAY hide strides/offset; advanced/opt-in API MAY expose them (e.g., `as_strided` namespace/feature gate). Core invariants apply in both paths.
- **Implication:** Beginners get a simple surface; experts can build zero-copy views. All bindings must still enforce overflow/alignment/bounds when the advanced path is used.

### 2. Memory Alignment for SIMD

- **Decision:** Normative minimum is dtype alignment. Stronger alignment (32/64B) is an optional QoI hint, not a requirement.
- **Implication:** Portable interop is preserved; high-performance bindings can add opt-in aligned allocators without fragmenting the contract. Exports/canonicalization are defined relative to dtype alignment.

### 3. Interop Surface (DLPack vs Buffer Protocol)

- **Decision:** DLPack is the normative interop format. Language-native protocols (e.g., Python Buffer Protocol) are profile-level options.
- **Implication:** Cross-runtime behavior is consistent. If `base_addr` is unstable or negative strides cannot be proven supported, bindings must canonicalize or reject rather than silently degrade, regardless of interop surface.

### 4. Versioning Strategy

- **Decision:** Version core and profiles independently. Profiles may evolve with a “minimum core version” guard (e.g., rust-profile v1.1 requires core ≥1.0).
- **Implication:** Profiles can advance without forcing core bumps; generators negotiate compatibility up front. Profile changes cannot weaken core invariants.

---

## Design Commentary

### Why View + Storage Architecture

Separating the logical view from physical storage enables:
- Multiple views of same data (zero-copy slicing)
- Language-appropriate lifetime management
- Clear separation of concerns

The alternative (single object with embedded data) makes views expensive and cross-language interop harder.

### Why DLPack Over Custom Format

DLPack is the emerging standard for tensor exchange. PyTorch, JAX, CuPy, and many others support it. Using DLPack means Polyarray arrays can be consumed by the entire Python ML ecosystem with zero copies.

### Why Overflow is Explicitly Checked

Allowing overflow in address arithmetic leads to wrap-around bugs and potential security vulnerabilities. Explicit rejection of overflow-inducing arrays is safer and easier to reason about than modular arithmetic on addresses.

---

## Historical Notes

This specification synthesizes approaches from:
- **NumPy:** Stride semantics, contiguity flags, broadcasting
- **Rust ndarray:** Lifetime-safe view handling
- **Gonum:** Go-idiomatic matrix operations
- **ND4J:** Java packed metadata optimization
- **DLPack:** Cross-framework interop

The core insight is that all serious array libraries converge on the same representation. Polyarray makes this explicit and portable.

---

## Cross-References

- **Core specification:** See `memory-model-core.md`
- **Language profiles:** See `memory-model-profiles.md`
