# Worklog — Anindya Nasywa Azzahra

**Student ID:** 20240306028  
**Group:** KHI502

## Entries

| Date | Task actually performed | Files / cases | Sources consulted | AI assistance and how output was checked | Review / outcome | Next action |
|---|---|---|---|---|---|---|
| 29-Nov-2026 | Reviewed the ten fictional medical case/resume records, discussed the division of team responsibilities, began the clinical coding work, and participated in the initial review of the cases for the project. | `data/cases/case01.md`–`case10.md`; team planning | Ten fictional case records and Capstone 5 assignment requirements | Used AI assistance for initial discussion/organization where helpful; clinical details and coding decisions must remain based on the case records and be checked against authoritative references. | Initial case review and task allocation were discussed. Coding and audit findings were not treated as final without verification. | Continue the assigned terminology mapping and verify every code against the official terminology browser. |
| 26-Nov-2026 | Worked on SNOMED CT terminology mapping for clinical data elements, including diagnoses, symptoms/findings, medications, and procedures. Recorded concept IDs, preferred terms, semantic tags, source links, and notes where a more specific concept or further verification was needed. | `data/workbook/snomed.csv`; mapped entries include case A-01 and subsequent case records | SNOMED CT Browser: https://browser.ihtsdotools.org/ | AI may be used as an initial lookup/drafting aid; the selected concept and display term were checked against the SNOMED CT Browser. Uncertain mappings were left with verification notes rather than claimed as final. | Workbook records Anin as `coded_by` and Dwina as `checked_by`; several rows are explicitly marked for further specificity/meaning checks. | Revisit rows with broad parent concepts or unresolved specificity and confirm the final concept with the team. |
| 26-Nov-2026 | Worked on KFA medication mapping by recording medication names, KFA codes, product names, strengths/forms, and route-related details for the fictional cases. | `data/workbook/kfa.csv`; medication entries across the case records | KFA Browser: https://satusehat.kemkes.go.id/kfa-browser/farmasi/ | AI or other lookup assistance was treated only as preliminary. The workbook itself flags that the listed codes require re-verification in the KFA Browser; therefore, they are not represented here as fully validated. | Workbook records Anin as `coded_by` and Dwina as `checked_by`; verification remains necessary for entries marked accordingly. | Recheck each medication code and ensure the product, strength, dosage form, and route match the case documentation. |
| 27-Nov-2026 | Worked on LOINC mapping for laboratory observations by recording the source test name, LOINC code, long name, specimen/system, unit, and source URL. | `data/workbook/loinc.csv`; laboratory entries across the case records | LOINC: https://loinc.org/ | AI may be used to identify candidate concepts, but candidate codes and their component/specimen/unit details need to be checked against the LOINC entry and original case documentation. | Workbook records Anin as `coded_by` and Dwina as `checked_by`; entries are labelled as candidates, not final approvals. | Verify candidate mappings, especially specimen, method, timing, and unit details, before marking them final. |

## Notes

- This worklog records Anindya's own work area and the dated entries visible in the project workbooks.
- SNOMED CT, KFA, and LOINC entries that still carry verification notes or candidate status must not be reported as fully finalized.
- Only fictional case data is used. AI-generated suggestions are preliminary and require human verification.
