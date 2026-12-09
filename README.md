# Capstone 5 - Group 502
## From Case to Claim

This repository contains the collaborative work of Group 502 for the Capstone 5 project, "From Case to Claim".

The project processes fictional clinical cases through clinical coding, terminology mapping, health-data interoperability, and healthcare information-system development.

## Team Members

| Name | Group |
|---|---|
| Anindya Nasywa Azzahra | Group 502 |
| Esly Tristiani | Group 502 |
| Dwina Rinata Palupi | Group 502 |

## Project Scope

1. Clinical case analysis.
2. ICD-10 diagnosis and ICD-9-CM procedure coding.
3. SNOMED CT, KFA, and LOINC terminology mapping.
4. AI-assisted coding audit and manual-versus-AI comparison.
5. Mini-EMR requirements, implementation, and testing.
6. FHIR mapping, Bundle validation, and server exchange.
7. INA-CBG/casemix claim documentation.
8. Security, data-quality, user-acceptance, and project documentation.

## Repository Structure

```text
.
├── README.md
├── AGENTS.md
├── .env.example
├── .gitignore
├── data/
│   └── cases/
│       ├── case01.md
│       ├── ...
│       └── case10.md
├── docs/
│   ├── team-roles.md
│   └── weekly-progress.md
└── cases/
    └── README.md
```

The canonical assignment location for the ten fictional case files is `data/cases/`. Do not maintain a second copy of the cases in another directory.

## Working Principles

- Use only the fictional cases supplied for this project.
- Never upload real patient data, identifiable health information, or confidential credentials.
- Do not invent diagnoses, procedures, clinical findings, coding results, or test evidence.
- Verify codes and terminology against the required authoritative references and record source URLs.
- Preserve each case's original clinical meaning.
- Clearly label AI suggestions and obtain human review before treating them as final.
- Record actual progress; do not mark a deliverable complete until evidence has been reviewed.

## Project Status

The repository is being aligned with the Capstone 5 weekly requirements. Refer to [the weekly progress log](docs/weekly-progress.md) for deliverables and verification status. The [Capstone 5 deliverables checklist](docs/capstone5-deliverables.md) tracks the assignment evidence required across Weeks 9-12.

## Disclaimer

All patient cases and clinical information in this repository are fictional and intended for educational purposes only.
