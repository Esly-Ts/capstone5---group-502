# Week 9 Coding and Terminology Workbooks

This folder contains the group's working coding and terminology tables for the ten fictional cases. The presence of a row in a workbook does not by itself mean that its code has been independently verified or approved.

## Required files

- `icd10.csv` — diagnosis codes (WHO ICD-10, not ICD-10-CM), including main and secondary diagnoses.
- `icd9cm.csv` — documented procedure codes using ICD-9-CM.
- `snomed.csv` — SNOMED CT concepts for diagnoses, procedures, findings, and drug substances as applicable.
- `kfa.csv` — medication KFA codes with product/form, route, and dose details.
- `loinc.csv` — laboratory/test LOINC codes and UCUM units.

## Evidence and quality rules

- Keep the case identifier consistent with the source case files: `A-01` through `A-10`.
- Include a source URL or precise reference for every mapping; a generic landing page alone may be insufficient evidence for a disputed code.
- Record coder, checker, date, and rationale where the workbook schema provides those fields.
- Verify ICD-10 against the WHO ICD-10 browser and the applicable Index/Tabular List; do not substitute ICD-10-CM.
- Verify ICD-9-CM procedures against the applicable Index and Tabular List.
- Verify SNOMED CT concept IDs, preferred terms, semantic tags, and parent concepts.
- Verify each KFA product, strength, dosage form, route, and dose against the KFA Browser.
- Verify LOINC component, property, timing, system/specimen, scale, method where relevant, and UCUM unit.
- Preserve uncertainty explicitly. Labels such as `Candidate`, `needs verification`, or similar mean the row is not final.
- Do not infer missing clinical facts or assign codes solely because they appear plausible.
- Use fictional case data only.

## Current verification status

Some workbook rows still contain candidate labels, missing case IDs, or notes requiring re-verification. The group must resolve those issues and record the evidence before describing the workbooks as fully verified.