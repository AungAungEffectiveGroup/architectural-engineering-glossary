# BIM English Technical Verification — Progress Record

**Project:** ARCHITECTURE & ENGINEERING TERMS AND GLOSSARY  
**Repository:** AungAungEffectiveGroup/architectural-engineering-glossary  
**Branch:** `main`  
**Audit date:** 2026-12-31  
**Scope:** BIM Technical Terms, English definitions and source alignment  
**Status:** IN PROGRESS — NOT APPROVED FOR PUBLICATION

## 1. Audit Governance

The Project Owner explicitly instructed the English Technical Verification work to continue on 2026-12-31. This authorizes manual audit work. It does not by itself enable or resume scheduled automation. Myanmar Translation Review remains deferred; the Project Owner retains translation review and final approval responsibility.

The existing BIM working draft is not publication-approved. Existing status labels are not accepted as proof of independent verification.

## 2. Repository Baseline and Structural QA

File: `PART_07_BIM_TECHNICAL_TERMS_WORKING_DRAFT.md`

- Current audited file contains 48 entries, BIM-TG-001 through BIM-TG-048. The latest fetch-back QA after the 2026-12-31 batches confirms all IDs remain unique and all ten expected fields remain present.
- Entry IDs are unique in the current file.
- All 48 entries contain the ten expected fields used by the working draft.
- Current internal status distribution: 47 PARTIALLY VERIFIED; 1 LEGACY (BIM-TG-016).
- No BIM entry is currently represented as fully VERIFIED.
- Structural completeness does not establish technical correctness or source sufficiency.

Current file blob after the latest audit changes: `a43b723c11102a945397cce37b4a931304b438c0`.

## 3. Completed Corrections in This Audit Session

### 3.1 BIM-TG-001 to BIM-TG-005 — Information Requirements

The concise definitions were aligned with the formal terminology in ISO 19650-1:2018, Clause 3.3:

- Information Requirement: specification of what, when, how and for whom information is to be produced (3.3.2).
- OIR: information requirements in relation to organisational objectives (3.3.3).
- AIR: information requirements in relation to the operation of an asset (3.3.4).
- PIR: information requirements in relation to the delivery of an asset (3.3.5).
- EIR: information requirements in relation to an appointment (3.3.6).

Explanatory text was refined to distinguish requirements from information models/deliverables and to clarify the relationships among OIR, AIR, PIR and appointment-related EIR. The entries remain PARTIALLY VERIFIED pending full licensed-standard and revision checks.

### 3.2 BIM-TG-006 — Level of Information Need

The definition was aligned with the standard-derived wording: “A framework that defines the extent and granularity of information.” The entry retains the important distinction that Level of Information Need is not reducible to a single numerical LOD scale. ISO 7817-1:2024 is the current published standard identified for the concepts and principles.

### 3.3 BIM-TG-015 — ISO 19650 Series

The entry was corrected to identify all six published parts:

- ISO 19650-1:2018
- ISO 19650-2:2018
- ISO 19650-3:2020
- ISO 19650-4:2022
- ISO 19650-5:2020
- ISO 19650-6:2025

The entry distinguishes the six published editions from the revision projects. The official ISO/DIS 19650-2, Edition 2 record states that the draft will replace both ISO 19650-2:2018 and ISO 19650-3:2020, combining delivery- and operational-phase information management. The official record reviewed is a DIS draft, not a published replacement. No separate current official ISO/DIS 19650-3 catalogue record was established in this audit; earlier wording suggesting a separate DIS 19650-3 was incorrect and has been superseded. The entry remains PARTIALLY VERIFIED.

### 3.4 BIM-TG-033 — Federation

The research basis previously cited ISO 19650-1:2018, 3.3.7, which is the definition of “information exchange”, not “federation”. This was corrected.

The published 2018 definition is now used: creation of a composite information model from separate information containers (3.3.11). The 2026 DIS draft's proposed revised wording is clearly identified as draft-only.

### 3.5 BIM-TG-035 — Information Production Workflow

The incorrect reference to ISO 19650-1:2018, 3.3.2 was corrected. The source mapping now points to Clause 3.3.15 Note 1 and Annex A for the published CDE workflow/state context, while keeping the separate headword definition attributed to the 2026 DIS draft only.

## 4. Targeted Checks Beyond the Corrected Entries

Targeted reading and source checks were also made for BIM-TG-017 to BIM-TG-020, BIM-TG-021 to BIM-TG-032, BIM-TG-036 to BIM-TG-045 and BIM-TG-046 to BIM-TG-048. These checks did not constitute a complete independent clause-by-clause verification of every entry.

Key source points checked:

- AIM and PIM are information models associated respectively with operational and delivery phases in ISO 19650-1:2018.
- The CDE definition includes the distinction between workflow and supporting technological solution.
- Information Container is a named, persistent set of information; an information model is a set of information containers.
- The 2018 federation definition and 2026 DIS proposal must remain edition-distinguished.
- UK National Annex examples for revision, version, status and classification codes must not be represented as universal ISO requirements.
- buildingSMART identifies IFC 4.3.2.0 (IFC4.3 ADD2), published as ISO 16739-1:2024, as the latest official IFC version in its current public documentation.
- NIBS publishes the NBIMS-US COBie v3 specification portal, including structured data tables and formats; detailed schema conformance still requires version-specific checking.
- buildingSMART publishes BCF 3.0 XML and API releases; implementation and version compatibility still require specification-level checking.

## 5. GitHub Commits Made

All changes were committed directly to the repository's `main` branch and fetched back for verification.

1. `7e734ea08e9bfe09cae5cdc5e30dda30d9671d94` — Correct ISO 19650 series catalogue and revision status in BIM entry.
2. `cd90ef2691151a8178d95c6015979028c634ebbc` — Align BIM information requirement definitions with ISO 19650 terminology.
3. `f0ce62945e5b8914ff7d0e24c1f055362d52ad4c` — Correct BIM federation definition and workflow source references.
4. `4639a417dd2e14469f0ac79cc03720b49ae437b8` — Align Level of Information Need definition with ISO terminology.

Fetch-back QA confirmed the current file blob and the presence of the corrected text. The file still contains 48 unique entries and no missing expected fields.

## 6. Authoritative and Supporting Sources Checked

- ISO 19650-1:2018: https://www.iso.org/standard/19650-1
- ISO/DIS 19650-1: https://www.iso.org/standard/89703.html
- ISO 19650-2:2018: https://www.iso.org/standard/19650-2
- ISO/DIS 19650-2: https://www.iso.org/standard/89704.html
- ISO 19650-3:2020: https://www.iso.org/standard/19650-3
- ISO/DIS 19650-3: https://www.iso.org/standard/90358.html
- ISO 19650-4:2022: https://www.iso.org/standard/19650-4
- ISO 19650-5:2020: https://www.iso.org/standard/74206.html
- ISO 19650-6:2025: https://www.iso.org/standard/82705.html
- ISO 7817-1:2024: https://www.iso.org/standard/82914.html
- buildingSMART IFC official documentation: https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/
- buildingSMART BCF: https://technical.buildingsmart.org/standards/bcf/
- NIBS NBIMS-US COBie v3: https://nbims.nibs-wbdg.org/nbims/v3/cobie/
- UK BIM Framework Guidance Part D: https://www.ukbimframework.org/wp-content/uploads/2021/02/Guidance-Part-D_Developing-information-requirements_Edition-2.pdf

Access to public catalogue pages and previews does not equal access to every full licensed standard. No claim is made that inaccessible full texts have been reviewed.

## 7. Outstanding Work

1. Complete entry-by-entry technical and source verification for BIM-TG-001 to BIM-TG-048.
2. Check all formal definitions against the currently applicable published standard and distinguish published wording from draft DIS proposals.
3. Monitor the unified ISO/DIS 19650-2 revision project, ballot outcome and eventual publication. Do not cite a separate ISO/DIS 19650-3 without a current official ISO catalogue record.
4. Verify role, responsibility and process statements against relevant clauses in the applicable ISO 19650 parts.
5. Verify COBie v3 schema fields and conformance requirements against the full versioned specification.
6. Verify BCF 3.0 XML/API schemas, required fields and compatibility boundaries.
7. Verify IFC schema and exchange conformance against the selected implementation, schema version and applicable MVD or exchange requirements.
8. Review all cross-references, duplicate concepts, draft-only headwords and jurisdiction-specific examples.
9. Update verification statuses only when the evidence threshold is met. Do not promote an entry to VERIFIED merely because its wording has been edited.
10. Keep Myanmar Translation Review deferred until the English technical verification gate is substantially complete.

**Current decision:** BIM remains an English-first technical working draft. It is not approved for publication. No Myanmar translation has been approved by this audit.


## 8. Additional Verification Batch — BIM-TG-007 to BIM-TG-014

**Date:** 2026-12-31

The following entries were revised against accessible text of ISO 19650-2:2018 and UK BIM Framework guidance. They remain PARTIALLY VERIFIED; the full licensed standard and final revised edition have not been fully checked.

- **BIM-TG-007 — BEP:** Definition aligned with ISO 19650-2:2018, 3.1.3.1. Clarified the pre-appointment note and distinguished the BEP resource from separate capability/capacity, mobilization, risk and information-delivery resources.
- **BIM-TG-008 — Pre-appointment BEP:** Aligned with 3.1.3.1 Note 1 and 5.3.2; clarified tender-response purpose and distinction from post-appointment arrangements.
- **BIM-TG-009 — TIDP:** Definition aligned with 3.1.3.4 (“schedule of information containers and delivery dates, for a specific task team”); relationship to task teams and MIDP clarified.
- **BIM-TG-010 — MIDP:** Definition aligned with 3.1.3.3 (“plan incorporating all relevant task information delivery plans”); lead appointed party aggregation role and Clause 5.4.5 considerations clarified.
- **BIM-TG-011 — Responsibility Matrix:** High-level and detailed stages mapped to 5.3.2 and 5.4.2; clarified WHAT/WHEN/WHO allocation and distinction from RACI.
- **BIM-TG-012 — Project Information Standard:** Scope aligned with 5.1.4; clarified information exchange, structure/classification, Level of Information Need assignment and operational use considerations.
- **BIM-TG-013 — Information Protocol:** Definition and explanation aligned with 5.1.8; licence agreements, obligations, CDE, IP, liability and reuse considerations clarified. Legal effect remains jurisdiction- and contract-dependent.
- **BIM-TG-014 — Information Production Methods and Procedures:** Scope aligned with 5.1.5; clarified the four matters the appointing party is to consider and avoided implying a universal standalone document template.

### Evidence used for this batch

- ISO 19650-2:2018, accessible text of clauses 3.1.3.1–3.1.3.4, 5.1.4, 5.1.5, 5.1.8, 5.3.2, 5.4.2, 5.4.4 and 5.4.5.
- UK BIM Framework Guidance Part 2, Edition 4 (April 2020), Section 5 (BEP).
- UK BIM Framework Guidance Part F, Edition 1 (September 2020), Sections 3 and 4 (responsibility matrices, TIDP and MIDP).
- CEN/TR 17439:2020, Section 5.4 (information delivery plans).

The accessible ISO text is a secondary-hosted preview/copy and is not a substitute for the licensed official standard. Clause-level final verification remains outstanding.

### Corrections and limitations

- Earlier progress wording suggesting that a separate ISO/DIS 19650-3 was listed is corrected. The official ISO/DIS 19650-2, Edition 2 record states that it is intended to replace both ISO 19650-2:2018 and ISO 19650-3:2020. No separate current ISO/DIS 19650-3 record was established in this audit.
- The revised Part 2 is still a DIS draft; it is not a published replacement. Current published Parts 2 and 3 remain the baseline until ISO publishes a replacement.
- No entry in this batch has been promoted to VERIFIED or approved for publication.


**ISO transition correction source:** Official ISO/DIS 19650-2, Edition 2 catalogue record: https://www.iso.org/obp/ui?_escaped_fragment_=iso%3Astd%3Aiso%3A19650%3A-2%3Adis%3Aed-2%3Av1%3Aen. This draft record states that it cancels and replaces ISO 19650-2:2018 and ISO 19650-3:2020; it does not establish publication of a replacement.


## 9. Additional Verification Batch — BIM-TG-016 to BIM-TG-020

**Date:** 2026-12-31

The following five entries were reviewed against accessible published-standard text, official catalogue records and standards guidance. The working draft was updated; statuses were not promoted to VERIFIED.

- **BIM-TG-016 — Employer's Information Requirements (Legacy Terminology):** The historical definition is tied to PAS 1192-2:2013, 3.21, which defines EIR as a pre-tender document specifying information to be delivered and standards/processes to be adopted by the supplier. Clauses 5.1.4, 5.2 and 5.3 support its tender/procurement role. BSI records PAS 1192-2:2013 as withdrawn on 2019-01-18 and replaced by BS EN ISO 19650-1 and -2. The entry distinguishes legacy Employer's Information Requirements from current ISO 19650-1:2018 Exchange Information Requirements (3.3.6). Status remains LEGACY, with historical definition verified but editorial scope check pending.
- **BIM-TG-017 — Asset Information Model (AIM):** Definition aligned with ISO 19650-1:2018, 3.3.9: information model relating to the operational phase. Clarified that an information model is a set of structured and unstructured information containers (3.3.8), not merely a 3D model or database. Draft DIS wording is not substituted for the published definition.
- **BIM-TG-018 — Project Information Model (PIM):** Definition aligned with ISO 19650-1:2018, 3.3.10: information model relating to the delivery phase. Added Note 1 context about conveying design intent or the virtual representation of the asset to be constructed.
- **BIM-TG-019 — Common Data Environment (CDE):** Definition aligned with ISO 19650-1:2018, 3.3.15. Clarified the distinction between CDE workflow (processes) and CDE solution (technology), with CEN/TR 17439:2020, 5.8 supporting multiple distributed technological solutions.
- **BIM-TG-020 — Information Container:** Definition aligned with ISO 19650-1:2018, 3.3.12. Restored the published 2018 examples and Notes 1–3. Removed "data record" and "data point" as examples because those appear in the later DIS draft wording, not the published 2018 definition.

### Evidence used for this batch

- ISO 19650-1:2018, accessible text of 3.3.8–3.3.12 and 3.3.15; official ISO catalogue record confirms the 2018 edition remains published/current while the revision is under development.
- PAS 1192-2:2013, accessible text of 3.21, 5.1.4, 5.2 and 5.3.
- BSI catalogue record for PAS 1192-2:2013 (withdrawn 2019-01-18; replaced by BS EN ISO 19650-1 and -2).
- PD 19650-0:2019, transition guidance explaining withdrawal of the UK predecessor standards and transition to ISO 19650.
- CEN/TR 17439:2020, Sections 5.6 and 5.8.
- UK BIM Framework GIIG Glossary.

### Evidence limitations

Accessible standard text and public previews were used for targeted clause checking. This does not substitute for a full licensed-standard review, including applicable national annexes, amendments and the final revised edition. Definitions in ISO/DIS 19650-1 are draft-only and have not been treated as normative published wording.

No new entry in this batch has been promoted to VERIFIED. The legacy entry remains explicitly LEGACY.


## 10. Latest Fetch-back QA — 2026-12-31

After the BIM-TG-016–020 revision and the progress-report update, both files were fetched again from the repository.

- Working draft blob: `a43b723c11102a945397cce37b4a931304b438c0`.
- Progress report blob: `4bf2d1f62bd04d9a4f55263bf26f19f4f2be8f66` (before this QA-note update).
- Entry count: 48.
- Unique IDs: 48.
- Missing expected fields: 0.
- Status distribution: 47 PARTIALLY VERIFIED; 1 LEGACY.
- BIM-TG-016 historical PAS definition and current ISO EIR distinction present.
- BIM-TG-017 and BIM-TG-018 mapped to ISO 19650-1:2018, 3.3.9 and 3.3.10.
- BIM-TG-019 CDE workflow/solution distinction present.
- BIM-TG-020 retains published 2018 wording and explicitly excludes later DIS-only examples from its normative definition.

The report's obsolete reference to a separate ISO/DIS 19650-3 catalogue record and its old unresolved-overlap action have been corrected. No status has been upgraded to VERIFIED. The BIM section remains a working draft, not publication-approved.
