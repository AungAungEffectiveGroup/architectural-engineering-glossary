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

- Current audited file contains 48 entries, BIM-TG-001 through BIM-TG-048.
- Entry IDs are unique in the current file.
- All 48 entries contain the ten expected fields used by the working draft.
- Current internal status distribution: 47 PARTIALLY VERIFIED; 1 LEGACY (BIM-TG-016).
- No BIM entry is currently represented as fully VERIFIED.
- Structural completeness does not establish technical correctness or source sufficiency.

Current file blob after the latest audit changes: `4f58fbbc727b6b85f6f6268b22f22563a55387de`.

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

The entry now distinguishes published editions from draft revision projects ISO/DIS 19650-1, ISO/DIS 19650-2 and ISO/DIS 19650-3. A catalogue inconsistency remains unresolved: the ISO/DIS 19650-2 record says it will replace both ISO 19650-2:2018 and ISO 19650-3:2020, while the separate ISO/DIS 19650-3 record says it will replace ISO 19650-3:2020. No interpretation has been assumed. The entry remains PARTIALLY VERIFIED.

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
3. Resolve the apparent ISO/DIS 19650-2 and ISO/DIS 19650-3 replacement-scope overlap using an authoritative ISO/TC 59/SC 13 clarification.
4. Verify role, responsibility and process statements against relevant clauses in the applicable ISO 19650 parts.
5. Verify COBie v3 schema fields and conformance requirements against the full versioned specification.
6. Verify BCF 3.0 XML/API schemas, required fields and compatibility boundaries.
7. Verify IFC schema and exchange conformance against the selected implementation, schema version and applicable MVD or exchange requirements.
8. Review all cross-references, duplicate concepts, draft-only headwords and jurisdiction-specific examples.
9. Update verification statuses only when the evidence threshold is met. Do not promote an entry to VERIFIED merely because its wording has been edited.
10. Keep Myanmar Translation Review deferred until the English technical verification gate is substantially complete.

**Current decision:** BIM remains an English-first technical working draft. It is not approved for publication. No Myanmar translation has been approved by this audit.
