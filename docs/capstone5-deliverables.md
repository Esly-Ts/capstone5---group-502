# Capstone 5 Deliverables and Evidence Checklist

This checklist organizes the requirements recorded in the Capstone 5 assignment guide. It is a tracking aid, not evidence that a task has been completed.

## Week 9 - Cases, Coding, and Terminology

- [ ] Keep the ten supplied fictional cases at `data/cases/case01.md` through `case10.md`.
- [ ] Confirm role owners A-E and the keeper as a group; record the agreed allocation in `team-roles.md`.
- [ ] Each student codes four cases manually so that every case receives two independent coding passes.
- [ ] Record ICD-10 diagnosis codes using the WHO ICD-10 browser (not ICD-10-CM), with a source URL for each coded row.
- [ ] Record ICD-9-CM procedure coding and source references.
- [ ] Record disagreements and their resolution.
- [ ] Map SNOMED CT with concept ID, preferred term, semantic tag, and parent.
- [ ] Map each medication to KFA with code, name, form, route, and dose.
- [ ] Map each laboratory item to LOINC with code, long name, specimen, and unit.
- [ ] Record AI coding output and review in `audit/ai_codes.csv` and `audit/coding_audit.md`.
- [ ] Record each member's AI use and work in their worklog.
- [ ] Test the required server route and add the first entry to `docs/access.md`.

## Week 10 - Mini-EMR and FHIR

- [ ] Define the Mini-EMR scope and requirements.
- [ ] Document the data model and data dictionary.
- [ ] Map clinical data to the required FHIR resources.
- [ ] Prepare FHIR Bundles and retain validator output, including errors.
- [ ] Document server requests, responses, and integration tests.
- [ ] Update `AGENTS.md` with the actual technology stack and verified run/test instructions.
- [ ] Confirm that a second team member can install and run the application.

## Week 11 - Application Implementation

- [ ] Implement login and role access.
- [ ] Implement case entry.
- [ ] Restrict code checks to codes in the approved workbook.
- [ ] Implement FHIR export.
- [ ] Implement an immutable audit trail recording actor, action, old value, new value, and timestamp.
- [ ] Seed all ten fictional cases.
- [ ] Add automated tests and retain test output.
- [ ] Have a second team member install and run the application; record the result.

## Week 12 - Server, Claims, and Security

- [ ] Keep secrets in local environment variables; maintain `.env.example` without secret values.
- [ ] Manually send case 01 and retain `logs/server/manual_case01.json`.
- [ ] Exchange all ten cases and retain their request/response logs and IDs.
- [ ] Submit two intentionally invalid Bundles and retain the validation errors under `logs/server/errors/`.
- [ ] Research INA-CBG sources, including applicable regulation, hospital class, region, and tariff structure; assess at least three sources.
- [ ] Prepare `claims/claim_sheet.csv` with proposed CBG/severity, rationale, tariff estimate, confidence, and sources.
- [ ] Document at least five completeness/rejection rules in `claims/rules.md`.
- [ ] Scan the full repository and Git history for secrets; record scan results and any remediation.

## Evidence and Completion Rules

1. A checked item must link to a repository artifact, test output, source, or review record.
2. Do not invent coding decisions, clinical facts, FHIR validation, server logs, tariffs, security scans, or UAT results.
3. Distinguish AI suggestions from manually verified decisions.
4. Use fictional case data only; never commit real or anonymized patient data.
5. The assignment's final repository submission requires a `v1.0-final` tag. Create it only after the required evidence and reviews are complete.
