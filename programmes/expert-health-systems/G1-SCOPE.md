# G1 scope — first synthetic ACS slice

Status: accepted 28 December 2026. G2 code has not started.

## Use case

A reviewer submits one frozen synthetic question about fictional case `SYN-042`. The demonstrator must:

1. Validate the request.
2. Resolve terminology with CTKG and keep qualifiers.
3. Retrieve approved HIP passages with source spans.
4. Record a traceable terminology or graph path when one exists.
5. Evaluate an explicit deterministic rule against the claim and the cited passage.
6. Abstain or fail closed when evidence, mapping, or a dependency is insufficient.
7. Persist a typed trace that keeps each result class separate.

The first slice reuses existing Northmere / ACS teaching artefacts. It does not invent a new clinical domain.

## Frozen claims

| Claim | Text | Expected teaching outcome |
| --- | --- | --- |
| C-17 | Chest pain is a descendant of acute coronary syndrome. | `contradicted` |
| C-18 | Chest pain is a finding, not a descendant of acute coronary syndrome. | supported teaching claim; not the first G2 demo |
| C-19 | The Northmere fictional ACS note states a troponin threshold for discharge. | `insufficient_evidence` |

C-17 is the first end-to-end case. C-19 is the first abstention / insufficient-evidence case. The SYN-042 review question without `claim_text` is the `/ask` abstention case.

## In scope for G2

- Deterministic components only
- Existing HTTP contracts: CTKG `POST /normalise`, HIP `POST /retrieve`
- One explicit rule: a claim that chest pain is an ACS descendant is contradicted by the cited ACS overview passage
- One failure case: HIP or CTKG unavailable
- One abstention case: C-19 or `/ask` weak support
- Synthetic labels on every output

## Out of scope for G2

- New RAG system, new graph database, new supervisor, or EHS monorepo
- LLM worker, multi-agent fan-out, Hermes, MLX generation
- pgmpy rewrite of the existing HIP teaching Bayesian sidecar
- OWL 2 DL reasoner as a runtime dependency; CTKG lite checker remains the current entailment path
- SNOMED CT import into public trees
- Lenovo packaging
- Clinical review, diagnosis, triage, or treatment language
- Changing the live 08 campaign

## Acceptance for G1

G1 was accepted on 28 December 2026 with:

- this scope
- the 24 competency questions
- the frozen corpus and splits
- the typed interfaces
- the ADRs and decision log
- the baseline plan and pre-declared thresholds

G2 may then implement only the smallest runner that answers those questions with a reproducible trace. G2 has not started.
