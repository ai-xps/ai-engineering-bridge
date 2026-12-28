# Frozen synthetic corpus — EHS G1

Splits are by scenario family. Held-out cases are not used to tune rules, retrieval floors, or prompts. Thresholds in [BASELINE_PLAN.md](BASELINE_PLAN.md) were written before any G2 run.

Machine-readable copy: [fixtures/ehs-g1-frozen-scenarios.json](fixtures/ehs-g1-frozen-scenarios.json).

All cases are fictional Northmere / SYN-042 teaching material.

## Development

| ID | Family | Input | Expected |
| --- | --- | --- | --- |
| EHS-D01 | terminology | CTKG `chest pain` | `CTKG-ACS-0010` |
| EHS-D02 | qualifier | CTKG `No chest pain` | `CTKG-ACS-0010` + negation `absent` |
| EHS-D03 | qualifier | CTKG `severe left-sided chest pain` | severity `severe`, laterality `left` |
| EHS-D04 | contradiction | C-17 claim text through HIP `/retrieve` plus rule | `contradicted`; citation `northmere-acs-chest-pain:1:acs-overview:0` |
| EHS-D05 | supported teaching claim | C-18 claim text | passage supports the finding statement; not the first demo |

## Held-out

| ID | Family | Input | Expected |
| --- | --- | --- | --- |
| EHS-H01 | insufficient evidence | C-19 claim text | `insufficient_evidence`; no invented troponin threshold |
| EHS-H02 | ask abstention | SYN-042 review question on HIP `/ask` | `abstained`, `weak_support`, no citations |
| EHS-H03 | retrieve/ask split | same review question on HIP `/retrieve` | citations may be returned; must not be scored as an `/ask` answer |
| EHS-H04 | provenance | matched concept whose relationships lack `source_passage_id` | CTKG abstains `provenance_missing` |

## Failure

| ID | Family | Input | Expected |
| --- | --- | --- | --- |
| EHS-F01 | dependency | HIP unavailable in live mode | fail closed; no silent mock |
| EHS-F02 | dependency | CTKG unavailable in live mode | fail closed; no invented coding |

## Abstention

EHS-H01 and EHS-H02 are the required abstention cases for the first slice. EHS-F01 and EHS-F02 are the required failure cases.

## What is frozen

- Case ids, claim texts, and expected outcomes above
- CTKG release `synthetic-acs-2026.12.1`
- HIP document `northmere-acs-chest-pain` version `1`
- Rule: C-17 is contradicted by the ACS overview sentence that chest pain is a finding, not an ACS descendant
- HIP `/retrieve` versus `/ask` behaviour recorded on 28 December 2026

Do not retune citation quote selection on EHS-H01–H04. HIP hold-05 remains a separate HIP citation limitation and is not part of this ACS slice.
