# Expert Health Systems

Umbrella specification for the synthetic Expert Health Systems demonstrator. This folder is the public programme record. It does not replace CTKG, HIP, EvidenceOps, the agent-reliability benchmark, or the inference benchmark. Component repositories keep a short pointer under `docs/expert-health-systems/`.

Canonical human-readable instruction: [Cursor Master Prompt — Expert Health Systems](https://app.notion.com/p/4446604d0ea78179a33dc05efabd28c0). Strategic scope: [Expert Health Systems — Ontology-Driven Clinical Intelligence](https://app.notion.com/p/4446604d0ea781b0ba6ec9c2f661bd88). Public GitHub copy: [ai-xps/ai-engineering-bridge `programmes/expert-health-systems`](https://github.com/ai-xps/ai-engineering-bridge/tree/main/programmes/expert-health-systems).

**Synthetic teaching demonstrator. Not clinically validated. Not for patient care. No SNOMED CT content in public trees.**

## Current gate

| Gate | State | Evidence |
| --- | --- | --- |
| G0 preserve and audit | Evidenced 28 December 2026 | [G0-AUDIT-2026-12-28.md](G0-AUDIT-2026-12-28.md) |
| G1 specify | Accepted 28 December 2026 | this folder; public copy on the AI Engineering Bridge |
| G2 deterministic slice | Not started | next increment after this specification |
| G3–G5 | Not started | later gates |

## Reading path

1. [G1-SCOPE.md](G1-SCOPE.md) — frozen use case and non-goals
2. [COMPETENCY_QUESTIONS.md](COMPETENCY_QUESTIONS.md) — 24 questions
3. [CORPUS.md](CORPUS.md) — development, held-out, failure, and abstention cases
4. [INTERFACES.md](INTERFACES.md) — typed contracts already in the component repos
5. [DEPENDENCY_MAP.md](DEPENDENCY_MAP.md)
6. [BASELINE_PLAN.md](BASELINE_PLAN.md)
7. [DECISION_LOG.md](DECISION_LOG.md) and [adr/](adr/)
8. [fixtures/ehs-g1-frozen-scenarios.json](fixtures/ehs-g1-frozen-scenarios.json)

## Safety

Every output remains labelled synthetic and `clinical_use: false`. Ontology entailment, terminology mappings, graph paths, evidence citations, deterministic rules, Bayesian posteriors, and model hypotheses stay separate typed results. A retrieval score is not truth. A posterior is not a diagnosis. Human review in this demonstrator is a software-governance control, not clinical review.
