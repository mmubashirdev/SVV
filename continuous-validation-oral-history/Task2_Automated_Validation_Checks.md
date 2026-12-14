# Task 2: Automated Validation Checks

| Quality attribute | Automated validation check | Expected result | Actual result | Pass/Fail |
|-------------------|----------------------------|-----------------|---------------|-----------|
| Functional correctness | Test publishing an unapproved interview. | Publication rejected. | Rejected. | Pass |
| Security | Search for private interviews. | Private records hidden. | Hidden. | Pass |
| Reliability | Submit interview with missing fields. | Validation error displayed. | Validation error displayed. | Pass |
| Performance | Run search with 10,000 records. | Response under 2 seconds. | 1.5 seconds. | Pass |
| Maintainability | Run static code analysis. | No critical issues. | 1 critical issue. | Fail |
| Usability | Test interview upload workflow. | Upload completes successfully. | Upload successful. | Pass |

> Actual results are illustrative; replace them with real CI pipeline results.
