# Exclusion Statistics & Justification


This note documents **why records were excluded** at each screening stage, with defensible counts, and provides a paste-ready paragraph for the Methods section.

---

## 1. Screening flow (counts)

| Step | n |
|---|---|
| Records identified (Scopus 420 + Google Scholar 1,065; two queries Q1 *synthesis* / Q2 *filtering*) | 1,485 |
| Duplicates removed (normalized-title match; 29 within-Scopus, 83 within-Scholar, 140 cross-source) | 252 |
| **Unique records screened** | **1,233** |
| Excluded at **title** screening | 921 |
| Removed as ineligible publication type / language before abstract assessment | 13 |
| Records assessed at **abstract** screening | 299 |
| Excluded at **abstract** screening | 88 |
| **Retained for full-text** (169 include + 42 uncertain) | **211** |

Total excluded across the pipeline: **1,022** (921 + 13 + 88). Retained + excluded = 1,233 (reconciles).

Full-text-stage accounting — retrieval, eligibility, and full-text exclusions for the 211 retained — is in **§6** (full-text screening complete 2026-07-09: 164 included, 36 excluded).

---

## 2. Eligibility criteria (basis for every exclusion)

A record was **included** only if it met all of:
1. **Concerns ASR** — the outcome of interest is automatic speech recognition (WER/CER, transcription).
2. **Addresses the intervention** — it either (a) *generates* synthetic speech (TTS, voice conversion, GAN/diffusion, LLM-text→TTS) to train/adapt/augment ASR, **or** (b) contributes a method to *filter, select, score, or verify* data for ASR.
3. **Research of eligible form** — peer-reviewed paper or substantive preprint, in English, 2016–2026, retrievable.

Every exclusion below corresponds to the violation of one of these criteria. Citation count was never an eligibility factor.

---

## 3. Stage 1 — Title-screening exclusions (n = 921 of 1,233)

The title gate was deliberately **conservative**: a record was excluded only when its title was *clearly* outside scope; ambiguous, truncated, or uninformative titles were retained for abstract assessment (asymmetric-error principle — a wrong exclude is permanent, a wrong retain costs only one further read).

| Exclusion ground (protocol code) | Operational meaning | n | % of 921 |
|---|---|---:|---:|
| Task other than ASR (`not-ASR`) | Title indicates a different task — TTS/voice conversion for its own sake, speaker identification/verification, speech-emotion recognition, speech enhancement/separation, audiometric (human-listening) tests, or unrelated uses of the "ASR" initialism | 617 | 67.0% |
| No synthetic speech / no data-filtering (`no-synthetic-speech`) | Title concerns ASR but signals no *generated* speech and no synthetic-data filtering — e.g., perturbation-only augmentation (SpecAugment, speed/pitch/noise/reverb), or new acoustic/LM architectures on real data only | 160 | 17.4% |
| Off-topic / unrelated domain (`off-topic`) | Outside speech technology altogether | 90 | 9.8% |
| Non-English (`non-English`) | Record not in English | 46 | 5.0% |
| Synthetic-speech detection / anti-spoofing (`detection-spoofing`) | Involves synthetic speech, but the task is *detecting* it, not ASR | 8 | 0.9% |

> Title-level reasons are necessarily coarse (titles are short); the decisive, fine-grained reason assignment is made at the abstract stage (§5). Title decisions were audited by an independent second model (Cohen's κ = 0.958).

---

## 4. Pre-abstract eligibility removals (n = 13)

Thirteen title-eligible records were removed on inspection, before abstract screening, as ineligible by **publication type, language, or retrievability**:

| Ground | n | RecIDs |
|---|---:|---|
| Ineligible publication type — thesis/dissertation (8), book/textbook (1), one-page/extended abstract (1) | 10 | 454, 478, 509, 595, 859, 958, 1105, 1122, 1123, 1227 |
| Non-English full text | 1 | 1035 |
| Off-topic on inspection | 1 | 427 |
| Record not retrievable / not identifiable | 1 | 812 |

These violate the "eligible research form" criterion (theses/books/abstracts are not peer-reviewed primary articles of the required type, and are frequently non-retrievable or superseded by a published version).

---

## 5. Stage 2 — Abstract-screening exclusions (n = 88 of 299)

At the abstract stage, scope was applied **strictly** with full evidence. Exclusion reasons:

| Exclusion ground | Definition | n | % of 88 |
|---|---|---:|---:|
| Synthesis not in service of ASR (`synthesis-not-for-ASR`) | Synthetic speech *is* generated, but to serve another task — most often a TTS/voice-conversion system that uses ASR only as a component, evaluator, or reward (the ASR→TTS direction); also speaker anonymisation and speech-to-speech-translation output | 41 | 46.6% |
| No synthetic speech / no data-filtering contribution (`no-synthetic-speech`) | Concerns ASR but neither generates speech nor contributes a data filtering/selection/verification method (e.g., perturbation-only augmentation, pure text/LM augmentation, architecture-only work) | 26 | 29.5% |
| Task other than ASR (`not-ASR`) | The end task is not ASR (e.g., speech-emotion recognition, speech-to-text *translation* scored by BLEU, downstream summarisation) | 17 | 19.3% |
| Non-research (`non-research`) | Editorial, overview, or book chapter | 2 | 2.3% |
| Off-topic (`off-topic`) | Reviews ASR/TTS only as background; no synthesis/filtering contribution | 1 | 1.1% |
| Detection / anti-spoofing (`detection-spoofing`) | Synthetic-speech detection | 1 | 1.1% |

The dominant abstract-stage ground — *synthesis-not-for-ASR* (47%) — reflects the most common false-positive of the search: papers that pair "ASR" and "TTS/voice conversion" but in which **ASR serves the synthesis**, not the reverse. Direction-of-benefit was therefore the decisive criterion.

---

## 6. Stage 3 — Full-text retrieval & eligibility (complete; 2026-07-09)

Of the **211** records retained for full-text assessment, retrieval and eligibility are summarised below. Full-text screening and 14-column data extraction are **complete for all 200 assessed records**.

### 6.1 Reports sought vs. retrieved

| Step | n |
|---|---:|
| Reports sought for retrieval | 211 |
| Reports **not retrieved** (inaccessible after a 3-pass legal open-access resolver + manual NOVA-licensed retrieval) | 9 |
| Duplicate removed at full text (RecID 1088 = RecID 1087, same preprint) | 1 |
| **Reports retrieved (full text on file)** | **201** |

Reports not retrieved (PRISMA "reports sought for retrieval — not retrieved"), RecIDs: **23, 83, 105, 392, 603, 805, 824, 914, 1001**.

### 6.2 Full-text eligibility

| Step | n |
|---|---:|
| Reports retrieved | 201 |
| Excluded — **ineligible publication type** (Master's thesis; RecID 1212) | 1 |
| **Reports assessed for eligibility** | **200** |

### 6.3 Full-text screening outcomes (complete)

| Outcome | n |
|---|---:|
| **Included** | **164** |
| **Excluded** | **36** |
| **Assessed** | **200 of 200** |

Full-text exclusions (n = 36), by protocol code:

| Exclusion ground (protocol code) | n |
|---|---:|
| No synthetic speech / no data-filtering contribution (`no-synthetic-speech`) | 14 |
| Synthesis not in service of ASR (`synthesis-not-for-ASR`) | 11 |
| No original method or result (`no-method-no-result`) | 5 |
| Ineligible publication type — thesis (`ineligible-type`) | 4 |
| Task other than ASR (`not-ASR`) | 1 |
| Duplicate of an included record (`duplicate`) | 1 |

The dominant grounds mirror the abstract stage: synthetic speech generated for another task (ASR used only as an evaluator of TTS/VC, or unified multi-task speech-text LMs that never feed synthesized speech into ASR training), and ASR papers with neither generated speech nor a data-filtering contribution. Full-text inspection additionally surfaced four theses and one duplicate (an extended abstract restating an included paper) beyond the pre-ruled cases. Several excludes resolved abstract-stage calls the earlier stage could not — e.g. **RecID 85** reversed an abstract-stage *include* (synthetic *text* for a language model only, no speech generated).

### 6.4 Reconciliation

9 (not retrieved) + 1 (duplicate) + 1 (ineligible type) + 200 (assessed) = **211**.
Assessed 200 = **164 included + 36 excluded** (0 pending). The survey's included corpus is **164 papers**.

In `data/final_survey_fulltext.csv` these carry `FT_Decision = exclude` with reason codes `full-text-unavailable` (9), `duplicate` (1), and `ineligible-type` (1); all 200 assessed rows carry their full-text decision (0 pending).

Full-text screening and 14-field data extraction received every record an independent author review.

---

## 7. Reliability & quality assurance

- **Two-stage screening** against a fixed written protocol (codebook), re-read by every reviewer so decisions never depend on memory.
- **Independent dual review:** every record was screened by a first author and **re-adjudicated by a second author**. Abstract-stage agreement = 98.7%, **Cohen's κ = 0.977** ("almost perfect", Landis & Koch); title-stage κ = 0.958.
- **Conservative disagreement handling:** any unresolved disagreement defaulted to *retain* (carry to the next, more-informative stage), never to exclude.