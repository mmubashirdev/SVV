# Requirement Defect Register

Defects identified during requirements review of the Parcel Dispatch system.

| Defect ID | Req ID | Category | Severity | Description | Suggested Correction |
|-----------|--------|----------|----------|-------------|----------------------|
| DEF-01 | REQ-02 | Ambiguity | High | "Invalid" details are not defined — the check cannot be tested or automated. | Define rules: all mandatory fields non-empty, phone number 10–15 digits, parcel weight > 0. |
| DEF-02 | REQ-04 | Inconsistency | High | REQ-04 says dispatch requires "accepted" status, but the state model requires READY_FOR_DISPATCH (accepted + assigned). | Reword: dispatch allowed only when status = READY_FOR_DISPATCH. |
| DEF-03 | REQ-05 | Ambiguity | Medium | "Active" dispatch request is not defined anywhere in the requirements. | Define active = request status is not DISPATCHED. |
| DEF-04 | REQ-07 | Incompleteness | High | Does not specify what happens to parcels already assigned to an unavailable collection point. | Add: parcels in ACCEPTED or READY_FOR_DISPATCH assigned to the unavailable point must move to EXCEPTION. |

## Defect Summary

- Total defects found: 4
- High severity: 3 (DEF-01, DEF-02, DEF-04)
- Medium severity: 1 (DEF-03)
- Categories: 2 Ambiguity, 1 Inconsistency, 1 Incompleteness
