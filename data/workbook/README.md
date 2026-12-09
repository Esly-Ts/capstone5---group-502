# Week 9 Coding and Terminology Workbook

This folder stores the group's verified coding and terminology mapping results for the ten fictional cases.

## Required files

- `icd10.csv` — diagnosis codes verified against the WHO ICD-10 browser (not ICD-10-CM).
- `icd9cm.csv` — procedure codes, when procedures are documented and relevant.
- `snomed.csv` — SNOMED CT concept mappings.
- `kfa.csv` — medication mappings to KFA.
- `loinc.csv` — laboratory/test mappings to LOINC.

## Evidence rules

- Keep one row per coded diagnosis, procedure, medication, or laboratory item.
- Include the case ID and a source/reference for every mapping.
- Do not infer missing clinical facts or assign a code solely because it appears plausible.
- Mark uncertain items for review and document disagreements separately.
- Use fictional case data only. Do not enter real or anonymized patient data.
- CSV files below are headers/templates, not completed coding results.
