# Checklist Run - Student B - Musa

**Reviewer:** Student B - Musa (dummy data)
**Checklist:** `checklist/v0.1.md`
**Document:** `srs/meditrack-srs.md`
**Mode:** Individual, no talking to partner
**Start time:** 2026-11-25 10:02
**End time:** 2026-11-25 10:31
**Duration:** 29 minutes

Key: **?** = I was unsure about this item.

| ID | Item | Answer | Evidence (requirement ID and reason for every No) | ? |
|----|------|--------|--------------------------------------------------|---|
| C-01 | Does every time-related requirement state an exact number or exact hours? | No | R-02 'quickly', R-06 'before', R-12 'normal working hours' have no numbers. |  |
| C-02 | Does every quality requirement (for example 'secure', 'friendly') have a pass/fail measure? | No | R-08 and R-09 use vague quality words. |  |
| C-03 | Is the document free of two requirements that contradict each other? | No | R-04 (always 15 min) clashes with R-05 (10 to 30 min). |  |
| C-04 | Does each requirement describe only one system action? | Yes | R-07 has one 'shall', so I counted one action. | ? |
| C-05 | Does the document define when an appointment counts as 'active'? | Yes | R-11 'active' seems to mean not cancelled. | ? |
| C-06 | Does every policy or document that a requirement points to appear inside the SRS? | N/A | R-13 is about payments, not booking; the policy is outside the system. | ? |
| C-07 | Does the document say what happens when two users request the same slot at the same moment? | No | R-03 gives no rule for simultaneous requests. |  |
| C-08 | Does the double-booking rule apply to bookings made by receptionists? | No | R-03 sits next to online booking and R-10 does not repeat the rule. | ? |
| C-09 | Does the document name the channel (SMS, email or call) used for reminders? | No | R-06 names no channel. |  |
| C-10 | Does the document say what happens to the slot of a patient who does not attend? | No | Nothing about no-shows. |  |
| C-11 | Does the document list which roles may read a patient's medical record? | No | R-09 lists no roles. |  |
| C-12 | Does the document require a log of who opened each patient record? | No | No access log requirement. |  |
| C-13 | Does the document give patients a way to book without the internet? | No | R-01 is online only; R-10 is only for walk-ins already in the clinic. |  |
| C-14 | Does the document say how an emergency walk-in gets priority over booked patients? | No | R-10 has no emergency priority. |  |
| C-15 | Does the document state how many users must book at the same time on a Monday morning? | No | R-12 has no user numbers. |  |
| C-16 | Does the document let a patient move an appointment without cancelling it first? | No | R-07 covers cancel only. |  |
| C-17 | Does the document say how a doctor blocks time when unavailable? | No | R-14 is a daily view only; no blocking time. |  |
| C-18 | Does the document allow a receptionist to book an appointment for a walk-in patient? | Yes | R-10. |  |
| C-19 | Does the document describe how the clinic administrator adds or removes a doctor? | No | No administrator requirement. |  |
| C-20 | Does any requirement mention the data protection officer? | No | No mention of the data protection officer. |  |

## Totals
Yes: 3 | No: 16 | N/A: 1 | Unsure (?): 4

## Notes to self
- C-04 and C-05 felt unclear. I read them quickly and may have been too kind to R-07 and R-11.
- C-06 felt like it did not apply to R-13 because payments are not part of booking, so I wrote N/A.
- C-08 depends on how R-03 and R-10 are read together.
