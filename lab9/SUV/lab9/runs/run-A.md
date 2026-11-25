# Checklist Run - Student A - Mubashir

**Reviewer:** Student A - Mubashir (dummy data)
**Checklist:** `checklist/v0.1.md`
**Document:** `srs/meditrack-srs.md`
**Mode:** Individual, no talking to partner
**Start time:** 2026-11-25 10:00
**End time:** 2026-11-25 10:29
**Duration:** 29 minutes

Key: **?** = I was unsure about this item.

| ID | Item | Answer | Evidence (requirement ID and reason for every No) | ? |
|----|------|--------|--------------------------------------------------|---|
| C-01 | Does every time-related requirement state an exact number or exact hours? | No | R-02, R-06, R-12: 'quickly', 'before', 'normal working hours' have no number. |  |
| C-02 | Does every quality requirement (for example 'secure', 'friendly') have a pass/fail measure? | No | R-08 'user-friendly' and R-09 'securely' have no measure. |  |
| C-03 | Is the document free of two requirements that contradict each other? | No | R-04 fixes 15 minutes but R-05 lets doctors choose 10 to 30. |  |
| C-04 | Does each requirement describe only one system action? | No | R-07 does two things: updates the schedule and notifies the receptionist. |  |
| C-05 | Does the document define when an appointment counts as 'active'? | No | R-11 uses 'active' and never defines it. |  |
| C-06 | Does every policy or document that a requirement points to appear inside the SRS? | No | R-13 points to 'clinic policy', which is not in the SRS. |  |
| C-07 | Does the document say what happens when two users request the same slot at the same moment? | No | R-03 says 'prevent' but gives no rule for two requests at once. |  |
| C-08 | Does the double-booking rule apply to bookings made by receptionists? | Yes | R-03 has no limit on who books, so it covers receptionists too. | ? |
| C-09 | Does the document name the channel (SMS, email or call) used for reminders? | No | R-06 does not say SMS, email or call. |  |
| C-10 | Does the document say what happens to the slot of a patient who does not attend? | No | No requirement covers a patient who does not attend. |  |
| C-11 | Does the document list which roles may read a patient's medical record? | No | R-09 says 'securely' but lists no roles. |  |
| C-12 | Does the document require a log of who opened each patient record? | No | R-09 only; no access log anywhere. | ? |
| C-13 | Does the document give patients a way to book without the internet? | Yes | R-10 lets receptionists book, so a patient can phone the clinic. | ? |
| C-14 | Does the document say how an emergency walk-in gets priority over booked patients? | No | R-10 only books walk-ins; no priority rule. |  |
| C-15 | Does the document state how many users must book at the same time on a Monday morning? | No | R-12 gives no number of users. |  |
| C-16 | Does the document let a patient move an appointment without cancelling it first? | No | R-07 only allows cancel; no reschedule. |  |
| C-17 | Does the document say how a doctor blocks time when unavailable? | No | R-05 and R-14 say nothing about leave or breaks. |  |
| C-18 | Does the document allow a receptionist to book an appointment for a walk-in patient? | Yes | R-10 allows receptionist booking for walk-ins. |  |
| C-19 | Does the document describe how the clinic administrator adds or removes a doctor? | No | No requirement for the administrator. |  |
| C-20 | Does any requirement mention the data protection officer? | No | The data protection officer is never mentioned. |  |

## Totals
Yes: 3 | No: 17 | N/A: 0 | Unsure (?): 3

## Notes to self
- C-08 and C-13 were hard. I answered Yes for both but I am not sure R-03 and R-10 mean what I think.
- C-12 might be implied by 'securely' in R-09, but I could not point to a sentence.
- Many items gave No. Next time add more items that can be answered Yes.
