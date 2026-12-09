# Parcel Dispatch — Verification & Validation Project

A complete V&V exercise for a parcel dispatch management system, covering requirements analysis, formal state modeling, behavioral verification, and continuous validation evidence.

## Folder Structure

```
parcel-dispatch-vv/
├── requirements/
│   └── 01_requirements.md      # System requirements, defect register, artifact register
├── models/
│   └── 02_models.md            # State-transition table, operation spec, constraints, assertions
├── validation/
│   └── 03_validation.md        # Validation checklist, CI pipeline stages, evidence register
├── diagrams/
│   ├── state_diagram.puml/.png         # 5-state parcel lifecycle diagram
│   ├── dispatch_sequence.puml/.png     # DispatchParcel operation sequence
│   ├── counterexample_trace.puml/.png  # A1 counterexample (damaged parcel dispatched)
│   └── ci_pipeline.puml/.png           # CI validation pipeline stages
└── logs/                        # Placeholder for pipeline run logs
```

## V&V Coverage

| Area | Artifact |
|------|----------|
| Requirements | REQ-01 to REQ-09, 4 defects logged (DEF-01 to DEF-04) |
| State Model | 5 states, 7 valid transitions, 4 invalid transitions blocked |
| Operation Spec | DispatchParcel — Hoare triple, pre/postconditions |
| Constraints | C1–C4 (formal predicates) |
| Temporal Assertions | A1, A2 (LTL-style) |
| Counterexample | A1 violation trace showing damaged-parcel dispatch bug |
| Validation | VC-01 to VC-09 checklist, 4 CI pipeline runs |

## Key Concepts Demonstrated

- **Requirements defect classification** — ambiguity, inconsistency, incompleteness
- **Formal state-transition modeling** — guards, actions, invalid path blocking
- **Operation specification** — Hoare notation pre/postconditions
- **System constraint formalization** — first-order predicates
- **Counterexample analysis** — model-checking style violation trace
- **Continuous validation** — CI pipeline stages and evidence register
