# Task 3: Validation Checklist and Continuous Evidence

Actual results, run IDs and commits below are sample values; replace them with real pipeline data.

## Validation Checklist

| ID | Objective | Action / Condition | Expected Result | Actual Result | Evidence Ref | Status |
|----|-----------|--------------------|-----------------|---------------|--------------|--------|
| VC-01 | Create parcel request | Staff submits complete sender and recipient details | Request saved, status REQUESTED, response ≤ 3 s | As expected, 1.2 s | EV-01 | Pass |
| VC-02 | Incomplete details | Submit request with recipient address empty | Rejected ≤ 2 s, "recipient address" flagged, nothing saved | As expected | EV-02 | Pass |
| VC-03 | Accept parcel | Staff accepts a REQUESTED parcel | Status ACCEPTED ≤ 3 s | As expected | EV-03 | Pass |
| VC-04 | Dispatch before acceptance | Dispatch a REQUESTED parcel | Blocked ≤ 2 s with error, status unchanged | As expected | EV-04 | Pass |
| VC-05 | Duplicate active assignment | Assign a parcel that already has an active request | Second assignment rejected ≤ 2 s | As expected | EV-05 | Pass |
| VC-06 | Damaged parcel | Mark an assigned parcel as damaged, then try dispatch | Status EXCEPTION, exception recorded, dispatch blocked | As expected | EV-06 | Pass |
| VC-07 | Collection point unavailable | Set assigned collection point unavailable, then try dispatch | Exception recorded, dispatch blocked | As expected | EV-07 | Pass |
| VC-08 | Dispatch confirmation | Dispatch a READY_FOR_DISPATCH parcel | Status DISPATCHED, unique confirmation ID shown ≤ 5 s | As expected, 2.1 s | EV-08 | Pass |
| VC-09 | Unauthorised access | Create a request without logging in | Action rejected | As expected | EV-09 | Pass |

## CI Validation Sequence

| Stage | Purpose |
|-------|---------|
| 1. Code Checkout | Fetch the exact commit to be validated. |
| 2. Build | Confirm the code compiles and packages without errors. |
| 3. Automated Tests | Run the validation checks against the build. |
| 4. Report / Evidence Generation | Save results and logs as evidence for review. |

![CI pipeline](diagrams/ci_pipeline.png)

## Evidence Register

| Pipeline Run ID | Version / Commit | Validation Check | Result | Evidence / Log Ref | Approval Status |
|-----------------|------------------|------------------|--------|--------------------|-----------------|
| RUN-001 | v0.1.0 / a1b2c3d | VC-01, VC-02, VC-03 | Pass | logs/run-001.txt | Approved |
| RUN-002 | v0.1.0 / a1b2c3d | VC-04, VC-05 | Pass | logs/run-002.txt | Approved |
| RUN-003 | v0.1.1 / e4f5a6b | VC-06, VC-07 | Fail (VC-06) | logs/run-003.txt | Rejected |
| RUN-004 | v0.1.2 / c7d8e9f | VC-06, VC-07, VC-08, VC-09 | Pass | logs/run-004.txt | Approved |

## On Build or Test Failure
The pipeline stops, the run is marked Failed, the log is saved as evidence, approval is set to Rejected, and release is blocked. A defect is logged, the fix is committed, and the pipeline is re-run. Release proceeds only after a full passing run.
