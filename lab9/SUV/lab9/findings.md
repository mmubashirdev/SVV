# Findings - MediTrack SRS Review (CityCare Clinic)

**Reviewers:** Mubashir (Student A) and Musa (Student B) - dummy data
**Joint session:** 2026-11-25, 10:45 to 11:05 (20 minutes)
**Inputs:** `runs/run-A.md`, `runs/run-B.md`, `checklist/v0.1.md`

## 1. Comparison of the two runs
| Measure | Value |
|---------|-------|
| Items answered | 20 |
| Same answer from A and B | 15 |
| Different answer | 5 (C-04, C-05, C-06, C-08, C-13) |
| Agreement | 75% |
| Items either of us marked "?" | C-04, C-05, C-06, C-08, C-12, C-13 |

## 2. Contradictions between our runs and how we resolved them
| Item | A | B | Agreed answer | Reason |
|------|---|---|---------------|--------|
| C-04 One action per requirement | No | Yes ? | **No** | R-07 has two actions (update schedule, notify receptionist). Each could fail on its own, so counting "shall" is not enough. |
| C-05 'active' defined | No | Yes ? | **No** | Not defined anywhere. Cancelled, past or no-show appointments could all be read as not active, so two testers would get different results. |
| C-06 External policy included | No | N/A ? | **No** | R-13 is inside this SRS, so the item applies. The clinic policy is not attached, so the requirement cannot be tested. |
| C-08 Rule covers receptionists | Yes ? | No ? | **Yes** | R-03 says "the system" with no limit on who books. We still log the unclear wording as finding F-03. |
| C-13 Booking without internet | Yes ? | No | **No** | R-10 covers walk-ins who are already at the clinic. It does not give a phone route. A withdrew his Yes. |

## 3. Contradictions and conflicts inside the SRS, and the proposed fix
| Between | Problem | Proposed resolution |
|---------|---------|---------------------|
| R-04 and R-05 | Fixed 15 minutes versus doctor choice of 10 to 30 minutes. | Delete R-04. Rewrite R-05: "Default length is 15 minutes; a doctor may set 10 to 30 minutes in 5-minute steps." |
| R-03 and R-10 | Double bookings are forbidden, but walk-ins (especially emergencies) may need a slot when none is free. | Add a rule: emergency walk-ins are placed in a separate "emergency" queue that does not break R-03. |
| R-01 and R-08 | Online-only booking cannot serve "all age groups". | Add a phone-booking route through receptionists, plus accessibility rules. |
| R-07 and R-03 | "Cancel at any time" includes after the appointment has started, which can leave a slot wrongly open or closed. | Set a cut-off (for example up to 2 hours before) and say when the slot becomes free. |

## 4. Final list of real problems
| ID | Req | Problem | Severity | Checklist items | Suggested fix |
|----|-----|---------|----------|-----------------|---------------|
| F-01 | R-04, R-05 | Contradiction on appointment length. | High | C-03 | See section 3. |
| F-02 | R-02 | "Quickly" has no number or unit. | High | C-01 | "95% of booking requests complete within 2 seconds." |
| F-03 | R-03 | Gives no method for simultaneous requests and is unclear about receptionist bookings. | High | C-07, C-08 | State that a slot is locked on first confirmed request and the second user sees an error. |
| F-04 | R-06 | No timing, no channel. Forgotten appointments are the clinic's cost worry. | High | C-01, C-09 | "SMS reminder 24 hours and 2 hours before the appointment." |
| F-05 | R-07 | Two actions in one requirement; no patient confirmation; "any time" is vague. | Medium | C-04 | Split into three requirements with a cut-off time. |
| F-06 | R-08 | "User-friendly" cannot be tested; nothing for elderly patients. | High | C-02, C-13 | Name an accessibility standard (for example WCAG 2.1 AA) and a minimum text size. |
| F-07 | R-09 | "Securely" is vague; no roles, no access log. | High | C-02, C-11, C-12 | List roles that can read records; require an audit log; require encryption. |
| F-08 | R-10 | Walk-ins can be booked, but emergencies get no priority. | High | C-14 | Add an emergency flag that moves the patient to the front. |
| F-09 | R-11 | "Active" is undefined; nothing says what happens at the 4th booking. | Medium | C-05 | Define active; show a clear error at the limit. |
| F-10 | R-12 | "Normal working hours" has no hours; no Monday-morning load figure. | High | C-01, C-15 | Give exact hours and a user number, for example 50 users at once on Monday 08:00-11:00. |
| F-11 | R-13 | Payments are not described anywhere else; policy is not attached. | Medium | C-06 | Remove from this SRS or attach the policy. |
| F-12 | R-14 | Daily view only; no leave or breaks for doctors. | Medium | C-17 | Add weekly view and a way to block time. |
| F-13 | Missing | No requirements for the clinic administrator or the data protection officer. | High | C-19, C-20 | Add account management for the administrator and audit-log access for the officer. |
| F-14 | Missing | No phone or non-internet route for patients. | High | C-13 | Receptionists can book on behalf of patients by phone. |
| F-15 | Missing | No rule for no-shows or for moving an appointment. | Medium | C-10, C-16 | Add reschedule and a no-show rule that frees the slot. |

## 5. Improvements for checklist v0.2
- C-04: reword to "Does each requirement contain a single 'shall' and a single action?" because our two runs read it differently.
- C-05: add a short note on what to look for (a definition sentence) so the answer is not a matter of opinion.
- C-08: make it more specific by naming R-03 and R-10 so it cannot be answered from memory.
- C-12: hard to prove either way; consider replacing it with "Does the document name who can export patient data?".
- Add one or two items that can be answered Yes, so the checklist shows what the SRS does well.
- Most items returned No. That fits this weak SRS, but a good checklist should also work on a better one.
