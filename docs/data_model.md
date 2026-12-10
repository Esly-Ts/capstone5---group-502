# Data Model and FHIR Mapping

**Project:** Capstone 5 — From Case to Claim  
**Group:** KHI502 / Group 502  
**Version:** Week 10 draft  
**FHIR target:** FHIR R4 (4.0.1)  
**Data:** Fictional educational cases only

## 1. Design principles

1. The ten canonical cases are in data/cases/; the five terminology workbooks in data/workbook/ are the only source of codes used by the app and generated bundles.
2. Keep source text, terminology code, code-system URI, and display separate. A code is not meaningful without its correct system.
3. Never create or infer a code that is absent from the relevant workbook.
4. Use only approved dummy identities. Never use real patient identifiers or real clinical data.
5. Generate FHIR JSON from the source data and script. When validation fails, fix the source data or script, not a generated JSON file by hand.

## 2. Tables and fields

The examples below are drawn from fictional Case A-01 where possible. Example values are illustrative and must be checked against the case and workbooks before production of final bundles.

### 2.1 patient

| Field | Meaning | Example | Required? | Rule | FHIR mapping |
|---|---|---|---|---|---|
| case_id | Internal case key | A-01 | Yes | Unique; links all case records | Bundle entry linkage |
| patient_id | Approved dummy patient identifier | Pending approved dummy identity | Yes | Must come from approved test-server identity set or lecturer-approved obviously fake value; never a real NIK | Patient.identifier |
| name | Fictional display name from case/approved identity | Case A-01 fictional name | Yes | Do not invent a replacement identity | Patient.name |
| gender | Administrative gender | male | Yes | Use permitted FHIR value | Patient.gender |
| birth_date or birth_year | Birth date/age representation | Not supplied as a verified date in current case data | Conditional | Do not derive an exact birth date from age alone | Patient.birthDate (only if known) |
| managing_organization | Organization reference | Pending | Conditional | Use a valid resource reference when required by the selected profile | Patient.managingOrganization |

### 2.2 encounter

| Field | Meaning | Example | Required? | Rule | FHIR mapping |
|---|---|---|---|---|---|
| encounter_id | Internal encounter key | A-01-ENC-01 | Yes | Unique within the case dataset | Encounter.id |
| patient_id | Patient link | A-01 patient | Yes | Must resolve to Patient | Encounter.subject |
| status | Encounter lifecycle status | finished | Yes | Use a valid FHIR Encounter.status | Encounter.status |
| class | Encounter setting | inpatient | Yes | Use the appropriate FHIR coding for inpatient class | Encounter.class |
| period_start | Admission date/time | 2026-10-05 21:40 | Yes | Preserve source precision and timezone policy | Encounter.period.start |
| period_end | Discharge date/time | 2026-10-11 | Yes | Must not precede period_start; source provides date only | Encounter.period.end |
| diagnosis_reference | Diagnosis link(s) | A-01 diagnosis records | Yes | Each reference must resolve to the related Condition | Encounter.diagnosis |
| service_provider | Organization reference | Pending | Conditional | Confirm SATUSEHAT profile requirement | Encounter.serviceProvider |

### 2.3 diagnosis

| Field | Meaning | Example | Required? | Rule | FHIR mapping |
|---|---|---|---|---|---|
| diagnosis_id | Internal diagnosis key | A-01-DX-01 | Yes | Unique within case | Condition.id |
| patient_id | Patient link | A-01 patient | Yes | Must resolve to Patient | Condition.subject |
| encounter_id | Encounter link | A-01 encounter | Yes | Must resolve to Encounter | Condition.encounter |
| source_text | Diagnosis wording from case | Pneumonia lobaris dextra (community acquired) | Yes | Preserve original wording | Condition.code.text |
| icd10_code | WHO ICD-10 code | J18.1 | Yes when mapped | Exact code from icd10.csv; do not use ICD-10-CM | Condition.code.coding[ICD-10].code |
| icd10_display | Official workbook display | Lobar pneumonia, unspecified | Yes when mapped | Copy exact approved display | Condition.code.coding[ICD-10].display |
| snomed_code | SNOMED CT concept | 233604007 | Yes when mapped | Exact code from snomed.csv | Condition.code.coding[SNOMED].code |
| snomed_display | Preferred term | Pneumonia (disorder) | Yes when mapped | Copy approved preferred term | Condition.code.coding[SNOMED].display |
| diagnosis_role | Main or secondary | Main | Yes | Preserve distinction from case/workbook | Condition.category or Encounter.diagnosis.use (profile decision pending) |
| clinical_status | Current/active state | Not explicitly supplied | Conditional | Do not infer; follow profile and available documentation | Condition.clinicalStatus |

### 2.4 procedure

| Field | Meaning | Example | Required? | Rule | FHIR mapping |
|---|---|---|---|---|---|
| procedure_id | Internal procedure key | A-01-PR-01 | Yes | Unique within case | Procedure.id |
| patient_id | Patient link | A-01 patient | Yes | Must resolve to Patient | Procedure.subject |
| encounter_id | Encounter link | A-01 encounter | Yes | Must resolve to Encounter | Procedure.encounter |
| source_text | Procedure wording | Foto toraks | Yes | Preserve wording from case | Procedure.code.text |
| icd9cm_code | ICD-9-CM procedure code | 87.44 | Yes when mapped | Exact code from icd9cm.csv | Procedure.code.coding[ICD-9-CM].code |
| icd9cm_display | Official display | Routine chest x-ray, so described | Yes when mapped | Copy approved display | Procedure.code.coding[ICD-9-CM].display |
| snomed_code | SNOMED CT procedure concept | From snomed.csv if mapped | Conditional | Do not create missing mapping | Procedure.code.coding[SNOMED].code |
| status | Procedure status | completed | Yes | Must reflect documented case event | Procedure.status |
| performed_period | Date/time performed | Not supplied for every procedure | Conditional | Do not invent date/time | Procedure.performed[x] |

### 2.5 observation

| Field | Meaning | Example | Required? | Rule | FHIR mapping |
|---|---|---|---|---|---|
| observation_id | Internal observation key | A-01-OBS-01 | Yes | Unique within case | Observation.id |
| patient_id | Patient link | A-01 patient | Yes | Must resolve to Patient | Observation.subject |
| encounter_id | Encounter link | A-01 encounter | Yes | Must resolve to Encounter | Observation.encounter |
| status | Result status | final | Yes | Use valid Observation.status | Observation.status |
| category | Observation category | laboratory | Yes for lab result | Use the FHIR observation-category coding | Observation.category |
| loinc_code | Laboratory test code | 718-7 | Yes when mapped | Exact code from loinc.csv and supported by selected profile | Observation.code.coding[LOINC].code |
| loinc_display | Long common name | Hemoglobin [Mass/volume] in Blood | Yes when mapped | Copy approved display | Observation.code.coding[LOINC].display |
| value | Numeric or coded result | 13.1 | Yes for quantitative result | Preserve the source result and value type | Observation.valueQuantity.value |
| unit | Display unit | g/dL | Yes for quantitative result | Must match the source and UCUM code | Observation.valueQuantity.unit |
| unit_code | UCUM code | g/dL | Yes for quantitative result | Use UCUM system URI | Observation.valueQuantity.code |
| specimen | Specimen type | Blood | Conditional | Use only when documented/verified | Observation.specimen |
| effective_time | Result time | Not supplied for every result | Conditional | Do not invent timestamps | Observation.effective[x] |

### 2.6 medication

| Field | Meaning | Example | Required? | Rule | FHIR mapping |
|---|---|---|---|---|---|
| medication_id | Internal medication key | A-01-MED-01 | Yes | Unique within case | Medication.id |
| patient_id | Patient link | A-01 patient | Yes | Must resolve to Patient via request | MedicationRequest.subject |
| encounter_id | Encounter link | A-01 encounter | Yes | Must resolve to Encounter | MedicationRequest.encounter |
| source_text | Drug and regimen from case | Ceftriaxone 2 x 1 g IV (5 hari) | Yes | Preserve documented dose, frequency, route, and duration | MedicationRequest.dosageInstruction.text |
| kfa_code | KFA code | 93001442 (workbook candidate) | Yes when mapped | Exact code from kfa.csv; verify KFA level and system URI before final bundle | Medication.code.coding[KFA].code |
| kfa_display | KFA name | CEFTRIAXONE SODIUM | Yes when mapped | Copy approved workbook display | Medication.code.coding[KFA].display |
| dose | Dose per administration | 1 g | Yes when documented | Keep distinct from frequency | MedicationRequest.dosageInstruction.doseAndRate |
| frequency | Frequency | 2 times/day | Yes when documented | Preserve source regimen | MedicationRequest.dosageInstruction.timing |
| route | Administration route | IV | Yes when documented | Map to valid route coding only when source is verified | MedicationRequest.dosageInstruction.route |
| form | Dosage form | Injection | Conditional | Match KFA item | Medication.form |
| status | Request status | active/completed as applicable | Yes | Reflect the case and resource workflow | MedicationRequest.status |

### 2.7 claim

| Field | Meaning | Example | Required? | Rule | FHIR mapping |
|---|---|---|---|---|---|
| claim_id | Internal claim-check key | A-01-CLM-01 | Yes | Unique within case | No direct FHIR mapping in this Week 10 model |
| case_id | Case link | A-01 | Yes | Must resolve to a case | Internal relationship |
| proposed_cbg | Proposed CBG | Pending Week 12 source research | Conditional | Never invent; derive only from documented rules/source | No direct mapping in current bundle scope |
| tariff_estimate | Indicative tariff | Pending Week 12 source research | Conditional | Store source/version and calculation basis | No direct mapping in current bundle scope |
| completeness_flags | Missing data/rule flags | Pending rule definition | Yes | Explain each flag and its source rule | Internal claim-check result |
| disclaimer | Educational limitation | Learning tool; not official grouper | Yes | Display with every result | Internal application display |

### 2.8 user

| Field | Meaning | Example | Required? | Rule | FHIR mapping |
|---|---|---|---|---|---|
| user_id | Application user key | U-001 | Yes | Unique | No direct mapping |
| username | Login name | Assigned account | Yes | Unique; never store plaintext password | No direct mapping |
| password_hash | Password hash | Stored hash | Yes | Use a suitable password hashing method; never store plaintext | No direct mapping |
| role | Application role | coder / casemix officer / admin | Yes | Enforce permissions server-side | No direct mapping |
| active | Account enabled state | true | Yes | Disabled users cannot authenticate | No direct mapping |

### 2.9 audit_log

| Field | Meaning | Example | Required? | Rule | FHIR mapping |
|---|---|---|---|---|---|
| audit_id | Audit event key | AUD-0001 | Yes | Unique and append-only | No direct mapping in this model |
| actor_user_id | User who made the change | U-001 | Yes | Must resolve to user | No direct mapping |
| case_id | Affected case | A-01 | Yes | Must resolve to case | No direct mapping |
| action | Action performed | update | Yes | Controlled event vocabulary | No direct mapping |
| entity | Changed entity | Observation | Yes | Identify record type | No direct mapping |
| field_name | Changed field | Observation.valueQuantity.value | Yes | Identify exact field | No direct mapping |
| old_value | Previous value | 13.1 | Conditional | Preserve previous value safely | No direct mapping |
| new_value | New value | 13.2 | Conditional | Preserve new value safely | No direct mapping |
| occurred_at | Timestamp | Generated at save time | Yes | Server-generated timestamp with timezone | No direct mapping |

## 3. FHIR resource relationship

A case bundle is expected to contain the following resources, following the Week 10 assignment:

| Resource | Carries | Key relationships |
|---|---|---|
| Patient | Approved dummy identity | Referenced by Encounter, Condition, Procedure, Observation, and MedicationRequest |
| Encounter | Admission/discharge period and inpatient class | References Patient; links diagnoses and clinical events |
| Condition | Each diagnosis with ICD-10 and SNOMED CT codings | References Patient and Encounter |
| Procedure | Each procedure with ICD-9-CM and SNOMED CT codings when available | References Patient and Encounter |
| Observation | Each laboratory result with LOINC, value, and UCUM unit | References Patient and Encounter |
| Medication | Medication identity and KFA coding | Referenced by MedicationRequest |
| MedicationRequest | Drug order details, dose, route, frequency | References Patient, Encounter, and Medication |

The exact profile cardinalities and mandatory references must be checked against the current SATUSEHAT implementation guide before final validation.

## 4. Code system URIs

| Terminology | FHIR system URI | Use |
|---|---|---|
| SNOMED CT | http://snomed.info/sct | Clinical meaning: disorders, procedures, findings, substances |
| WHO ICD-10 | http://hl7.org/fhir/sid/icd-10 | Diagnoses |
| ICD-9-CM | http://hl7.org/fhir/sid/icd-9-cm | Procedures |
| LOINC | http://loinc.org | Laboratory observations |
| UCUM | http://unitsofmeasure.org | Units for quantitative results |
| KFA | http://sys-ids.kemkes.go.id/kfa | Medication.code.coding for KFA-coded non-compounded medicines; verify the correct KFA concept/level for each item |

Do not generate final Medication resources until the KFA code system URI and required KFA coding level have been verified.

## 5. SATUSEHAT requirements — verification register

The Week 10 brief specifically asks the group to read the SATUSEHAT playbook for Encounter, Condition, Observation, and Medication and record requirements not yet present in the model.

The current SATUSEHAT Platform resource documentation was reviewed for Encounter, Condition, Observation, and Medication. These resource pages explain element mappings and note that mandatory status can depend on the relevant interoperability use case. They do not by themselves replace the use-case-specific playbook. This section records confirmed points and remaining profile checks.

| Resource | Items to verify in current SATUSEHAT playbook | Current status |
|---|---|---|
| Encounter | Platform docs identify identifier and status as mandatory in the general mapping; status history includes arrived, in-progress, and finished states. Period start/end are documented as encounter timing. Verify use-case-specific subject, class, service provider, location, participant, and diagnosis requirements. | General mapping reviewed; exact inpatient profile pending |
| Condition | Platform docs state one Condition payload reports one ICD-10 diagnosis; multiple diagnoses require separate Condition payloads. Review clinicalStatus, verificationStatus, code, subject, encounter, and local identifier requirements for the selected use case. | General mapping reviewed; exact inpatient profile pending |
| Observation | Platform docs identify status as mandatory and describe category, code, subject, encounter, effective time, value, and specimen mappings. Laboratory values must retain LOINC and UCUM coding. Confirm mandatory elements for the selected use case and result type. | General mapping reviewed; exact inpatient profile pending |
| Medication / MedicationRequest | Medication and MedicationRequest are sent together for a prescription; each pair represents one medicine. For non-compounded medicines, Medication.code uses KFA. The platform page shows KFA system URI http://sys-ids.kemkes.go.id/kfa. Verify required MedicationRequest elements, dosage, route, requester, and the exact KFA concept level for each workbook item. | General mapping reviewed; exact use-case requirements and KFA row validity pending |
| Shared references | Check Organization, Location, Practitioner, and other master references against the selected inpatient workflow; the generic resource pages alone do not establish every mandatory reference. | Pending use-case review |

Before final bundles are built, record the guide title/version and the exact profile URLs checked, then update this table with each mandatory field, its source, and whether the case data supplies it.

## 6. Known gaps and decisions

1. data/identities.csv has not yet been created because approved dummy identity records have not been supplied or confirmed. Do not invent names or identifiers. Obtain the test-server identity set or lecturer-approved obviously fake identifiers first.
2. The generic SATUSEHAT Medication resource documentation identifies the KFA system URI as http://sys-ids.kemkes.go.id/kfa. The exact KFA item/level for every workbook row still needs verification.
3. The ICD-9-CM workbook currently contains a local filename in source_url rather than a verifiable public source URL; confirm the source before treating procedure codings as final.
4. Several workbook entries are marked Candidate or require re-verification. Bundle generation must stop for any missing or unverified code rather than inventing a replacement.
5. Exact SATUSEHAT profile requirements are pending review of the current playbook.
6. Claim CBG and tariff data belong to Week 12 source research; no CBG or tariff value is fabricated here.

## 7. References

- Capstone 5 — From Case to Claim, Edition 1, Part 4.5–4.6 and Week 10.
- HL7 FHIR R4: https://hl7.org/fhir/R4/
- SNOMED CT system: http://snomed.info/sct
- WHO ICD-10 system: http://hl7.org/fhir/sid/icd-10
- ICD-9-CM system: http://hl7.org/fhir/sid/icd-9-cm
- LOINC system: http://loinc.org
- UCUM system: http://unitsofmeasure.org
- SATUSEHAT Platform resource documentation: [Encounter](https://satusehat.kemkes.go.id/platform/docs/id/fhir/resources/encounter/), [Condition](https://satusehat.kemkes.go.id/platform/docs/id/fhir/resources/condition/), [Observation](https://satusehat.kemkes.go.id/platform/docs/id/fhir/resources/observation/), and [Medication](https://satusehat.kemkes.go.id/platform/docs/id/fhir/resources/medication/).
