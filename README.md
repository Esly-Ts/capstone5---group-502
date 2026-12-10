# Capstone 5 - Group 502
## From Case to Claim

This private repository contains Group 502's work for Capstone 5. The project uses fictional clinical cases to practice coding, terminology mapping, AI coding audit, FHIR interoperability, mini-EMR development, and claim documentation.

## Team Members and Current Working Areas

| Member | Current documented working area |
|---|---|
| Anindya Nasywa Azzahra (Anin) | Clinical terminology mapping (SNOMED CT, KFA, LOINC) |
| Esly Tristiani | Clinical coding (ICD-10 and ICD-9-CM) and repository coordination |
| Dwina Rinata Palupi (Dwina) | AI coding audit and FHIR/interoperability support |

**Assignment role owners A-E and the rotating weekly keeper must be explicitly confirmed by the group.** The working areas above are not a substitute for the official A-E allocation. See [team roles](docs/team-roles.md).

## Project Scope

1. Review ten fictional clinical cases.
2. Code diagnoses in ICD-10 (WHO) and procedures in ICD-9-CM.
3. Map clinical concepts to SNOMED CT, medicines to KFA, and laboratory tests to LOINC.
4. Compare AI coding suggestions with human coding and document limitations.
5. Define and build a mini-EMR.
6. Map data to FHIR, validate Bundles, and document server exchange.
7. Research INA-CBG and prepare claim evidence.
8. Perform security, data-quality, and user-acceptance checks.

## Repository Structure

The following is the current repository layout. Later-week folders are added when their deliverables are produced; their absence does not mean they are complete.

```text
.
├── README.md
├── AGENTS.md
├── .gitignore
├── .env.example
├── data/
│   ├── cases/                 # case01.md ... case10.md (canonical case location)
│   └── workbook/              # icd10.csv, icd9cm.csv, snomed.csv, kfa.csv, loinc.csv
├── audit/
│   ├── ai_codes.csv
│   └── coding_audit.md
├── docs/
│   ├── access.md
│   ├── capstone5-deliverables.md
│   ├── project-overview.md
│   ├── team-roles.md
│   └── weekly-progress.md
└── worklog/                   # one worklog per student
```

The root-level `cases/` directory is legacy documentation only. The ten case records used by the project are stored exclusively in `data/cases/`.

## Working Principles

- Use fictional case data only; never upload real or identifiable patient information.
- Do not invent diagnoses, procedures, clinical findings, codes, server responses, or test evidence.
- Verify coding and terminology against the required authoritative references and record source URLs.
- Preserve the clinical meaning documented in each case.
- Treat AI output as suggestions; a human reviewer remains responsible for final decisions.
- Mark a deliverable complete only when its evidence has been checked.
- Keep credentials out of Git; use local environment variables and keep `.env.example` values empty.
- Commit sanitized server request/response evidence under `logs/server/` when generated, with tokens and secrets masked.

## Project Status

Use [weekly progress](docs/weekly-progress.md) and the [deliverables checklist](docs/capstone5-deliverables.md) to track evidence. These documents are tracking aids, not proof that an item is complete.

## Disclaimer

All patient cases and clinical information in this repository are fictional and intended for educational purposes only.