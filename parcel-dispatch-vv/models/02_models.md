# Task 2: Formal Modeling and Behavioral Verification

## States
REQUESTED, ACCEPTED, READY_FOR_DISPATCH, DISPATCHED, EXCEPTION

![State diagram](diagrams/state_diagram.png)

## State-Transition Table

| Current State | Event / Condition | Next State | Action |
|---------------|-------------------|------------|--------|
| (none) | CreateRequest [details complete and valid] | REQUESTED | Save request |
| REQUESTED | AcceptParcel | ACCEPTED | Record acceptance time |
| ACCEPTED | AssignCollectionPoint [point available, no other active assignment] | READY_FOR_DISPATCH | Save assignment |
| READY_FOR_DISPATCH | DispatchParcel [not damaged, point available] | DISPATCHED | Issue confirmation |
| ACCEPTED / READY_FOR_DISPATCH | ReportDamage | EXCEPTION | Record exception, block dispatch |
| ACCEPTED / READY_FOR_DISPATCH | CollectionPointUnavailable | EXCEPTION | Record exception, block dispatch |
| EXCEPTION | ResolveException [not damaged, point available] | ACCEPTED | Clear exception, keep record |

## Valid Transitions
1. REQUESTED → ACCEPTED (AcceptParcel)
2. READY_FOR_DISPATCH → DISPATCHED (DispatchParcel)
3. READY_FOR_DISPATCH → EXCEPTION (ReportDamage)

## Invalid Transitions

| Transition | Why it must not be allowed |
|------------|----------------------------|
| REQUESTED → DISPATCHED | Parcel is not accepted or assigned (violates REQ-04, C1). |
| ACCEPTED → DISPATCHED | No collection point assigned yet (violates C4). |
| EXCEPTION → DISPATCHED | Damaged or unavailable-point parcel would be dispatched (violates C3). |
| DISPATCHED → ACCEPTED | Dispatched parcel could be re-assigned, creating a second active assignment (violates C2). |

## Operation Specification: DispatchParcel

| Item | Specification |
|------|---------------|
| Inputs | parcelId, staffId |
| Preconditions | staff logged in; parcel exists; status = READY_FOR_DISPATCH; damaged = false; collection point assigned and available; exactly one active assignment |
| Postconditions | status = DISPATCHED; confirmation issued with unique ID linked to parcelId; dispatch time recorded |

Hoare notation:
`{ loggedIn(staff) ∧ p.status = READY_FOR_DISPATCH ∧ ¬p.damaged ∧ available(p.cp) } DispatchParcel(p, staff) { p.status = DISPATCHED ∧ ∃! c ∈ Confirmation : c.parcel = p }`

![DispatchParcel sequence](diagrams/dispatch_sequence.png)

## System Constraints

| ID | Constraint | Predicate |
|----|------------|-----------|
| C1 | Parcel must be accepted before dispatch | ∀p: p.status = DISPATCHED ⇒ p.acceptedAt ≠ null |
| C2 | No two active dispatch assignments per parcel | ∀p: \|{r : r.parcel = p ∧ active(r)}\| ≤ 1 |
| C3 | Damaged parcel cannot be dispatched | ∀p: p.damaged ⇒ p.status ≠ DISPATCHED |
| C4 | Dispatch needs an available collection point | ∀p: p.status = DISPATCHED ⇒ p.cp ≠ null ∧ available(p.cp) at dispatch time |

## Assertions

- **A1:** □ ( damaged(p) ⇒ status(p) ≠ DISPATCHED )
- **A2:** □ ( status(p) = DISPATCHED ⇒ exactly one confirmation exists for p )

## Counterexample (A1 violated)

| Step | Action | Status | damaged |
|------|--------|--------|---------|
| 1 | CreateRequest(P1) | REQUESTED | false |
| 2 | AcceptParcel(P1) | ACCEPTED | false |
| 3 | AssignCollectionPoint(P1, CP1) | READY_FOR_DISPATCH | false |
| 4 | MarkDamaged(P1) (bug: flag set, status not changed) | READY_FOR_DISPATCH | true |
| 5 | DispatchParcel(P1) | DISPATCHED | true |

**What it reveals:** The dispatch check relied only on status. Damage handling must change status to EXCEPTION in the same step, and DispatchParcel must also check `damaged = false`.

![Counterexample trace](diagrams/counterexample_trace.png)
