# Mini Product Requirements Document (PRD)

**Project:** Capstone 5 — From Case to Claim  
**Group:** KHI502 / Group 502  
**Version:** Week 10 draft  
**Data classification:** Fictional educational data only

## 1. Problem and goal

The project uses ten fictional inpatient discharge cases to practice clinical coding, terminology mapping, interoperability, and claim preparation. The team needs a small mini-EMR workflow that keeps case information and coded clinical data together, checks that codes come from the approved group workbooks, and produces traceable FHIR output.

**Goal:** Build a small, role-controlled mini-EMR that can enter and view the ten fictional cases, validate workbook-based codes, export and send FHIR R4 bundles to a non-production test server, provide an educational claim check, and preserve an immutable audit trail.

This is an educational prototype, not a production hospital information system.

## 2. Users and scope

### Users

| Role | Allowed responsibilities |
|---|---|
| Coder | Enters and views case data; adds and checks diagnoses, procedures, laboratory results, and medication coding. |
| Casemix officer | Views cases and claim-check results; cannot change clinical codes. |
| Admin | Manages user accounts and role assignments; does not silently alter clinical coding records. |

Authentication is required before any case data page is displayed. Access must be restricted by role.

### In scope

The seven required features from Capstone 5 Part 4.1:

1. Login and roles.
2. Enter and view a case.
3. Code check against the group workbooks.
4. FHIR R4 export.
5. Send a bundle to a non-production test server and record the response.
6. Educational claim check showing proposed CBG, tariff estimate, and completeness flags when supported by verified Week 12 sources.
7. Audit trail of changes.

### Out of scope

- Real patient data or real patient identifiers.
- Connection to the SATUSEHAT production endpoint or BPJS.
- Submission of real claims or official INA-CBG grouping.
- A patient portal, chat, dashboard, or other features not required by Part 4.1.
- Treating the prototype's claim estimate as an official tariff or official grouper result.

## 3. User stories

| ID | Feature | User story |
|---|---|---|
| US-01 | Login and roles | As a user, I want to sign in with an assigned role so that only authorized users can access case information and actions. |
| US-02 | Enter and view a case | As a coder, I want to enter and view the patient identity, encounter, diagnoses, procedures, laboratory results, and drugs for a fictional case so that the case record is organized in one place. |
| US-03 | Code check | As a coder, I want the system to accept only codes present in the approved workbooks so that unsupported or mistyped codes are rejected before export. |
| US-04 | FHIR export | As a coder, I want to generate an R4 Bundle for a selected case so that its structured data can be validated before transmission. |
| US-05 | Send to server | As an interoperability user, I want to send a validated bundle to a non-production test server and see its response so that I can record returned resource IDs or understand an error. |
| US-06 | Claim check | As a casemix officer, I want to see the proposed CBG, an indicative tariff, and missing-data or rule flags so that I can review whether the fictional case is ready for further claim work. |
| US-07 | Audit trail | As an authorized reviewer, I want every case change to record who changed what, the old and new values, and when it happened so that changes can be traced. |

## 4. Checks (Situation → Action → Result)

The examples below use fictional Case A-01 and values currently recorded in the repository workbooks. They are test examples, not a declaration that every code has completed independent terminology verification. Code verification remains a prerequisite before the related bundle is treated as final.

### US-01 — Login and roles

**Normal check**
- **Situation:** A registered user account has the coder role.
- **Action:** The user signs in with valid credentials.
- **Result:** The case workspace opens and coder actions are available.

**Failure check**
- **Situation:** A user is not authenticated, or has the casemix officer role.
- **Action:** The user opens a protected case URL or attempts to edit a clinical code.
- **Result:** An unauthenticated user is redirected to login; a casemix officer can view permitted claim information but cannot change codes.

### US-02 — Enter and view a case

**Normal check**
- **Situation:** Case A-01 contains fictional patient number FIK-A-000101, encounter dates 05–11 October 2026, diagnosis text Pneumonia lobaris dextra, and laboratory result Hemoglobin 13.1 g/dL.
- **Action:** The coder opens A-01 and enters or reviews the case data.
- **Result:** The case view displays the patient, encounter, diagnosis, procedure, laboratory, and medication sections associated with A-01.

**Failure check**
- **Situation:** A required patient or encounter field is missing, or a case identifier is duplicated.
- **Action:** The coder attempts to save the case.
- **Result:** The system identifies the missing or duplicate field and does not silently save an incomplete or conflicting record.

### US-03 — Code check

**Normal check**
- **Situation:** A-01 has workbook entries including ICD-10 J18.1, SNOMED CT 233604007, LOINC 718-7, and KFA 93001442.
- **Action:** The coder submits these values for code validation.
- **Result:** Each value is accepted only if the exact code and code-system pair exists in the corresponding approved workbook.

**Failure check**
- **Situation:** A coder enters a code that is absent from the relevant workbook, or pairs a valid code with the wrong code system.
- **Action:** The coder attempts to save or export the coded case.
- **Result:** The system rejects the invalid entry and identifies the field and expected workbook; it does not invent or automatically substitute a code.

### US-04 — FHIR export

**Normal check**
- **Situation:** A-01 has a complete identity, encounter, diagnosis, procedure, observation, and medication data set, and its code entries have passed workbook checks.
- **Action:** The coder selects FHIR export.
- **Result:** The system creates a FHIR R4 Bundle with type transaction and the required resources and references for that case.

**Failure check**
- **Situation:** A required code, identity, or reference is missing.
- **Action:** The coder requests export.
- **Result:** Export is stopped and the missing source field is reported; the system does not create a misleading complete bundle.

### US-05 — Send to server

**Normal check**
- **Situation:** A-01 has a validated bundle and a configured non-production FHIR test server is available.
- **Action:** The authorized user sends the bundle.
- **Result:** The application displays the server response and stores returned resource IDs and response status without storing access tokens in logs.

**Failure check**
- **Situation:** The test server is unavailable or returns an error response.
- **Action:** The user sends the bundle.
- **Result:** The application displays a readable error, records the attempt without secrets, and does not report the bundle as successfully sent.

### US-06 — Claim check

**Normal check**
- **Situation:** A-01 has its diagnosis and procedure data, and verified Week 12 CBG mapping and tariff source data have been loaded.
- **Action:** The casemix officer opens the claim check.
- **Result:** The system displays the proposed CBG, the tariff estimate derived from the loaded source, and the rules/data used.

**Failure check**
- **Situation:** A required coding element or verified CBG/tariff reference is unavailable.
- **Action:** The casemix officer runs the claim check.
- **Result:** The system flags the missing item and does not fabricate a CBG or tariff. The screen identifies the result as an educational estimate, not an official grouper output.

### US-07 — Audit trail

**Normal check**
- **Situation:** A coder changes A-01's recorded laboratory value from 13.1 to a corrected fictional value after review.
- **Action:** The coder saves the change.
- **Result:** An audit entry records the actor, case, field, old value, new value, and timestamp.

**Failure check**
- **Situation:** A user attempts to edit or delete an existing audit entry.
- **Action:** The user submits the modification.
- **Result:** The system denies the operation; audit entries remain append-only and cannot be edited through the application.

## 5. Data list

The detailed field definitions, examples, required status, validation rules, and FHIR mappings are maintained in docs/data_model.md.

| Data group | Example from fictional A-01 | Main rule |
|---|---|---|
| Patient identity | FIK-A-000101 | Use only an approved dummy identity; never use a real NIK or real patient data. |
| Encounter | 05–11 October 2026; inpatient | Dates and patient reference must be consistent. |
| Diagnosis | J18.1 / 233604007 | ICD-10 and SNOMED CT codings must come from their workbooks and represent the same diagnosis. |
| Procedure | 87.44 | ICD-9-CM and SNOMED CT codings must come from their workbooks. |
| Observation | Hemoglobin 13.1 g/dL, LOINC 718-7 | Store result, unit, specimen when known, and LOINC code; use UCUM for the unit. |
| Medication | Ceftriaxone; KFA workbook entry 93001442 | Use the workbook code and preserve dose, form, route, and frequency from the case. |
| Claim | Proposed CBG and indicative tariff | Populate only from verified Week 12 sources; otherwise flag as pending. |
| User | Assigned role | Enforce role-based access. |
| Audit log | Actor, field, old/new value, timestamp | Append-only; no user-facing edit or delete. |

## 6. Open questions

| Question | Who should answer / evidence needed | Status |
|---|---|---|
| Which exact SATUSEHAT profile and required elements apply to Encounter, Condition, Observation, and Medication? | Interoperability lead; current SATUSEHAT playbook and implementation guide | Pending source review |
| What is the exact KFA code-system URI required in the Medication resource? | Terminology/interoperability leads; SATUSEHAT medication guide | Pending source verification |
| Which dummy identities may the group use for all ten cases? | Interoperability lead; approved test-server identities or lecturer-approved obviously fake identifiers | Pending; do not invent identity records |
| Which test FHIR server will be used, and what are its endpoint and limitations? | Interoperability lead; documented access attempt in docs/access.md | Pending |
| Which official CBG mapping and tariff references will support the educational claim check? | Casemix lead; Week 12 source research | Pending |
| Have all Gate 1 corrections been accepted by the lecturer? | Whole group / lecturer | Confirm before Gate 2 |

## Assumptions and limitations

- All case data is fictional and is used only for educational testing.
- The workbook is the single source of truth for codes, but the presence of a row does not prove that its code has been independently verified.
- No KFA system URI, test-server identity, server endpoint, CBG, or tariff is invented in this draft.
- The PRD is a draft until the group reviews it and the lecturer approves it.
- No production connection or real claim submission is permitted.
