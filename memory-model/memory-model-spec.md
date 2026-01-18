# Polyarray Memory Model Specification

**Version:** 1.0
**Date:** 2025-12-08
**Status:** Released

---

## Overview

The Polyarray Memory Model defines how multi-dimensional arrays are represented and manipulated across all supported languages. At its core, every array is a Storage + View pair:

```
Storage = (pointer, storage_size_bytes, device_kind, device_id)
View    = (offset, shape, strides, dtype)
Array   = (Storage, View)
```

This representation enables zero-copy views, broadcasting, slicing, and transposition while allowing each language binding to provide memory safety guarantees appropriate to that language's capabilities.

---

## Specification Documents

The complete specification is organized into three documents:

### [memory-model-core.md](memory-model-core.md) - Core Specification (Normative)

The universal, language-agnostic specification. Defines:
- The 5-tuple representation and all invariants
- Element access formula
- View + Storage architecture
- Contiguity predicates (DENSE, C_CONTIGUOUS, F_CONTIGUOUS, RESHAPABLE)
- Zero-copy operations (slice, transpose, reshape, broadcast, reverse)
- Aliasing semantics and safety guarantees
- Canonical form definition
- DLPack mapping
- Reference semantics pseudocode

**All implementations MUST conform to this document.**

### [memory-model-profiles.md](memory-model-profiles.md) - Language Profiles (Normative)

Per-language requirements extending the core specification:
- Rust: Borrow checker integration, unsafe API boundaries
- Python: NumPy compatibility, exception handling
- Go: int64 requirements, View struct recommendation
- Java: Arena/MemorySession lifetime, packed metadata
- C: Caller responsibility, restrict annotations
- TypeScript: IEEE-754 safe integer limits, WASM boundaries

**Each language binding MUST conform to its profile.**

### [memory-model-rationale.md](memory-model-rationale.md) - Design Rationale (Non-Normative)

Design notes and commentary:
- The Safety/Performance/Simplicity trilemma
- Why signed byte strides
- Known risks (GC mismatch, WASM boundaries)
- BLAS stride requirements
- Implementation tiers (roadmap)
- Current gap analysis
- Open questions

**This document is informational. Implementers may skip it.**

---

## Quick Reference

| Concept | Location |
|---------|----------|
| Core tuple definition | memory-model-core.md |
| Invariants | memory-model-core.md |
| Element access formula | memory-model-core.md |
| Contiguity flags | memory-model-core.md |
| Zero-copy operations | memory-model-core.md |
| Aliasing rules | memory-model-core.md |
| `canonical()` definition | memory-model-core.md |
| DLPack mapping | memory-model-core.md |
| Language-specific MUST/SHOULD | memory-model-profiles.md |
| Numeric type constraints | memory-model-profiles.md |
| Error handling conventions | memory-model-profiles.md |
| Why these design choices | memory-model-rationale.md |
| Implementation roadmap | memory-model-rationale.md |

---

## Version History

- **v1.0** (2025-12-08): Initial release. Restructured from monolithic draft into layered specification.

---

*Synthesized from Claude's analysis + Q's analysis. Restructured for clarity and maintainability.*
