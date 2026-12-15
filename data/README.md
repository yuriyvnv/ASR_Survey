# Data — *When Does Synthetic Data Improve ASR? A Systematic Review*

Screening decisions, exclusion reasons, and extracted data for the review published in **Artificial Intelligence Review**. See the [root README](../README.md) for methodology and the PRISMA flow.

## Files

| File | Records | Role |
|---|---|---:|---|
| `final_survey_taxonomy.csv` | 211 | **Main dataset** — full-text decisions, exclusion reasons, technical summaries, 14 free-label facets, and taxonomy-normalized categories. |
| `final_survey_fulltext.csv` | 211 | Same as above **without** the `*_cat` taxonomy columns (free labels only). |
| `final_survey.csv` | 312 | Abstract-stage corpus — title/abstract decisions, exclusion reasons, abstracts, abstract-stage facet labels (299 assessed + 13 removed before abstract stage). |
| `Union_deduped_all.csv` | 1,233 | Screening master — every deduplicated record from Scopus + Google Scholar, with title- and abstract-stage decisions and second-reviewer notes. |

## Conventions

- `;` is the delimiter in the three `final_survey*` files (never inside fields); `Union_deduped_all.csv` is `,`-separated.
- Multi-value cells use `" | "` as separator; `other:<value>` marks free-form values outside the controlled vocabulary.
- `RecID` is the stable join key across all files and the PDF filenames in `papers/` (4-digit zero-padded).
- No row is ever deleted: excluded records are kept with their coded reason (PRISMA audit trail).

## Final full-text dataset (`final_survey_taxonomy.csv` / `final_survey_fulltext.csv`)

| Column | Content |
|---|---|
| `FT_State` | `approved` (verified) or `pre-ruled` / `pre-ruled-unavailable` (decided without full text, see below) |
| `FT_Decision` / `FT_Exclude_Reason` | `include` / `exclude` + coded reason: `no-synthetic-speech` · `synthesis-not-for-ASR` · `not-ASR` · `detection-spoofing` · `no-method-no-result` · `non-research` · `ineligible-type` · `non-English` · `duplicate` · `full-text-unavailable` |
| `Scope_Path` | `generation` · `filtering-synthetic` · `filtering-real` · `generation+filtering` |
| `Technical_Summary` | 200–400-word strictly factual summary (included records only) |
| `<Facet>_label` / `<Facet>_detail` | Free-form bottom-up label + ≤25-word specifics for 14 facets: Contribution_Type, Augmentation_Family, Generation_Technique, Quality_Filtering, RealSynthetic_Integration, Diversity_Dimension, Model_Architecture, Model_Scale, Language_Coverage, Domain_UseCase, Evaluation, Reported_Outcome, Reproducibility, Key_Comparison |
| `Flags` | Borderline / edge-case notes flagged for author review |
| `Review_Verdict` | Independent-verification outcome (`approve`) |

### Taxonomy category columns (`final_survey_taxonomy.csv` only)

| Column | Controlled values (multi-value cells joined by ` \| `) |
|---|---|
| `Contribution_Type_cat` | `generation-method` · `filtering-selection-method` · `integration-training-method` · `empirical-study` · `dataset-benchmark` · `system-toolkit` · `semi-supervised-framework` |
| `Generation_Technique_cat` | `ar-neural-tts` · `nar-neural-tts` · `codec-lm-tts` · `flow-vae-tts` · `diffusion-flowmatching-tts` · `dnn-parametric-tts` · `concatenative-parametric` · `gan-speech` · `gan-refinement` · `vocoder-free-latent` · `voice-conversion` · `signal-processing` · `real-audio-recombination` · `not-applicable` |
| `Augmentation_Family_cat` | `synthetic-augmentation` · `real-data-selection-filtering` · `pseudo-label-self-training` · `machine-speech-chain` · `text-only-adaptation` · `test-time-conversion` |
| `Quality_Filtering_cat` | `none` · `confidence-posterior-scoring` · `model-agreement-consensus` · `embedding-similarity-selection` · `wer-cer-threshold` · `active-learning-submodular` · `lm-scoring` · `learned-verification` · `rule-based-heuristic` |
| `RealSynthetic_Integration_cat` | `synthetic-only` · `pool-mix` · `staged-pretrain-finetune` · `joint-consistency-loss` · `regularized` · `test-time-substitution` · `not-applicable` |
| `Diversity_Dimension_cat` | `speaker` · `accent-dialect` · `prosody-style` · `acoustic-noise-channel` · `lexical-content` · `language` · `domain` · `age-demographic` · `pathology-severity` · `not-reported` |
| `Model_Paradigm_cat` | `ctc` · `attention-enc-dec` · `transducer` · `hybrid-hmm-dnn` · `llm-decoder-asr` · `not-applicable` |
| `Model_Encoder_cat` | `transformer` · `conformer` · `ssl` · `rnn-lstm` · `cnn` · `tdnn` · `not-applicable` |
| `Domain_UseCase_cat` | `general-read` · `conversational` · `low-resource-language` · `atypical-pathological` · `accented-l2` · `children` · `domain-specific` · `code-switching` · `keyword-voice-search` · `personalized-adaptation` · `multi-talker-overlapped` |

## Screening-stage files

**`final_survey.csv`** — key columns: `Title_Pass` / `Abstract_Include` (`yes` / `uncertain` / `no`), `Exclude_Reason`, `Abstract` (+ `Abstract_Status`, `Abstract_Source`), bibliographic metadata, and 12 abstract-stage facet columns (provisional, superseded by the full-text facets above).

**`Union_deduped_all.csv`** — the 1,233-record master: bibliographic metadata (incl. `Source_DB`, `In_Scopus`, `In_Scholar`, `Queries_found`), the same title/abstract decision columns, and `Reviewer2_Suggestion` / `Reviewer2_Severity` / `Reviewer2_Note` (second-screener adjudication notes).
