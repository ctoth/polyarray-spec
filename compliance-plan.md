# Broadcasting and Type Promotion Compliance Plan

Status: In progress

## Goals
- Implement broadcasting semantics and scalar-only type promotion as specified.
- Ensure templates and runtime enforce dtype rules, error messages, and preconditions.
- Add tests covering shape compatibility, promotion behavior, and edge cases.

## Phases
1) Spec and schema alignment
   - Add elementwise methods and flags in `spec/array.yml`.
   - Ensure `schema/types.yml` fields for `broadcast`, `array_or_scalar`,
     `dtype_override`, and new preconditions are exercised by spec.

2) Derivations and facts
   - Extend precondition derivations to accept `type` with inline args.
   - Add result metadata plumbing for `dtype_override`.
   - Add scalar-related method facts (`accepts_scalar`, `needs_dtype_check`,
     `scalar_cast_expr`) per `docs/metacompiler/type-promotion.md`.

3) Template implementation
   - Emit preconditions for `writeable`, `no_broadcast_writes`,
     and `broadcast_compatible`.
   - Generate elementwise loops based on `iteration_strategy`.
   - Implement array-vs-scalar dispatch for `array_or_scalar` parameters.
   - Respect `dtype_override` for result allocation and comparisons/division.

4) Runtime policies
   - Implement `astype` with NaN/inf handling and overflow modes.
   - Implement scalar promotion warnings for float overflow/underflow.
   - Provide overflow mode scoping API (thread-local in Python).

5) Tests
   - Unit tests for broadcast shape rules and stride-0 views.
   - Unit tests for dtype mismatch errors and scalar promotion.
   - Integration tests for elementwise ops and in-place rules.

## Immediate next actions
- Land precondition derivation and template support for broadcast-related checks.
- Add `dtype_override` to method result facts and template allocation path.
