# Weekly Project Progress

## Capstone 5 - From Case to Claim

**Group:** 502  
**Team Members:** Anin, Esly, Dwina

This log tracks assignment activities. A status of **Completed** must be supported by a repository artifact and a review/verification record. Where the repository does not yet contain that evidence, the task is marked **Needs evidence** rather than assumed complete.

---

## Week 9 - Clinical Coding and AI Coding Audit

| No. | Activity | Responsible member (current working area) | Status |
|---|---|---|---|
| 1 | ICD-10 diagnosis coding | Esly | Needs evidence |
| 2 | ICD-9-CM procedure coding | Esly | Needs evidence |
| 3 | SNOMED CT mapping | Anin | Pending |
| 4 | KFA medication mapping | Anin | Pending |
| 5 | LOINC laboratory mapping | Anin | Pending |
| 6 | AI coding results preparation | Dwina | In Progress - verify artifact |
| 7 | Manual vs AI coding comparison | Dwina | In Progress - verify artifact |
| 8 | Coding audit documentation | All members | Needs evidence |

### Required evidence to add

- Coding workbook/results for all ten cases.
- Evidence that each case was coded independently by two students, with disagreements documented.
- ICD-10 source URL for each diagnosis code, verified using the required WHO ICD-10 browser (not ICD-10-CM).
- ICD-9-CM procedure-code sources and rationale.
- SNOMED CT concept ID, preferred term, semantic tag, and parent for mapped concepts.
- KFA code, name, form, route, and dose for each drug.
- LOINC code, long name, specimen, and unit for each laboratory item.
- AI output, manual comparison, correction, source verification, and audit report.
- Individual worklog entries for each member.

Do not mark these items complete until the evidence exists and has been reviewed.

---

## Week 10 - Mini-EMR and FHIR Interoperability

| No. | Activity | Responsible member (current working area) | Status |
|---|---|---|---|
| 1 | Mini-PRD preparation | Esly | In Progress - verify artifact |
| 2 | Functional requirements | Esly | In Progress - verify artifact |
| 3 | Non-functional requirements | Esly | In Progress - verify artifact |
| 4 | Data model and data dictionary | Dwina | In Progress - verify artifact |
| 5 | FHIR resource mapping | Dwina | In Progress - verify artifact |
| 6 | Terminology integration review | Anin | In Progress - verify artifact |
| 7 | FHIR Bundle preparation | Dwina | In Progress - verify artifact |
| 8 | FHIR validation | Dwina | In Progress - verify artifact |
| 9 | Server request and response documentation | All members | In Progress - verify artifact |
| 10 | Integration testing and reporting | All members | In Progress - verify artifact |

### Required evidence to add

- Mini-PRD and functional/non-functional requirements.
- Data model and data dictionary.
- FHIR resource mapping and Bundle examples.
- Validation output, including errors and corrections.
- Server request/response logs and integration-test report.
- Updated AGENTS.md with actual technology stack and verified run/test instructions.
- Evidence that a second team member can install and run the application.

---

## Week 11 - Mini-EMR Implementation

Track evidence for:
- Login and role access.
- Case entry.
- Code checks that accept only codes in the approved workbook.
- FHIR export.
- Immutable audit trail recording who changed what, old value, new value, and when.
- Seed data for all ten fictional cases.
- Automated tests and a second-member installation/run check.

Status: **Not yet verified in this progress log.** Add links to implementation files, test output, and reviewer confirmation before marking individual items complete.

---

## Week 12 - Server Exchange, Claims, and Security

Track evidence for:
- Current access documentation and secrets kept in local environment variables.
- Manual send of case 01 and request/reply log at `logs/server/manual_case01.json`.
- Request/response evidence for all ten cases, including IDs.
- Two intentionally invalid FHIR Bundles and their recorded validation errors.
- INA-CBG source review, including applicable regulation, hospital class, region, tariff structure, and at least three sources with source-quality ratings.
- `claims/claim_sheet.csv` with proposed CBG/severity, rationale, tariff estimate, confidence, and sources.
- At least five completeness/rejection rules in `claims/rules.md`.
- Full repository and Git-history secret scan, with results and remediation documented.

Status: **Not yet verified in this progress log.** Do not fabricate server logs, tariff figures, scan results, or validation evidence.

---

## Status Definitions

- **Pending:** Work has not started or no work evidence has been recorded.
- **In Progress:** Work is underway; the output is not ready for review.
- **Needs evidence:** A completion claim exists or work is reported, but the required artifact/review evidence is not present in the repository.
- **Under Review:** The artifact exists and is awaiting review.
- **Completed:** The artifact exists and the required verification/review has been recorded.

## Project Monitoring

1. Link each status to a real file, commit, test result, or review record.
2. Record blockers and unresolved coding/terminology disagreements.
3. Update the responsible member only after the group confirms the assignment.
4. Never invent clinical facts, codes, test outcomes, logs, tariffs, or security results.

**Last Updated:** 2026-12-09  
**Project:** Capstone 5 - Group 502
