# Gemma 3 1B PT on Turkish benchmarks

An independent reproduction attempt of the published `gemma-3-1b-pt` scores on the Turkish ARC, HellaSwag, PIQA and GSM8K sets released by [BILGEM-AI](https://huggingface.co/BILGEM-AI).

## Results

Run on 2026-12-11. All scores are percentages.

| Test | Questions | Measure | This run (gemma-3-1b-pt) | Published gemma-3-1b-pt | Published Bilge-1B |
|---|---|---|---|---|---|
| ARC | 1172 | `acc` | 24.15 | 32.34 | 43.34 |
| ARC | 1172 | `acc_norm` | 30.20 | 32.34 | 43.34 |
| HellaSwag | 1554 | `acc` | 45.88 | 39.66 | 45.97 |
| HellaSwag | 1554 | `acc_norm` | 50.39 | 39.66 | 45.97 |
| PIQA | 1838 | `acc` | 61.26 | 62.51 | 67.41 |
| PIQA | 1838 | `acc_norm` | 62.02 | 62.51 | 67.41 |
| GSM8K | 1319 | strict match | 0.91 | 0.30 | 28.89 |
| GSM8K | 1319 | flexible extract | 2.20 | 0.30 | 28.89 |

The published figures are the developer's own measurements (bilge.gov.tr). They were not re-run here.

## Setup

| | |
|---|---|
| Model | `google/gemma-3-1b-pt`, float32, BOS token added |
| Hardware | Google Colab, T4 GPU |
| Harness | `lm-eval` 0.4.13 |
| Batch size | 4 for multiple choice, 32 for GSM8K |

### Prompts

| Test | Prompt | Scoring |
|---|---|---|
| ARC | `Question: {Turkish question}\nAnswer:` | log-likelihood of each option text |
| PIQA | `Question: {Turkish goal}\nAnswer:` | log-likelihood of each solution text |
| HellaSwag | the question text with `[title]`-style tags removed, no labels | log-likelihood of each ending |
| GSM8K | 5 examples, then `Soru: {question}\nCevap:` | greedy generation, up to 512 tokens, stops at `Soru:` |

The English `Question:` / `Answer:` labels around Turkish text are a choice made here. `acc_norm` divides each option's log-likelihood by its length.

The GSM8K examples are the first five rows of the `GSM8K-TR` training split, using the translated question and translated answer.

### Versions

| Source | Split | Revision |
|---|---|---|
| `BILGEM-AI/ARC-Challenge-TR` | `test` | `a35a902c25cfc380058a10ed67d95e38966e2010` |
| `BILGEM-AI/Hellaswag-TR` | `train` (its only split) | `0f239a1f054e43dc228a56ee3fd3f6b8abe7fe88` |
| `BILGEM-AI/PIQA-TR` | `validation` | `6dc7d50c597973f539897230a7f41f8511461556` |
| `BILGEM-AI/GSM8K-TR` | `test`, examples from `train` | `5d316a31833d36bbece7f4c44088230883835838` |
| `google/gemma-3-1b-pt` | | `fcf18a2a879aab110ca39f8bffbccd5d49d8eb29` |

| Library | Version |
|---|---|
| `lm-eval` | 0.4.13 |
| `torch` | 2.14.1+cu130 |
| `transformers` | 5.24.1 |
| `datasets` | 5.0.1 |

`lm-eval` is set by the notebook. The other three were read from Colab after the run, not recorded during it.

## How this compares

- **PIQA** is within 0.5 points of the published `gemma-3-1b-pt` score (`acc_norm`).
- **ARC** is about 2 points lower (`acc_norm`).
- **HellaSwag** is 6 to 11 points higher. The published percentages also do not correspond to a whole number of correct answers out of 1554, so they may come from another version of the set or another scoring method.
- **GSM8K** is near zero in both.

The publisher's prompt format is unknown to us, and so is the number of examples used for GSM8K. These results show that our numbers differ, not that the published ones are wrong.

## Status of the notebook

The scores above came from this notebook before two later edits:

1. The published PIQA scores were added to the results table.
2. The dataset and model revisions were pinned, and a line printing library versions was added. The pinned revisions were last modified before the run.

**The notebook has not been run again from the start since these edits.**

## Running it

1. Accept the Gemma licence on the [model page](https://huggingface.co/google/gemma-3-1b-pt).
2. Upload `gemma3_tr_bilgem.ipynb` to Google Colab and select a GPU runtime.
3. Add a Hugging Face read token as a Colab secret named `HF_TOKEN`. Do not paste it into a cell.
4. Run all cells. Results are saved to Google Drive, and finished tests are skipped on a rerun.

The notebook text and comments are in Turkish.

Per-question result files are left out on purpose: they contain benchmark questions, and the publishers ask that these be kept out of training data.
