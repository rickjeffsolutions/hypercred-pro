# CHANGELOG

All notable changes to HyperCred Pro will be noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-05-09

- Hotfix for the UHMS accreditation packet generator duplicating the hyperbaric physician supervisor signature block when a facility had more than one chamber listed (#1421). Was a nasty one, sorry to anyone who caught it during an actual audit window.
- Fixed an edge case where CMS conditions of coverage alerts weren't firing for wound care centers that had migrated from the legacy org structure before v2.3 (#1418)
- Performance improvements

---

## [2.4.0] - 2026-04-14

- Overhauled the escalating alert logic for ACLS/BLS cert expirations — you can now configure separate escalation ladders per role (dive tech vs. hyperbaric nurse vs. medical director) instead of everyone getting the same 90/60/30-day cadence (#1387). This was a long time coming.
- Added bulk import for state licensure records via CSV; the parser now handles the weird date formats that Florida and Texas both insist on using (#1341)
- The compliance dashboard finally shows a "days since last audit" counter at the facility level. Small thing but I kept getting asked for it.
- Minor fixes

---

## [2.2.3] - 2026-01-28

- Patched a permissions issue where facility coordinators could inadvertently view dive tech credential records outside their assigned chamber network (#892). Flagged by a user, appreciate the report.
- Improved treatment protocol certification tracking for multiplace vs. monoplace chamber distinctions — these were getting flattened in the renewal reminder view and causing confusion (#901)
- Performance improvements

---

## [2.1.0] - 2025-08-03

- Major rework of the NFPA 99 and Title 22 compliance checklist engine. State-specific requirement sets are now versioned independently so I can push regulatory updates without shipping a full release (#441). This should make things a lot less painful going forward.
- Added support for tracking tender certifications separately from the primary dive tech credential chain — apparently this distinction matters a lot more than I realized for UHMS audits (#498)
- The auto-generated compliance packet now includes a consolidated staff credential matrix sorted by expiration date. Several facilities asked for exactly this format and it wasn't hard to add.