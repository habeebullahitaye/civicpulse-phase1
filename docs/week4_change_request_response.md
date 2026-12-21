# Week 4 Change Request Response — Storm-Day SLA Reporting

**Project:** CivicPulse Phase 1: Data Foundation and Service Analytics  
**Client:** Vidarbha Urja Vitaran Limited (VUVL)  
**Client contact:** Prakash Deshmukh  
**Prepared:** 21 December 2026  
**Status:** Prepared for formal submission; implementation is pending receipt and confirmation of the four storm dates and affected subdivisions.

---

## 1. Change request summary

The client requested that, from January, complaints recorded during officially declared storm days should be reported separately and excluded from the standard service-level agreement (SLA) calculation.

The requested reporting should preserve the existing review figures and display the storm-adjusted results alongside them. The original figures must remain available for comparison and auditability.

## 2. Proposed change

Once the client supplies and confirms the four declared storm dates and the affected subdivisions:

1. Identify complaints that fall within the confirmed storm dates and affected subdivisions.
2. Classify those records as storm-day complaints for reporting.
3. Exclude only the confirmed storm-day complaints from the adjusted standard-SLA denominator and related within/outside-SLA calculations.
4. Report the storm-day complaints separately.
5. Display the original, unadjusted figures alongside the adjusted figures so that the effect of the change is transparent.

The change affects SLA eligibility, the count of complaints within and outside the SLA, and the resulting SLA compliance percentage. It may also affect the Urban/Rural SLA views and monthly performance summaries.

**Scope control:** This change must not overwrite or replace the original review figures. The adjusted figures are an additional view, not a retrospective alteration of the original results.

## 3. Estimated effort

**Estimated effort: two working days after receipt and confirmation of all four storm dates and the affected subdivisions.**

| Work period | Planned activities |
|---|---|
| Day 1 | Review the supplied dates and subdivision list; map them to source records; implement the storm-day classification and adjusted SLA calculations. |
| Day 2 | Reconcile affected and excluded records; validate the adjusted calculations; check exceptions; update the relevant dashboard views and supporting documentation. |

This estimate begins only when the required dates and subdivision information are received in a usable and confirmed form. It does not include additional time that may be needed to resolve incomplete or ambiguous client information.

## 4. Risk assessment

**Overall risk: Medium.**

The main risks are:

- **Overlapping planned shutdowns:** a complaint may fall within both a declared storm period and a planned shutdown. The applicable treatment must be checked against the agreed business rules rather than assumed.
- **Subdivision-name mismatches:** names supplied by the client may not match the names or spelling used in the source data.
- **Incomplete or ambiguous information:** missing dates, unclear date boundaries, or an incomplete subdivision list could cause records to be classified incorrectly.
- **Incorrect exclusions:** excluding records that are not within the confirmed storm dates and affected subdivisions could distort the adjusted SLA results.

### Risk controls

- Validate the supplied dates and subdivision names against the source records before applying exclusions.
- Identify and separately flag overlaps with planned shutdowns for review.
- Do not automatically exclude unmatched, ambiguous, or uncertain records. List them for client clarification.
- Reconcile the number of records classified as storm-day complaints against the source data.
- Confirm that only eligible, confirmed storm-day complaints are excluded from the adjusted SLA calculation.
- Retain the original figures and make the adjustment traceable.

## 5. Validation approach

The change will be checked using the following steps:

1. Confirm that the four dates and affected subdivisions match the client's supplied information.
2. Identify the source records meeting both the confirmed date and subdivision criteria.
3. Review records that overlap with planned shutdowns and flag them for clarification where the rule is uncertain.
4. List unmatched subdivision names and records with ambiguous or incomplete information.
5. Reconcile the number of records classified as storm-day complaints with the source records.
6. Recalculate the adjusted SLA denominator, within-SLA count, outside-SLA count, and compliance percentage.
7. Verify that the original review figures remain unchanged and are displayed beside the adjusted figures.
8. Check the relevant dashboard views and document any unresolved exceptions.

## 6. Dependencies and current status

The implementation is currently dependent on receiving the following information from the client:

- The four declared storm dates.
- The subdivisions covered by each declared storm date, or a confirmed list of affected subdivisions.

As at **21 December 2026**, these details have not yet been made available to me in a form that I can use to implement and validate the adjustment. The full original change-request message in the Team Workspace Client tab has also been inaccessible to me.

I have sought clarification through the available project communication channels and raised the access and information issue in the project Questions section. Until the required information is received and confirmed, I can prepare the implementation approach but cannot reliably identify the affected records or calculate the storm-adjusted SLA figures.

## 7. Proposed delivery commitment

I am ready to complete the implementation and validation within **two working days of receiving the confirmed dates and affected subdivisions**, subject to the information being sufficiently clear to map to the source records.

Any unmatched subdivision names, ambiguous records, or overlaps requiring a business-rule decision will be documented and referred for clarification rather than silently excluded.

---

## 8. Short response for the client

**What changes:** Introduce storm-day classification so complaints recorded during the four confirmed declared storm dates and affected subdivisions are reported separately and excluded from the adjusted standard-SLA calculations. The original review figures will remain unchanged and be shown alongside the adjusted results.

**Effort:** Two working days after receipt and confirmation of the four storm dates and affected subdivisions.

**Risk:** Medium. Overlaps with planned shutdowns, subdivision-name mismatches, or incomplete information could cause misclassification. These records will be checked and ambiguous or unmatched cases flagged for clarification rather than automatically excluded.

---

**Document status:** This is a prepared response and implementation plan. It is not evidence that the response has been formally delivered to or acknowledged by the client, and it does not claim that the storm-day adjustment has been implemented.
