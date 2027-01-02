# BD Cyber Law Dataset (2006–2026)

A source-grounded, provenance-tracked research dataset covering **9 primary Bangladesh cyber law statutes and amendments (2006–2026)**, built from official Bangladesh Gazette PDFs (`159` pages, `332` provisions).

> **Project Status:** **In Progress (`239/332` provisions — `72.0%` / `522` atomic rule records draft-annotated)** — Corpus verification, temporal versioning, atomic unit extraction, English dataset standardization, and **7 of 9 Acts** (`ICT2006`, `ICT_AMEND_2009`, `ICT_AMEND_2013`, `DSA2018`, `CSA2023`, `CSO_AMEND_2025`, `CSA_AMEND_2026`) are 100% draft-annotated (`status: "draft_llm"`). Pilot sections (`S1–S5`) are complete for the remaining 2 Acts (`93` provisions left). Human annotation, agreement evaluation, and downstream modeling have **not** started yet.

---

## 1. System Overview

This workspace organizes Bangladeshi cyber legislation across four traceable layers:

1. **Primary Sources (`sources/`)** — Immutable official Bengali Gazette PDFs (`9`) and secondary reference PDFs (`3`), indexed by SHA-256 checksums in `sources_manifest.csv`.
2. **Verified Provisions (`provisions/`)** — All `332` extracted provisions in original Bengali (`provisions/original/` + CSV mirrors in `provisions/original_csv/`) and a clean, English-only international dataset (`provisions/en/`).
3. **Temporal & Structural Layers (`temporal/`, `extracted_data/`)** — Event-based legislative amendment history (`55` events, `37` version records, `11` reconstructed versions, `10` quarantined `BLOCKED` 2013 windows) and deterministic structural/atomic segmentation (`2,173` units, `1,588` rule candidates, `3,700` character-level evidence spans).
4. **Annotation Workspace (`annotation_workspace/draft_annotations/`)** — Five-dimension **LLM draft** annotations (`status: "draft_llm"`) covering **`239 / 332` provisions (`522` atomic rule records)** across all 9 Acts (**7 Acts 100% complete**; `S1–S5` pilot complete on the remaining 2 Acts), prepared for independent human review against `schemas/canonical_annotation_schema.json`.

**Language Policy:** Primary legal authority remains the original **Bengali Gazettes** (`sources/gazettes/`). Analytical datasets (`provisions/en/`, `annotation_workspace/draft_annotations/`) are stored strictly in **English (`0` Bengali characters)** and linked back to original Bengali records via `source_text_sha256`, `pdf_pages`, and `gazette_pages`.

---

## 2. Legislative Corpus (9 Instruments, 332 Provisions)

| # | `act_id` | Statute | Enactment / Gazette Date | Sections | PDF Pages | English Text Basis | Draft Annotated |
| - | --- | --- | --- | ---: | ---: | --- | --- |
| 1 | `ICT2006` | Information and Communication Technology Act, 2006 (Act 39 of 2006) | `2006-10-08` | 90 | 35 | Faithful translation from BN Gazette | **`90/90` (196 records — DONE)** |
| 2 | `ICT_AMEND_2009` | ICT (Amendment) Act, 2009 (Act 41 of 2009) | `2009-07-09` *(eff. `2006-10-08`)* | 2 | 2 | Faithful translation from BN Gazette | **`2/2` (2 records — DONE)** |
| 3 | `ICT_AMEND_2013` | ICT (Amendment) Act, 2013 (Act 42 of 2013) | `2013-10-09` | 10 | 3 | Faithful translation from BN Gazette | **`10/10` (13 records — DONE)** |
| 4 | `DSA2018` | Digital Security Act, 2018 (Act 46 of 2018) | `2018-10-08` | 62 | 24 | Official Govt. English Gazette (`S.R.O. 310-Law/2019`) | **`62/62` (155 records — DONE)** |
| 5 | `CSA2023` | Cyber Security Act, 2023 | `2023-09-18` | 60 | 24 | Faithful translation from BN Gazette | **`60/60` (138 records — DONE)** |
| 6 | `CSO2025` | Cyber Security Ordinance, 2025 (Ord. 25 of 2025) | `2025-05-21` | 51 | 32 | Faithful translation from BN Gazette | `5/51` (`S1–S5`, 6 records) |
| 7 | `CSO_AMEND_2025` | Cyber Security (Amendment) Ordinance, 2025 (Ord. 54 of 2025) | `2025-10-22` | 3 | 2 | Faithful translation from BN Gazette | **`3/3` (4 records — DONE)** |
| 8 | `CSA2026` | Cyber Security Act, 2026 (Act 81 of 2026) | `2026-04-10` *(eff. `2025-05-21`)* | 52 | 36 | Faithful translation from BN Gazette | `5/52` (`S1–S5`, 6 records) |
| 9 | `CSA_AMEND_2026` | Cyber Security (Amendment) Act, 2026 (Act 99 of 2026) | `2026-07-01` | 2 | 1 | Faithful translation from BN Gazette | **`2/2` (2 records — DONE)** |
| | **Total** | **9 Instruments** | **2006–2026** | **332** | **159** | **English-only (`0` BN chars)** | **`239/332` (522 records)** |

> **Missing Primary Source:** `ICT (Amendment) Ordinance, 2013` (`Ordinance No. 4 of 2013`), referenced by `ICT_AMEND_2013` s. 10, is not available in `sources/gazettes/`. See `sources/missing_sources.md`.

---

## 3. Workflow & Processes Completed

1. **Gazette Acquisition & Checksum Indexing** — Collected 9 official Bengali Gazette PDFs and 3 reference PDFs; verified SHA-256 hashes in `sources/sources_manifest.csv` (`12/12` match).
2. **Bengali Text Extraction & Visual Verification** — Extracted all `332` provisions with exact `source_text_sha256`, `pdf_pages`, and `gazette_pages`; visually checked against the official Gazettes and corrected extraction mismatches (`DSA2018`: 7 fixes, `CSA2023`: 4 colon fixes, `ICT2006`: 3 fixes, `CSA2026`: 1 dash fix) while preserving genuine Gazette typos verbatim (e.g., `ICT2006` s. 57/69(6)/71).
3. **Canonical Schema Definition (v2.0)** — Standardized annotation dimensions (`OBLIGATION`, `PROHIBITION`, `PERMISSION`, `PRIVILEGE_LIBERTY`, `NO_EXPLICIT_NORM`, `UNKNOWN`; statutory succession enums; separated temporal metadata) in `schemas/canonical_annotation_schema.json`.
4. **Event-Based Temporal Versioning** — Modeled `55` legislative events, `16` amendment operations, and `37` provision version records (`16` original, `11` deterministically reconstructed derived versions, `10` quarantined `BLOCKED` 2013 intervals) in `temporal/`.
5. **Structural & Atomic Unit Extraction** — Segmented original and reconstructed provisions into `2,173` structural units, `1,588` atomic rule candidates, and `3,700` zero-based character-offset evidence spans in `extracted_data/`.
6. **English-Only Dataset Construction** — Built `provisions/en/` (`332` sections): used the official government English text for `DSA2018` (`62/62`, polishing PDF kerning/hyphenation artifacts including `Act V of 1898`), and produced faithful English translations from the verified Bengali Gazettes for the remaining 8 Acts (`270/270`), retaining exact `source_text_sha256` links to `provisions/original/`.
7. **Five-Dimension Draft Annotation (Pilot + 7 Complete Acts)** — Annotated `37` initial pilot provisions one by one, then completed all remaining sections of `ICT2006` (`S6–S90`), `ICT_AMEND_2013` (`S6–S10`), `DSA2018` (`S6–S62`), and `CSA2023` (`S6–S60`) in verified batches (exact contiguous `evidence_quote_en` substrings, `0` ellipses), reaching **`239 / 332` provisions (`522` records)** in `annotation_workspace/draft_annotations/*.json` — all explicitly marked `status: "draft_llm"` pending human review.
8. **End-to-End Cross-Check Validation** — Verified PDF checksums & page bounds → original BN SHA-256 & CSV parity → English dataset parity & `DSA_2018_ref.pdf` anchor match → `ICT2006` (`90/90`), `ICT_AMEND_2013` (`10/10`), `DSA2018` (`62/62`), and `CSA2023` (`60/60`) exact quotes, `5_succession` edges, repeal/savings/abatement mappings, and schema compliance (`0` errors).

---

## 4. Repository Structure & File Inventory

```text
BD_Cyber_Law_Dataset/
├── README.md
├── .gitignore
├── original_documents/
│   ├── Law_AI_proposal.pdf                  # Original research proposal
│   └── Law_AI_Instruction_Bangla.pdf        # Original Bengali annotation guide
├── sources/
│   ├── gazettes/                            # 9 immutable official Bengali Gazette PDFs (159 pp.)
│   │   ├── 01_2006-10-08_ICT_Act_2006_Act39.pdf
│   │   ├── 02_2009-07-09_ICT_Amendment_2009_Act41.pdf
│   │   ├── 03_2013-10-09_ICT_Amendment_2013_Act42.pdf
│   │   ├── 04_2018-10-08_DSA_2018_Act46.pdf
│   │   ├── 05_2023-09-18_CSA_2023.pdf
│   │   ├── 06_2025-05-21_Cyber_Security_Ordinance_2025_Ord25.pdf
│   │   ├── 07_2025-10-22_Cyber_Security_Amendment_Ord_2025_Ord54.pdf
│   │   ├── 08_2026-04-10_Cyber_Security_Act_2026_Act81.pdf
│   │   └── 09_2026-07-01_Cyber_Security_Amendment_2026_Act99.pdf
│   ├── reference/                           # 3 secondary reference PDFs
│   │   ├── DSA_2018_ref.pdf                 # Official Govt. English Gazette (S.R.O. 310-Law/2019)
│   │   ├── ICT_Act_2006_bn_ref.pdf          # Secondary Bengali reference
│   │   └── ICT_Act_2006_en_ref.pdf          # Secondary English reference (contains errors; NOT used)
│   ├── sources_manifest.csv                 # 12 rows: paths, dates, pages, sizes, SHA-256
│   └── missing_sources.md                   # Tracks missing Ordinance No. 4 of 2013
├── provisions/
│   ├── original/                            # Verified Bengali JSONs (9 act files + merged all_9_acts_full.json)
│   ├── original_csv/                        # Synchronized CSV mirrors (9 act files + all_3_acts_complete.csv + all_9_acts_full.csv)
│   └── en/                                  # English-only dataset (9 *_en.json + all_9_acts_en_full.json + all_9_acts_en_full.csv)
├── temporal/
│   ├── amendment_event_inventory.json/.csv  # 55 legislative events
│   ├── amendment_operations.json            # 16 explicit amendment operations
│   ├── provision_version_history.json       # 9 act lifecycles, 37 version records (16 orig, 11 derived, 10 BLOCKED)
│   ├── reconstructed_amended_provisions.json # 11 deterministically reconstructed amended provisions
│   ├── temporal_gap_register.csv            # 12 unresolved temporal/legal gaps
│   └── temporal_review_queue.json           # 25 review events, 12 review gaps
├── extracted_data/
│   ├── structural_hierarchy.json            # 9 acts, 12 hierarchy levels
│   ├── atomic_units.json/.csv               # 2,173 structural units (2,039 non-derived + 134 derived *_v2)
│   ├── atomic_rule_candidates.json          # 1,588 atomic rule candidates (unreviewed / flagged)
│   ├── evidence_spans.json                  # 3,700 zero-based Unicode character-offset spans
│   ├── extraction_manifest.csv              # 353 manifest entries
│   └── extraction_review_queue.json         # 537 review queue items + 10 blocked/excluded versions
├── schemas/
│   └── canonical_annotation_schema.json     # Canonical Annotation Schema v2.0 (JSON Schema)
└── annotation_workspace/
    └── draft_annotations/                   # 5-dimension LLM draft annotations (239/332 provisions, 522 records)
        ├── ict_act_2006.json                # 90/90 provisions, 196 records (DONE)
        ├── ict_amendment_2009.json          #  2/ 2 provisions,   2 records (DONE)
        ├── ict_amendment_2013.json          # 10/10 provisions,  13 records (DONE)
        ├── dsa_2018.json                    # 62/62 provisions, 155 records (DONE)
        ├── csa_2023.json                    # 60/60 provisions, 138 records (DONE)
        ├── cso_2025.json                    #  5/51 provisions,   6 records (pilot)
        ├── cso_amendment_2025.json          #  3/ 3 provisions,   4 records (DONE)
        ├── csa_2026.json                    #  5/52 provisions,   6 records (pilot)
        └── csa_amendment_2026.json          #  2/ 2 provisions,   2 records (DONE)
```

---

## 5. Pilot Draft Annotation Format (`five_dimensions`)

Each entry in `annotation_workspace/draft_annotations/*.json` represents **one atomic normative rule** (`rule_seq: 1, 2, ...`):

```json
{
  "provision_id": "CSO2025_S1",
  "act_id": "CSO2025",
  "section_number": 1,
  "rule_seq": 1,
  "heading_en": "Short title and commencement",
  "text_en": "...",
  "five_dimensions": {
    "1_scope": { "subject": "...", "action": "...", "object": "...", "jurisdiction": "..." },
    "2_condition": { "present": "yes | no | unknown", "text_en": null },
    "3_deontic": { "deontic_modality": "OBLIGATION | PROHIBITION | PERMISSION | PRIVILEGE_LIBERTY | NO_EXPLICIT_NORM | UNKNOWN", "evidence_quote_en": "..." },
    "4_validity": { "effective_from": "YYYY-MM-DD", "effective_to": "YYYY-MM-DD | null", "temporal_uncertainty": false, "note": null },
    "5_succession": [
      { "relation": "AMENDS | REPEALS | REPLACES | SAVES | INSERTS | OMITS | CORRESPONDS_TO | UNKNOWN", "related_provision_id": "...", "target_scope": "clause | sub_section | section | chapter | schedule | whole_act | unknown", "certainty": "explicit | implied_requires_review | uncertain", "evidence_quote_en": "..." }
    ]
  },
  "review": {
    "status": "draft_llm | human_pending | verified | adjudicated | hold",
    "annotator_id": "LLM_DRAFT",
    "reviewer_id": null,
    "annotated_date": "2026-12-31",
    "uncertainty_flag": false,
    "uncertainty_note": null
  }
}
```

**Current Distribution (`239` provisions / `522` records):**
- `deontic_modality`: `OBLIGATION` (226), `PERMISSION` (127), `NO_EXPLICIT_NORM` (85), `PROHIBITION` (75), `PRIVILEGE_LIBERTY` (9)
- `5_succession[].relation`: `REPEALS` (527), `SAVES` (137), `AMENDS` (21), `CORRESPONDS_TO` (6), `INSERTS` (3), `OMITS` (2)
- Flagged for review: `uncertainty_flag: true` (`191/522`), `temporal_uncertainty: true` (`106/522`)

---

## 6. Validation Summary & Known Limitations

**Verified Checks (0 errors):**
- `sources_manifest.csv` ↔ PDF SHA-256: `12/12` match; `159` Gazette pages in range.
- `provisions/original/` ↔ `all_9_acts_full.json` ↔ `original_csv/` (`11` files): `332/332` SHA-256, text, and word-count match.
- `provisions/original/` ↔ `provisions/en/` (`*_en.json`, `all_9_acts_en_full.json`, `all_9_acts_en_full.csv`): `332/332` provenance SHA-256, dates, pages, and `en_word_count` match; `0` Bengali chars; `0` placeholders. Spacing typo `Act Vof 1898` fixed to `Act V of 1898` across `dsa_2018_en.json`, `all_9_acts_en_full.json`, `all_9_acts_en_full.csv`, and `draft_annotations/dsa_2018.json`.
- `annotation_workspace/draft_annotations/`: `9/9` files, `239/332` provisions, `522/522` records match `text_en` verbatim (`0` Bengali chars, `0` placeholders).
  - `ICT2006` (`90/90`, `196` records): `S6–S90` `190/190` exact contiguous quotes; `34/34` succession edges verified; all `10` `2013` `BLOCKED`-window sections flagged `temporal_uncertainty: true`.
  - `ICT_AMEND_2013` (`10/10`, `13` records): `S6–S10` exact contiguous quotes verified; `S10` leaves `related_provision_id: null` for missing `Ordinance No. 4 of 2013`.
  - `DSA2018` (`62/62`, `155` records): `S6–S62` `149/149` exact contiguous quotes; `208/208` succession edges verified (including `8/8` abated ss. `21, 24–29, 31` via `CSO_AMEND_2025_S3`, and `S61` repeal/savings of `ICT2006` ss. `54–57, 66`).
  - `CSA2023` (`60/60`, `138` records): `S6–S60` `132/132` exact contiguous quotes; `410/410` succession edges verified (`9/9` saved ss. `17–20, 22–23, 30, 32, 35`; `9/9` abated ss. `21, 24–29, 31, 34`; `S59` repeal/savings of `DSA2018`).
- `temporal/` original version SHAs: `16/16` match (`11` derived, `10` `BLOCKED`); `extracted_data/atomic_units.json` original SHAs: `1,978/1,978` match (`134` derived `*_v2`, `61` wrappers).

**Known Limitations (preserve for transparency):**
- **No human gold labels yet:** All `522` draft records (`239` provisions) are `draft_llm`, not human-verified gold data.
- **Missing historical source:** `Ordinance No. 4 of 2013` is missing; `10` affected 2013 intervals remain `BLOCKED`.
- **Legacy PDF encoding:** 8 of 9 Bengali Gazette PDFs use legacy Bijoy encoding (non-Unicode text layer); only `05_2023-09-18_CSA_2023.pdf` contains Unicode Bengali text.
- **Legal review flags on English translations:** 8 of 9 Acts are faithful translations pending formal legal review (`DSA2018` uses the official English Gazette). Minor OCR artifacts in parenthesized terms/citations inside `CSO2025_S2`, `CSO2025_S25`, `CSA2026_S2`, and `CSA2026_S25` are flagged for final visual verification.
- **Minor pilot draft conventions to standardize before scaling:** (1) clarify `5_succession` edge directionality (`source → target` vs. bidirectional, e.g., `CSO2025_S2` ↔ `CSO_AMEND_2025_S2`), (2) add explicit `DSA2018_S61` repeal edges to `ICT_AMEND_2013_S2–S4`, (3) add symmetric `CORRESPONDS_TO` edges if needed beyond `CSA2026`, and (4) split `...` / `; `-joined quotes into contiguous character-offset spans for automated span evaluation.

---

## 7. Next Steps (When Resuming)

1. **Standardize Pilot Draft Conventions** — Resolve the 4 minor consistency items above in `annotation_workspace/draft_annotations/`.
2. **Independent Human Calibration & Adjudication** — Have two independent human annotators review the draft annotations (separating annotator files so judgments remain independent), compute inter-annotator agreement (Cohen's Kappa, F1, span overlap), and adjudicate disagreements via a qualified legal reviewer.
3. **Final Legal Verification of Translations & Gaps** — Visually verify the OCR-flagged clauses (`CSO2025`/`CSA2026` ss. 2 & 25), review non-official English translations, and acquire `Ordinance No. 4 of 2013` if published online/in archives.
4. **Scale Remaining Draft & Pair Annotations** — Complete `five_dimensions` annotations for the remaining **`93` provisions** (`CSO2025`: 46, `CSA2026`: 47) and create verified cross-provision relation/pair annotations (`RELATED` / `NOT_RELATED` / `UNCERTAIN`; `COMPATIBLE` / `CONTRADICTION` / `EXCEPTION` / `UNDETERMINED` / `NOT_APPLICABLE`).
5. **Evaluation & Modeling** — Only after human-approved gold data is finalized, proceed to benchmark splits, error-injection experiments, and model evaluation.

---

## 8. Research Integrity Rules

- Never overwrite `sources/gazettes/` or alter original Bengali text in `provisions/original/`.
- Never promote `draft_llm` annotations to `verified` or `gold` without documented human review.
- Keep `BLOCKED` temporal intervals quarantined until backed by official primary Gazette sources.
