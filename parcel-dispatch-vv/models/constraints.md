# System Constraints and Temporal Assertions

Formal constraints that the Parcel Dispatch system must satisfy at all times.

## System Constraints

| ID | Constraint | Formal Predicate |
|----|------------|-----------------|
| C1 | A parcel must be accepted before it can be dispatched. | `∀p: p.status = DISPATCHED ⇒ p.acceptedAt ≠ null` |
| C2 | No parcel may have more than one active dispatch assignment at a time. | `∀p: |{r : r.parcel = p ∧ active(r)}| ≤ 1` |
| C3 | A damaged parcel cannot be dispatched. | `∀p: p.damaged ⇒ p.status ≠ DISPATCHED` |
| C4 | Dispatch requires an available collection point. | `∀p: p.status = DISPATCHED ⇒ p.cp ≠ null ∧ available(p.cp)` |

## Temporal Assertions (LTL-style)

| ID | Assertion | Meaning |
|----|-----------|---------|
| A1 | `□ ( damaged(p) ⇒ status(p) ≠ DISPATCHED )` | At every point in time, a damaged parcel must not be in DISPATCHED state. |
| A2 | `□ ( status(p) = DISPATCHED ⇒ exactly one confirmation exists for p )` | Every dispatched parcel has exactly one unique confirmation record. |

## Counterexample: A1 Violation

A bug where `MarkDamaged` only sets `damaged = true` without changing status to EXCEPTION allows `DispatchParcel` to proceed on a damaged parcel, violating A1.

**Fix:** `MarkDamaged` must atomically set `damaged = true` **and** `status = EXCEPTION`. `DispatchParcel` must also explicitly check `damaged = false` as a precondition guard.
