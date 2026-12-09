
# AGENTS.md

## Project Context

This repository belongs to Group 502 for the Capstone 5 project, "From Case to Claim".

The project involves clinical case analysis, medical coding, terminology mapping, FHIR interoperability, healthcare information system development, and quality assessment.

## General Rules

1. Use only fictional clinical cases provided for this project.
2. Do not invent patient information, diagnoses, procedures, or clinical findings.
3. Preserve the original meaning of every clinical case.
4. Use reliable references when determining medical codes and terminology.
5. Record uncertain coding decisions and explain why they require verification.
6. Keep documentation clear, structured, and traceable.
7. Do not mark unfinished tasks as completed.

## Coding and Terminology Rules

1. Follow the applicable ICD-10 and ICD-9-CM coding references.
2. Verify SNOMED CT, LOINC, and KFA mappings before documenting them as final.
3. Do not assume that two clinical terms are equivalent without checking their definitions.
4. Record the source and rationale for important coding decisions.
5. Keep original coding files unchanged unless the responsible team member is authorized to edit them.

## AI Usage Rules

1. AI may assist with analysis, drafting, and preliminary coding suggestions.
2. AI-generated codes must be reviewed by the responsible team member.
3. Do not treat AI-generated output as the final coding decision.
4. Record prompts, AI outputs, corrections, and verification results when required.
5. Clearly distinguish AI suggestions from manually verified results.

## FHIR and Interoperability Rules

1. Follow the applicable FHIR resource structure.
2. Use consistent field naming and data types.
3. Document mappings between clinical data elements and FHIR resources.
4. Validate resources before reporting them as valid.
5. Record validation errors and unresolved issues.

## Security Rules

1. Never upload real patient data.
2. Never commit passwords, API keys, access tokens, or production credentials.
3. Store local secrets in environment variables.
4. Use `.env.example` to document required environment variable names.
5. Do not expose confidential information in logs or documentation.

## Documentation Rules

1. Use descriptive file names.
2. Keep documents in their designated folders.
3. Update project progress honestly.
4. Include references for external clinical and technical information.
5. Review changes before committing them.

## Completion Criteria

A task can only be marked as completed after the responsible member has reviewed the output and verified that the required work has been performed.
