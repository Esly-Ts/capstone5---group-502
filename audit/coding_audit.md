# Coding Audit: Manual Coding vs AI Suggestions

## 1. Scope

- **Cases reviewed:** CASE01–CASE10 (10 fictional case records).
- **Coding systems included:** ICD-10 (WHO) for diagnoses and ICD-9-CM for procedures.
- **AI tool/model and version:** Not recorded in `audit/code-AI.csv`; therefore the exact AI tool, model, and version cannot be identified from the repository.
- **Date of review:** 2026-12-10.
- **Comparison files:** Manual codes are taken from `data/cases/case01.md`–`case10.md`; AI suggestions are taken from `audit/code-AI.csv`. The AI file is named `code-AI.csv` (not `ai_codes.csv`).

## 2. Method

The comparison was performed by matching each AI row in `audit/code-AI.csv` with the corresponding diagnosis or procedure documented in the same case file. The code written in the case file was treated as the **manual-coding reference for this comparison**, not as an independently validated gold standard.

A decision was counted as:
- **Exact match:** the AI code and the corresponding manually written code are identical.
- **Mismatch:** both sides provide a code for the same documented item, but the codes differ, or the case explicitly says that an item should not be coded while the AI assigns a code.
- **Not assessable:** the case does not provide a corresponding manual code, the AI row has no code, or the documentation does not permit a like-for-like comparison.

The AI file lists WHO ICD-10 download resources and the CMS ICD-9-CM code-title resource. However, the repository does not contain a record showing that every disputed code was checked against the applicable Alphabetical Index and Tabular List. Therefore, the manual code is reported as the comparison reference below; disagreements still require confirmation against the authoritative edition and coding rules before being called a confirmed coding error. No clinical facts were added beyond the case records.

## 3. Results

- **Total AI coding rows reviewed:** 50.
- **Comparable coding decisions:** 42.
- **Exact matches:** 31.
- **Mismatches:** 11.
- **Not assessable / insufficient documentation:** 8.
- **Discrepancy rate against the manual-code reference:** 11 / (31 + 11) × 100 = **26.19%**.
- **Exact-match rate among comparable decisions:** 31 / 42 × 100 = **73.81%**.

The 8 not-assessable rows consist of 7 AI rows for CASE07, where the case record does not state corresponding manual codes for the listed diagnoses/procedures, and 1 CASE04 laboratory row, where the AI row itself says “Perlu verifikasi” rather than providing a code. The 11 mismatches include the CASE06 E87.6 row because the manual case explicitly labels that diagnosis “Tidak perlu dikode,” while the AI row assigns E87.6.

**Calculation note:** these figures are reproducible from the 50 data rows in `audit/code-AI.csv` by matching them to the codes and coding notes in the ten case files. The percentage is a discrepancy rate against the case-file manual codes, not a validated clinical coding error rate. It should not be interpreted as proof that the manual codes are all correct.

## 4. Three Most Common Error Types

1. **Code selection or procedure classification differs from the manual record.** Examples include AI assigning 38.93 for pemasangan infus in CASE01, CASE04, and CASE06, while the case files record 99.18.
2. **Code specificity or code extension differs.** Examples include A09 versus A09.9 in CASE06, E86.0 versus E86 in CASE06, S52.5 versus S52.50 and S52.8 versus S52.80 in CASE08, and H25.8 versus H25.2 in CASE10.
3. **Combination-code or associated-condition coding differs.** In CASE09, the manual record includes the combined code I12.0 with N18.5, while the AI row lists I10; the manual record lists D63.8 for renal anaemia while the AI row lists D63.1.

These are categories of observed differences, not final determinations that the manual code is authoritative.

## 5. Examples and Corrections

| Case ID | Item | AI suggestion | Manual code in case file | Comparison and follow-up |
|---|---|---|---|---|
| CASE01 | Pemasangan infus | 38.93 | 99.18 | Mismatch. Check the procedure documentation and ICD-9-CM Index/Tabular List to establish the appropriate procedure code. |
| CASE04 | Pemasangan infus | 38.93 | 99.18 | Mismatch. Apply the same verification process; do not infer a venous catheter procedure unless it is documented. |
| CASE06 | Gastroenteritis akut | A09 | A09.9 | Mismatch in code specificity. Verify the documented term and the applicable WHO ICD-10 subcategory. |
| CASE06 | Dehidrasi sedang | E86.0 | E86 | Mismatch in code specificity. Check the applicable WHO ICD-10 edition and Tabular List. |
| CASE06 | Hipokalemia | E87.6 | “Tidak perlu dikode” | Mismatch with the manual coding instruction in the case. Review the case's stated coding decision and the project coding rules before retaining or removing the code. |
| CASE08 | Fraktur radius distal | S52.5 | S52.50 | Mismatch in code specificity. Verify the complete code and required characters in the applicable ICD-10 version. |
| CASE08 | Fraktur prosesus stiloideus ulna | S52.8 | S52.80 | Mismatch in code specificity. Verify the complete code and required characters in the applicable ICD-10 version. |
| CASE09 | Hipertensi with CKD | I10 | I12.0 (with N18.5, as written in the case) | Mismatch. Check the combination-code instruction and whether the documented relationship supports the code. Do not infer a relationship not supported by the record. |
| CASE09 | Anemia renal | D63.1 | D63.8 | Mismatch. Verify the documented diagnosis and the correct code in the applicable WHO ICD-10 edition. |
| CASE10 | Katarak senilis matur | H25.8 | H25.2 | Mismatch. Verify the documented cataract type and the applicable Alphabetical Index/Tabular List. |

**Additional observation:** CASE03 includes O82.0 in the manual case record, but there is no corresponding AI row for that item. CASE08 includes additional manual codes S52.70 and W01.09, and CASE09 includes additional manual codes I12.0, 39.27, 87.44, and 90.59 that are not represented as separate AI rows. These are omissions in coverage, not included in the 50-row mismatch calculation because the calculation above compares AI rows with corresponding manual entries.

## 6. Coding Rules or Guidance Not Followed

The following items need review against the official coding references before a definitive rule violation is recorded:

- **Code specificity and completeness:** AI suggestions should be checked for the complete code required by the applicable ICD-10 edition, including any required additional characters. Relevant examples: CASE06, CASE08, and CASE10. **Source to verify:** WHO ICD-10 Alphabetical Index and Tabular List for the edition adopted by the project.
- **Combination-code instructions:** where a combination code or an additional code is indicated, the coder must follow the applicable Tabular List instructions and use only relationships supported by the documentation. Relevant example: CASE09 (I12.0 and N18.5). **Source to verify:** WHO ICD-10 Tabular List and official coding guidance for the adopted edition.
- **Procedure-code assignment:** the procedure code must represent the procedure actually documented, not a presumed procedure. Relevant examples: infusion/IV access entries in CASE01, CASE04, and CASE06. **Source to verify:** ICD-9-CM Alphabetical Index and Tabular List for the adopted version.
- **“Do not code” instruction in the case record:** CASE06 explicitly marks E87.6 as “Tidak perlu dikode,” whereas the AI assigns E87.6. The team must document the rule or project decision behind that instruction and apply it consistently.

The current repository does not preserve page-level references or screenshots of the specific Index/Tabular entries used to adjudicate these differences. Consequently, this section records verification requirements rather than asserting unverified rule citations.

## 7. Improvement

Update the AI prompt and review workflow so that the AI must:
1. quote the exact diagnosis/procedure wording from the case;
2. return the code, full code title, coding system and edition;
3. identify any required additional-code, combination-code, or code-completeness instruction and cite the exact Index/Tabular entry;
4. state “not enough documentation” instead of inferring a procedure, causal relationship, or clinical detail; and
5. leave the final decision to a human coder who records the manual code and source used.

Before calculating the next audit, store manual coding decisions in a structured file with one row per case item and fields for case ID, item, manual code, code title, reference edition, source location, and reviewer. This will make the comparison reproducible and distinguish omissions from true code disagreements.

## 8. Limitations

- The AI tool/model/version and the prompt used to generate `code-AI.csv` are not recorded.
- Manual coding is embedded in the case narratives; there is no separate structured manual-coding dataset.
- The manual codes have not all been independently adjudicated against the official Index and Tabular List. Therefore, the comparison measures agreement with the codes written in the case files, not accuracy against a confirmed gold standard.
- CASE07 does not provide corresponding manual codes for the AI suggestions, so its 7 AI rows are not assessable in this comparison.
- Some case files contain ambiguous, incomplete, conflicting, or additional coding notes. Examples include CASE01 procedure entries, CASE03 obstetric codes, CASE06 “Tidak perlu dikode,” CASE08 multiple-code/external-cause notes, and CASE09 combination-code notes.
- Some manually listed items are absent as separate rows from the AI file. Such omissions are identified in Section 5 but are not included in the 50-row AI decision denominator.
- The AI file is named `code-AI.csv`, while the original template referred to `ai_codes.csv`. The repository should use one consistent filename in future documentation.
- The review date is the date this comparison was prepared; it does not establish when the original AI suggestions were generated.
