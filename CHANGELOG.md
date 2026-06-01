# CHANGELOG

All notable changes to CampanileOps are noted here. I try to keep this up to date.

---

## [2.4.1] - 2026-05-14

- Fixed a regression in the rope replacement interval calculator that was rounding duty-cycle estimates to the nearest whole month — this was silently breaking reminders for towers with non-standard ringing schedules (#1337). Sorry, this one slipped through.
- Patched the English Heritage consent filing export to stop including a blank `listingGrade` field when the tower is Grade I. The portal was rejecting submissions and I only found out because someone emailed me.
- Minor fixes.

---

## [2.4.0] - 2026-04-02

- Added support for multi-bell wear cycle tracking across full carillon installations (up to 77 bells). Previously the mechanism wear dashboard was really only usable for rings of twelve or fewer, which was embarrassing (#892).
- Structural assessment cadence reminders now distinguish between above-frame and below-frame inspections — stay-bar fatigue checks and headstock inspections are scheduled separately and show up differently in the timeline view.
- Reworked the National Register filing workflow so it pulls existing property boundary data rather than asking you to re-enter it every single time. This was long overdue.

---

## [2.3.2] - 2025-11-18

- Performance improvements.
- Fixed the PDF export for scheduled inspection reports — page breaks were landing in the middle of the clapper wear tables on longer assessments, which looked awful and apparently confused at least one diocese facilities manager (#441).
- The "last serviced" date field on the chiming mechanism form no longer accepts future dates. I have no idea how this wasn't caught earlier.

---

## [2.3.0] - 2025-09-03

- Initial support for Canadian and Australian heritage body filing templates (Heritage Canada and the Australian Heritage Council respectively). The field mappings are close but not identical to the English Heritage forms — flagged the known discrepancies in the docs.
- Rope log now tracks both material type and supplier alongside replacement date, which makes it easier to correlate wear rates across towers using different cordage. A few people had asked for this.
- Minor UI cleanup in the inspection scheduling calendar. Nothing dramatic, just things that had been bothering me for months.