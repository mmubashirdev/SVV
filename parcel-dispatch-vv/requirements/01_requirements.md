# Task 1: Requirements and Verification Artifacts

## System Requirements

| ID | Requirement |
|----|-------------|
| REQ-01 | A logged-in staff member shall create a parcel dispatch request with sender and recipient details; the system shall respond within 3 seconds and set status to REQUESTED. |
| REQ-02 | The system shall reject a request with missing or invalid details within 2 seconds and list the faulty fields. |
| REQ-03 | Staff shall accept a REQUESTED parcel; the system shall set status to ACCEPTED within 3 seconds. |
| REQ-04 | The system shall block dispatch of a parcel that has not been accepted and return an error within 2 seconds. |
| REQ-05 | The system shall reject assignment of a parcel that already has an active dispatch request within 2 seconds. |
| REQ-06 | If a parcel is marked damaged, the system shall record the exception and block dispatch within 5 seconds. |
| REQ-07 | If a collection point becomes unavailable, the system shall record the exception and prevent dispatch within 5 seconds. |
| REQ-08 | On successful dispatch, the system shall issue a dispatch confirmation with a unique ID within 5 seconds. |
| REQ-09 | The system shall reject any create, accept, assign or dispatch action from a user who is not a logged-in registered staff member. |

## Requirement Defects

| Defect ID | Req ID | Description | Category | Severity | Suggested Correction |
|-----------|--------|-------------|----------|----------|----------------------|
| DEF-01 | REQ-02 | "Invalid" details are not defined, so the check cannot be tested. | Ambiguity | High | Define rules: all mandatory fields non-empty, phone number 10-15 digits, parcel weight > 0. |
| DEF-02 | REQ-04 | Says dispatch needs "accepted", but the state model requires READY_FOR_DISPATCH (accepted and assigned). | Inconsistency | High | Reword: dispatch allowed only from READY_FOR_DISPATCH. |
| DEF-03 | REQ-05 | "Active" dispatch request is not defined. | Ambiguity | Medium | Active = request status is not DISPATCHED. |
| DEF-04 | REQ-07 | Does not say what happens to parcels already assigned to the unavailable collection point. | Incompleteness | High | Add: assigned parcels in ACCEPTED/READY_FOR_DISPATCH move to EXCEPTION. |

## Verification Artifact Register

| Artifact ID | Name | Version | Owner | Status | Change Description |
|-------------|------|---------|-------|--------|--------------------|
| ART-01 | Requirements Document | 0.2 | V&V Analyst | Reviewed | Added response times; DEF-01 to DEF-04 logged. |
| ART-02 | State Model (state_diagram.puml) | 0.1 | V&V Modeler | Draft | Initial 5-state model. |
| ART-03 | Operation Spec and Constraints | 0.1 | V&V Modeler | Draft | DispatchParcel spec, C1-C4, A1-A2 added. |
| ART-04 | Validation Checklist | 0.1 | V&V Tester | Draft | 9 user-perspective checks added. |
| ART-05 | Verification Log / Evidence Register | 0.1 | V&V Lead | Draft | Pipeline evidence entries added. |
