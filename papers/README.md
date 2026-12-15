# Papers — full-text corpus

Full-text PDFs of the reports assessed in the systematic review (*When Does Synthetic Data Improve ASR?* — Artificial Intelligence Review). See the [root README](../README.md) for methodology.

## Contents

- **201 PDFs**, named `RecID_Surname_Year.pdf` — RecID is 4-digit zero-padded and is the join key to all files in [`data/`](../data/) (e.g. `0003_Shuyang_2023.pdf` ↔ `RecID = 3`).
- Composition: the **164 included** papers + **36** full-text exclusions (coded reasons in `data/final_survey_taxonomy.csv`) + **1** pre-ruled ineligible publication type (RecID 1212, a Master's thesis, on disk but not an eligible publication type).

## Coverage of the 211 full-text records

| Status | n | RecIDs / notes |
|---|---:|---|
| Retrieved (PDF in this folder) | 201 | — |
| Not retrieved | 9 | 23, 83, 105, 392, 603, 805, 824, 914, 1001 — inaccessible after a 3-pass legal open-access resolver (Unpaywall, OpenAlex, Semantic Scholar, arXiv, Crossref, DBLP, publisher landing pages) plus manual licensed retrieval; PRISMA "report not retrieved" |
| Duplicate | 1 | 1088 = 1087 (same preprint; 1087 is the retained record) |

## Note on use

The PDFs are provided to enable verification and reproducibility of the review's screening and extraction decisions. All rights remain with the original publishers; please check the applicable licenses before redistributing.
