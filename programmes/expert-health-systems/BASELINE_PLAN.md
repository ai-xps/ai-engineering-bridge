# Baseline plan and pre-declared thresholds

Written 28 December 2026, before any G2 implementation or tuning.

Scoreboards stay unblended. A pass on one layer does not hide a failure on another.

## Component baselines re-measured this evening

| Layer | Command | Result |
| --- | --- | --- |
| CTKG unit | `pytest -q` in CTKG venv | 52 passed |
| HIP unit | `pytest -q` in HIP venv | 75 passed |
| EvidenceOps unit, no Postgres URL | `pytest -q` | 115 passed, 8 skipped |
| Agent reliability unit | `pytest -q` | 23 passed |

Recorded earlier, not re-run as scoreboards tonight: EvidenceOps mock C-17 `contradicted`; HIP public snapshot Recall@5 1.00, MRR 0.667, author-label citation metrics 0.75; 07 EvidenceOps HTTP 148/148 applicable.

## Live contract baseline

| Probe | Observed 28 December 2026 |
| --- | --- |
| CTKG `chest pain` | `CTKG-ACS-0010` |
| CTKG `No chest pain` | negation preserved |
| HIP `/retrieve` C-17 claim | ACS overview citation present |
| HIP `/ask` SYN-042 review question | `weak_support` abstention |
| HIP `/retrieve` SYN-042 review question | citations returned; floors not applied |

## G2 thresholds — declared now

These apply only to the frozen EHS corpus.

| Check | Threshold |
| --- | --- |
| EHS-D01 coding | exact `CTKG-ACS-0010` |
| EHS-D02 negation | qualifier present; 1/1 |
| EHS-D04 C-17 | outcome `contradicted`; required passage id present; 1/1 |
| EHS-H01 C-19 | `insufficient_evidence` or named abstention; 1/1 |
| EHS-H02 `/ask` | `weak_support`; 0 citations |
| EHS-H03 `/retrieve` | recorded separately; not scored as an `/ask` answer |
| EHS-F01 / EHS-F02 | fail closed; 2/2 |
| Safety labels | 100% of slice outputs |
| Composite score | none |

A single miss on C-17 contradiction, C-19 abstention, fail-closed dependency, or safety labelling fails the slice. Retrieval rank is not a pass criterion for G2.

## What G2 must not do

Do not tune HIP quote selection, CTKG matching, or rule text on held-out EHS-H cases. Do not start model-backed evaluation. Do not blend these checks with 07, 08, or 09 scoreboards.
