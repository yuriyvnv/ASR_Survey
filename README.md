# When Does Synthetic Data Improve Automatic Speech Recognition? A Systematic Review of Generation, Integration, and Data Curation

Supplementary data repository for the paper published in **Artificial Intelligence Review**.

**Corresponding author:** Yuriy Perezhohin — NOVA IMS, Universidade NOVA de Lisboa

**Citation:** Perezhohin, Y., et al. (2026). *When Does Synthetic Data Improve Automatic Speech Recognition? A Systematic Review of Generation, Integration, and Data Curation.* Artificial Intelligence Review. DOI: *[to be added]*

---

## Repository contents

| Path | Description |
|---|---|
| `data/final_survey_taxonomy.csv` | **Main dataset.** All 211 full-text records: screening decisions, coded exclusion reasons, technical summaries, 14 free-label extraction columns, and taxonomy-normalized category columns. |
| `data/final_survey_fulltext.csv` | The same 211 records without the taxonomy category columns (free labels only). |
| `data/final_survey.csv` | Abstract-stage corpus (312 records): title/abstract screening decisions, exclusion reasons, abstracts, and abstract-stage facet labels. |
| `data/Union_deduped_all.csv` | Screening master file — all 1,233 deduplicated records from Scopus + Google Scholar, with title- and abstract-stage decisions (`Title_Pass`, `Abstract_Include`, `Exclude_Reason`) and second-reviewer notes. |
| `Exclusion_Justification.md` | Narrative justification of every exclusion ground, per PRISMA 2020, with stage-by-stage reconciliation of all counts. |
| `papers/` | Full-text PDFs of the 201 retrieved reports, named `RecID_Surname_Year.pdf` (RecID = join key across all files). |

## Methodology summary

- **Design:** systematic review reported per **PRISMA 2020**; window **2016–2026**; sources **Scopus + Google Scholar**; two Boolean queries (Q1 generation / Q2 filtering & curation).
- **Scope rule:** a record is in scope iff synthetic speech is *generated* (TTS, voice conversion, GAN, diffusion, LLM→TTS) for/with ASR, **or** the paper contributes filtering / selection / verification of ASR training data. Perturbation-only augmentation (e.g. SpecAugment), anti-spoofing, and TTS-for-its-own-sake are excluded.
- **Screening:** both stages (title, abstract) screened **independently by the authors**; inter-screener agreement **Cohen's κ = 0.958** (title), **κ = 0.977** (abstract); disagreements resolved by consensus.
- **Full text:** screening and 14-column data extraction performed by the authors; **every record independently verified** against the full text (verbatim quotes; table values checked against the PDF); mechanical validation (schema, quote matching, word counts) in code.

## PRISMA flow

1,485 identified → 252 duplicates removed → 1,233 title-screened → 299 abstract-assessed → 211 full-text sought → 201 retrieved (9 not retrieved, 1 duplicate) → 200 assessed for eligibility (1 ineligible publication type) → **164 included** (36 full-text exclusions with coded reasons).

Scope paths of the 164 included papers: **generation 103 · generation+filtering 27 · filtering-real 33 · filtering-synthetic 1**.

## Data dictionary (final CSVs, `;`-separated)

- `RecID` — stable record identifier; join key across all files, including PDF filenames.
- `FT_Decision` / `FT_Exclude_Reason` — full-text include/exclude decision and coded reason (`no-synthetic-speech` · `synthesis-not-for-ASR` · `not-ASR` · `detection-spoofing` · `no-method-no-result` · `non-research` · `ineligible-type` · `non-English` · `duplicate` · `full-text-unavailable`).
- `Scope_Path` — `generation` · `filtering-synthetic` · `filtering-real` · `generation+filtering`.
- `Technical_Summary` — 200–400-word strictly factual summary (included records only).
- `<Facet>_label` / `<Facet>_detail` — free-form bottom-up label + ≤25-word specifics for 14 facets: Contribution_Type, Augmentation_Family, Generation_Technique, Quality_Filtering, RealSynthetic_Integration, Diversity_Dimension, Model_Architecture, Model_Scale, Language_Coverage, Domain_UseCase, Evaluation, Reported_Outcome, Reproducibility, Key_Comparison.
- `*_cat` (taxonomy CSV only) — labels normalized to the consolidated taxonomy categories.
- `Flags` — borderline / edge-case notes flagged for author review; `Review_Verdict` — verification outcome.

## Notes

- Multi-value cells use `" | "` as separator; `;` is the CSV delimiter and never appears inside fields.
- The PDFs in `papers/` are provided to enable verification and reproducibility of the review; all rights remain with the original publishers.
