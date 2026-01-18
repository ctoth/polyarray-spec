# Static Shape Arrays (Provisional)
**Version:** 0.1
**Status:** Draft

This note explores how Polyarray could offer **static-shape array types** in languages that can express them, while preserving the existing dynamic Array API and runtime semantics.

---

## Goals

- **Opt-in safety:** Static shapes are additive, not a replacement for dynamic arrays.
- **Zero-cost checks:** Shape constraints are enforced at compile time when possible.
- **Escape hatches:** Dynamic arrays remain the default and are always available.
- **Interoperability:** Static and dynamic arrays must interconvert with explicit, checked conversions.

Non-goals (v1):
- Make static-shape APIs mandatory.
- Require dependent types in every language.
- Promise full compile-time proof of shapes in languages without such features.

---

## Common Design Pattern (All Languages)

1. **Dynamic Array** remains the primary API: shapes are runtime values.
2. **Static Array** is an optional wrapper with shape encoded in types.
3. **Conversions are explicit:**
   - `DynArray` -> `StaticArray`: runtime check + error on mismatch
   - `StaticArray` -> `DynArray`: always safe, no copy required

This keeps the core memory model unchanged while letting power users opt into static guarantees.

---

## Rust

**Feasible, strong static layer.**

Possible shape encoding:
```rust
pub struct Array<T, const N: usize, const SHAPE: [usize; N]> {
    // storage + view
}
```

Compile-time enforcement via `const` bounds and helper traits:
```rust
pub trait IsTrue {}
pub struct Assert<const CHECK: bool>;
impl IsTrue for Assert<true> {}
```

Example:
```rust
fn matmul<T, const A: [usize; 2], const B: [usize; 2]>(
    a: Array<T, 2, A>,
    b: Array<T, 2, B>,
) -> Array<T, 2, [A[0], B[1]]>
where
    Assert<{ A[1] == B[0] }>: IsTrue,
{ /* ... */ }
```

Escape hatch:
```rust
impl<T, const N: usize, const S: [usize; N]> Array<T, N, S> {
    pub fn as_dyn(&self) -> DynArray<T> { /* ... */ }
}

impl<T> DynArray<T> {
    pub fn try_into_static<const N: usize, const S: [usize; N]>(
        self,
    ) -> Result<Array<T, N, S>, ShapeError> { /* ... */ }
}
```

Limitations:
- Const expression support is still evolving; some shape algebra is clunky.
- Full dependent typing is not available, but strong guarantees are possible.

---

## C++

**Feasible with templates + concepts; avoid template hell.**

Possible shape encoding:
```cpp
template <typename T, size_t... Dims>
struct Array;
```

Enforce constraints with `static_assert` and `requires`:
```cpp
template <typename A, typename B>
concept MatmulCompatible = (A::cols == B::rows);
```

Keep it minimal:
- Prefer `constexpr` checks over deep TMP.
- Use concepts to improve error messages.
- Keep dynamic array as default.

---

## Zig

**Excellent fit.**

Zig `comptime` lets shapes be true compile-time values:
```zig
fn Array(comptime T: type, comptime shape: []const usize) type { ... }
```

Constraints and kernel specialization are straightforward.
Dynamic escape hatch remains possible via runtime shape checks.

---

## Haskell (and similar)

**Strong approximation, not full dependent typing.**

With DataKinds + TypeLits:
```haskell
data Array (shape :: [Nat]) a
```

You can encode many shape constraints at compile time, but full runtime-to-type lifting is not automatic.
Still useful for static pipelines and compiler-verified APIs.

---

## Python

**Partial, best-effort static typing only.**

Possible approach:
- `Array[T, *Shape]` with `TypeVarTuple`
- `Literal` shapes when known
- `TypeGuard` helpers for runtime checks
- Generated overloads for `axis: Literal[0|1|2...]`

Example:
```python
def require_shape(
    a: Array[T, *S], shape: tuple[int, ...]
) -> TypeGuard[Array[T, Literal[2], Literal[3]]]: ...
```

Limitations:
- No automatic promotion of runtime integers into type-level literals.
- Static checking only helps when shapes are literals or guarded.

---

## TypeScript

**Similar to Python: partial, literal-based typing.**

Possible:
- `type Array<T, Shape extends readonly number[]>`
- Use tuple literals for known shapes
- Conditional types for axis reduction when `axis` is a literal

Limitations:
- Runtime values cannot become type-level tuple literals.
- Useful mainly for static pipelines and declared shapes.

---

## Java

**No value-level generics; static shapes require wrapper types or codegen.**

Options:
- Generate `Array2x3<T>`-style wrappers for fixed shapes
- Use annotation processors to build shape-specific APIs
- Keep dynamic array as default, provide `tryInto(Shape2x3)` checks

Trade-off: strong static checks only for a curated set of shapes.

---

## Go

**Rough without codegen, but not impossible.**

Go arrays include length in the type: `[N]T`, but `N` must be a compile-time constant and generics do not allow const parameters.

Practical options:
- **Codegen fixed shapes:** `Mat3x3`, `Mat4x4`, etc.
- **Domain-specific types:** e.g., `type Mat3x3 [3][3]float64`
- **Dynamic fallback:** conversions to/from `DynArray`

Result: static shapes are feasible only for a small, explicit set of sizes unless codegen is employed.

---

## Guidance

- Keep the dynamic API as the universal baseline.
- Offer static-shape layers only where the language makes it ergonomic.
- Provide explicit conversion helpers (`try_into_static`, `as_dyn`) everywhere.
- Treat static shapes as a power-user feature, not a required model.

---

## References

- `memory-model-core.md` (data representation and invariants)
- `reductions.md` (axis semantics and shape changes)
- `type-system.md` (dtype and method domains)
