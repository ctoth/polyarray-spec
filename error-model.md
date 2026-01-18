# Error Model

**Status:** Normative
**Version:** 0.9-candidate

This document defines how errors propagate through generated code - from backend failures to user-visible exceptions.

---

## Error Categories

Errors occur at different layers and have different causes:

| Category | Source | Example |
|----------|--------|---------|
| **Precondition** | User violated contract | Mismatched array lengths |
| **Creation** | Backend refused to create resource | FFTW plan creation failed |
| **Execution** | Backend operation failed | LAPACK returned info != 0 |
| **Destruction** | Cleanup failed | CUDA stream still capturing |
| **Resource** | System limits | Out of memory, no GPU |

---

## Protocol Validation Errors

Protocol validation occurs at the **start of enrichment** (Stage 2), before any derivations run. These are spec authoring errors, not runtime errors.

### Validation Rules

| Rule | Error |
|------|-------|
| Create-before-use | Handle used in Use/Configure phase before Create phase |
| Use-before-consume | Handle consumed before any Use phase |
| Single-consume | Handle consumed multiple times |
| Nested cleanup | Child handle destroyed after parent |
| Phase ordering | Phases not in valid lifecycle order |

### Error Collection

Protocol validation **collects all violations** before failing:

```python
def validate_protocol(protocol: dict) -> None:
    """Validate protocol well-formedness. Raises on any violations."""
    violations = []

    for handle in protocol.get("handles", []):
        if not has_create_phase(protocol, handle):
            violations.append(f"Handle '{handle['name']}': no Create phase")
        if consumed_before_used(protocol, handle):
            violations.append(f"Handle '{handle['name']}': consumed before use")
        # ... more checks ...

    if violations:
        raise ProtocolValidationError(
            f"Protocol '{protocol['name']}' has {len(violations)} violations:\n" +
            "\n".join(f"  - {v}" for v in violations)
        )
```

**Rationale:** Reporting all violations at once is better UX than fix-one-rerun cycles.

### Error Format

Protocol validation errors include:
- Protocol name
- Count of violations
- List of specific violations

They do NOT include:
- YAML line numbers (would require position-tracking YAML parser)
- Suggested fixes (nice-to-have, not MVP)

These may be added in future versions.

---

## The Error Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                      USER CODE                                   │
│                 try: arr.solve(b)                                │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    ARRAY LAYER                                   │
│  1. Check preconditions → PreconditionError                      │
│  2. Dispatch to wrapper                                          │
│  3. Convert wrapper errors → domain errors                       │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                  WRAPPER LAYER                                   │
│  1. Validate arguments (type, null)                              │
│  2. Call FFI                                                     │
│  3. Check return code → OperationError                           │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    FFI LAYER                                     │
│  Raw call, no error handling                                     │
│  Returns whatever backend returns                                │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                   BACKEND                                        │
│  info codes, null handles, errno, CUDA errors                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Error Types

**Authority note:** This document defines error *semantics* (categories, kinds, when they occur). Language-specific *rendering* (exception types, Result wrappers, error idioms) is defined in `substrates.md`. This separation keeps semantic knowledge in one place and rendering knowledge in another.

### Precondition Errors

Raised **before** calling the backend. User's fault.

```yaml
precondition_error:
  kind: enum
    - lengths_mismatch     # Array dimensions don't match
    - dtype_mismatch       # Incompatible data types
    - shape_invalid        # Not a matrix, not square, etc.
    - stride_invalid       # Non-contiguous when contiguous required
    - null_input           # Null pointer passed
    - use_after_destroy    # Handle already consumed
```

**Language rendering:** See `substrates.md` for language-specific error type mappings. The substrate's `errors.precondition_failed` template determines how precondition errors render.

**Rationale:** Precondition failures are bugs in the caller's code, not runtime conditions. Most languages treat these as non-recoverable (panic, assertion failure) rather than catchable exceptions.

### Creation Errors

Raised when `Create` phase fails. Backend's fault or resource issue.

```yaml
creation_error:
  kind: enum
    - null_handle          # Backend returned null
    - invalid_params       # Backend rejected parameters
    - out_of_memory        # Allocation failed
    - device_error         # GPU not available, etc.
```

**Language rendering:** See `substrates.md` for language-specific error type mappings. The substrate's `errors.creation_failed` template determines how creation errors render (Result types in Rust, exceptions in Python, error returns in Go).

### Execution Errors

Raised when `Use` phase fails. Usually backend-specific.

```yaml
execution_error:
  kind: enum
    - singular_matrix      # LAPACK: matrix is singular
    - convergence_failed   # Iterative method didn't converge
    - invalid_argument     # Backend rejected argument
    - numerical_error      # NaN, overflow, etc.
  info: int?               # Backend-specific error code
```

**LAPACK info codes:**

| info | Meaning |
|------|---------|
| 0 | Success |
| < 0 | Invalid argument at position -info |
| > 0 | Algorithm-specific (singular at row info, etc.) |

**Language rendering:** See `substrates.md` for language-specific error type mappings. The substrate's `errors.execution_failed` template determines how execution errors render. Note: LAPACK-specific errors (singular matrix, convergence failure) may use specialized exception types like Python's `LinAlgError`.

### Destruction Errors

Raised when `Consume` phase fails. Rare but possible (see protocol-algebra.md).

```yaml
destruction_error:
  kind: enum
    - resource_busy        # Stream still in use
    - double_free          # Already destroyed
    - backend_error        # Backend-specific failure
  policy: enum
    - ignore               # Log warning, continue (RAII default)
    - propagate            # Return error to caller (explicit destroy)
```

**Key insight:** RAII cleanup cannot propagate errors. If `Drop` fails, we log and continue. For callers who need to handle destruction errors, provide explicit `destroy_checked()` method.

---

## Spec Fields (Normative)

**Variant-level error model (for LAPACK/info-code patterns)**

| Field | Scope | Description |
|-------|-------|-------------|
| `error_model` | Variant | Error convention (`lapack_info`, `return_code`, `none`) |
| `info_param` | Variant | Name of the parameter carrying the info/return code (when applicable) |
| `info_meanings` | Variant | Mapping from info values/ranges to semantic kinds/messages |

**Protocol-phase failures (for Create/Consume/Use)**

| Field | Scope | Description |
|-------|-------|-------------|
| `may_fail` | Phase | Whether the phase can fail |
| `failure_mode` | Phase | Semantic category (`null_handle`, `info_code`, `device_error`, etc.) |
| `ignore_errors` | Phase | Whether RAII cleanup swallows errors (see protocol-algebra) |

**Method-level attachment**

- Methods inherit variant error models via `blas_op` and render substrate-specific error types/messages.
- View/predicate methods without variants cannot have backend errors; they only surface precondition errors.

**Requirements**

1. Every fallible variant MUST declare `error_model` and, if applicable, `info_param` + `info_meanings`.
2. No template may pattern-match on operation names to classify errors; all mappings come from `info_meanings` and phase fields.
3. Substrate configs MUST map each semantic error kind to rendered types/messages (see `substrates.md`).
4. Availability must mark bindings as `binding_limited` if they lack required error-handling capability (e.g., no `supports_output_params` for info pointers).

---

## Error Information

Every error should carry:

```yaml
error_info:
  category: string         # precondition, creation, execution, destruction
  kind: string             # Specific error type
  message: string          # Human-readable description
  location: string?        # Where in user code (if available)
  backend_info: int?       # Raw backend error code
  context: map?            # Additional structured data
```

**Example:**

```python
# Python
LinAlgError: Matrix is singular at row 3
  Operation: solve (dgesv)
  Backend: OpenBLAS
  Info code: 3
```

```rust
// Rust
ExecutionError::SingularMatrix { row: 3, operation: "solve", backend: "openblas" }
```

---

## Error Handling Patterns

### Pattern 1: Fail Fast (Preconditions)

```python
# Python - fail immediately on precondition violation
def dot(self, other):
    if self.shape != other.shape:
        raise ValueError(f"Shape mismatch: {self.shape} vs {other.shape}")
    # ... proceed
```

```rust
// Rust - panic on precondition (or debug_assert)
pub fn dot(&self, other: &Array) -> f64 {
    assert_eq!(self.len(), other.len(), "Length mismatch");
    // ... proceed
}
```

### Pattern 2: Result Types (Operations)

```rust
// Rust - Result for fallible operations
pub fn solve(&self, b: &mut Array) -> Result<(), LinAlgError> {
    let info = unsafe { dgesv_(...) };
    match info {
        0 => Ok(()),
        i if i < 0 => Err(LinAlgError::InvalidArgument(-i)),
        i => Err(LinAlgError::SingularMatrix(i)),
    }
}
```

```go
// Go - error return
func (a *Array) Solve(b *Array) error {
    info := C.dgesv_(...)
    if info != 0 {
        return &LinAlgError{Code: int(info)}
    }
    return nil
}
```

### Pattern 3: Exception Hierarchy (Python)

```python
class PolyArrayError(Exception):
    """Base class for all polyarray errors."""
    pass

class PreconditionError(PolyArrayError, ValueError):
    """Contract violation by caller."""
    pass

class LinAlgError(PolyArrayError):
    """Linear algebra operation failed."""
    def __init__(self, message, info=None, operation=None):
        super().__init__(message)
        self.info = info
        self.operation = operation

class SingularMatrixError(LinAlgError):
    """Matrix is singular."""
    pass

class ConvergenceError(LinAlgError):
    """Iterative method failed to converge."""
    pass
```

### Pattern 4: Error Codes (C-style)

For languages without exceptions or where performance matters:

```c
typedef enum {
    POLY_OK = 0,
    POLY_ERR_PRECONDITION = -1,
    POLY_ERR_SINGULAR = -2,
    POLY_ERR_MEMORY = -3,
    // ...
} poly_status_t;

poly_status_t poly_solve(poly_array_t* a, poly_array_t* b);
```

---

## Annotation Format

Errors are specified per-phase in protocol annotations:

```yaml
phases:
  - name: create
    type: Create
    handles: [Plan]
    may_fail: true
    failure_modes:
      - null_handle: "Plan creation failed"
      - out_of_memory: "Insufficient memory for plan"

  - name: execute
    type: Use
    handles: [Plan]
    may_fail: false  # Execute cannot fail once plan exists

  - name: destroy
    type: Consume
    handles: [Plan]
    may_fail: false
    ignore_errors: true  # RAII cleanup ignores errors
```

For LAPACK-style info codes:

```yaml
variants:
  dgesv:
    error_model: lapack_info
    info_param: info
    info_meanings:
      0: success
      negative: "Invalid argument at position {-info}"
      positive: "Matrix singular at row {info}"
```

### Info Code Flexibility

**Problem:** `info > 0` means different things for different routines:

| Routine | info > 0 Meaning |
|---------|------------------|
| `dgesv`, `dgetrf` | Matrix singular at factor row {info} |
| `dgeev` | QR algorithm failed to converge |
| `dsyev` | Eigenvalue computation failed at {info} |
| `dgesvd` | DBDSQR did not converge |
| `dgels` | Matrix rank deficient, rank = {info} |

**Solution:** Allow per-variant override with explicit error semantics:

```yaml
variants:
  dgesv:
    error_model: lapack_info
    info_meanings:
      0: success
      negative: { kind: invalid_argument, message: "Invalid argument at position {-info}" }
      positive: { kind: singular_matrix, message: "Matrix singular at row {info}" }

  dgeev:
    error_model: lapack_info
    info_meanings:
      0: success
      negative: { kind: invalid_argument }
      positive: { kind: convergence_failed, message: "QR algorithm failed to converge" }

  dgels:
    error_model: lapack_info
    info_meanings:
      0: success
      negative: { kind: invalid_argument }
      positive: { kind: rank_deficient, message: "Matrix is rank-deficient, rank = {info}" }
```

**Error kind enum (extended):**

```yaml
execution_error_kind:
  - singular_matrix       # dgesv, dgetrf, dpotrf
  - convergence_failed    # dgeev, dgesvd (iterative)
  - rank_deficient        # dgels (least squares)
  - not_positive_definite # dpotrf, dpotrs
  - ill_conditioned       # dgecon (condition number)
  - invalid_argument      # All routines, info < 0
  - numerical_error       # NaN/Inf in astype, overflow in strict mode
```

**numerical_error specifics:**

The `numerical_error` kind covers type conversion failures:
- NaN→int cast without `nan=` override (see type-promotion.md §NaN and Infinity Handling)
- Inf→int cast without `inf=` override
- Overflow in `strict` mode (`overflow_mode('strict')`)

Maps to language exceptions:
- Python: `ValueError`
- Rust: `NumericalError` variant
- Java: `ArithmeticException`

**Pattern matching for info values:**

```yaml
info_meanings:
  0: success
  negative: { kind: invalid_argument }
  # Specific positive values
  1-10: { kind: singular_matrix, message: "Singular at row {info}" }
  11-n: { kind: other_error, message: "Algorithm-specific failure" }
  # Or regex-style
  "1..=n": { kind: singular_matrix }  # Range 1 to n (matrix dimension)
```

This allows the generator to produce precise error messages without hardcoding operation-specific knowledge in templates.

---

## Generated Error Types

The generator creates language-appropriate error types. These examples are **illustrative**; the authoritative templates live in `substrates.md` under `errors.types`:

### Rust

```rust
#[derive(Debug, thiserror::Error)]
pub enum PolyError {
    #[error("Precondition failed: {0}")]
    Precondition(String),

    #[error("Creation failed: {0}")]
    Creation(#[from] CreationError),

    #[error("Operation failed: {0}")]
    Operation(#[from] OperationError),
}

#[derive(Debug, thiserror::Error)]
pub enum OperationError {
    #[error("Matrix is singular at row {row}")]
    SingularMatrix { row: i32 },

    #[error("Invalid argument {arg}")]
    InvalidArgument { arg: i32 },

    #[error("Convergence failed after {iterations} iterations")]
    ConvergenceFailed { iterations: i32 },
}
```

### Python

```python
# Generated in polyarray/errors.py
class PolyArrayError(Exception): ...
class PreconditionError(PolyArrayError, ValueError): ...
class CreationError(PolyArrayError, RuntimeError): ...
class LinAlgError(PolyArrayError): ...
class SingularMatrixError(LinAlgError): ...
```

### Go

```go
type PolyError struct {
    Category string
    Kind     string
    Message  string
    Info     int
}

func (e *PolyError) Error() string {
    return fmt.Sprintf("%s: %s", e.Category, e.Message)
}

var (
    ErrSingularMatrix = &PolyError{Category: "operation", Kind: "singular"}
    ErrInvalidArg     = &PolyError{Category: "precondition", Kind: "invalid_arg"}
)
```

---

## Language-Specific Exception Types

Type promotion and broadcasting errors use language built-in exceptions:

| Error | Python | Java | Rust | Go |
|-------|--------|------|------|-----|
| Dtype mismatch | `TypeError` | `IllegalArgumentException` | `panic!` or `Err` | `error` |
| Shape mismatch | `ValueError` | `IllegalArgumentException` | `Err` | `error` |
| Overflow (strict) | `OverflowError` | `ArithmeticException` | `Err` | `error` |
| NaN in cast | `ValueError` | `IllegalArgumentException` | `Err` | `error` |
| Index out of bounds | `IndexError` | `IndexOutOfBoundsException` | `panic!` | `panic` |

**Rationale:** Users catch built-in exceptions. Custom hierarchies add complexity without benefit for simple type/shape errors.

**Note:** Backend operation errors (singular matrix, convergence failure) use the custom hierarchy defined above. Type promotion errors use built-ins.

---

## Cross-References

- `protocol-algebra.md` - Phase types, may_fail, ignore_errors
- `facts.md` - Precondition facts
- `substrates.md` - Language-specific error idioms
- `composition.md` - Which layer handles which errors
- `type-promotion.md` - Type promotion error semantics
- `broadcasting.md` - Shape mismatch error semantics
