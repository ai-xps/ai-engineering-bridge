# CV reviewer evidence map

This page connects the two-page AI Engineering CV to the public repositories that substantiate its strongest project claims. It is a navigation aid, not a substitute for source code, tests, raw evaluation results or Git history.

## Start here

- [AI-XPS portfolio capability map](PORTFOLIO_CAPABILITY_MAP.md) — portfolio roles, capability coverage and claim boundaries.
- [EvidenceOps 10-minute portfolio review](https://github.com/ai-xps/evidenceops/blob/main/docs/PORTFOLIO_REVIEW.md) — bounded orchestration and evidence-review workflow.
- [Healthcare Intelligence Platform 10-minute portfolio review](https://github.com/ai-xps/healthcare-intel-platform/blob/main/docs/PORTFOLIO_REVIEW.md) — hybrid retrieval, citation and abstention.
- [Clinical Terminology KG 10-minute portfolio review](https://github.com/ai-xps/clinical-term-kg/blob/main/docs/PORTFOLIO_REVIEW.md) — semantic modelling, validation and terminology normalisation.
- [Agent Reliability Benchmark 10-minute portfolio review](https://github.com/ai-xps/agent-reliability-benchmark/blob/main/docs/PORTFOLIO_REVIEW.md) — tool-use evaluation and failure handling.
- [LLM Inference Benchmark 10-minute portfolio review](https://github.com/ai-xps/llm-inference-benchmark/blob/main/docs/PORTFOLIO_REVIEW.md) — reproducible inference measurements.
- [AI Engineering Bridge](https://github.com/ai-xps/ai-engineering-bridge) — portfolio navigation and learning route.

## CV claim-to-evidence map

| CV area | Repository evidence | Reviewer should inspect |
| --- | --- | --- |
| Bounded AI orchestration and human review | [EvidenceOps](https://github.com/ai-xps/evidenceops) | Runtime architecture, typed tool gateway, deterministic policy/verification, PostgreSQL review lifecycle, tests, demo and limitations. |
| Hybrid RAG and evidence-grounded retrieval | [Healthcare Intelligence Platform](https://github.com/ai-xps/healthcare-intel-platform) | BM25/vector retrieval, reciprocal-rank fusion, provenance, citation and abstention behaviour, evaluation protocol and synthetic-data boundary. |
| Knowledge representation and semantic normalisation | [Clinical Terminology KG](https://github.com/ai-xps/clinical-term-kg) | OWL/Turtle, SHACL, versioned imports, qualifier-aware normalisation, projection schema and safety constraints. |
| Agent reliability and security evaluation | [Agent Reliability Benchmark](https://github.com/ai-xps/agent-reliability-benchmark) | Scenario definitions, separate scoreboards, exact denominators, unsupported/blocked cases, permission and idempotency tests. |
| Inference and performance engineering | [LLM Inference Benchmark](https://github.com/ai-xps/llm-inference-benchmark) | Model/hardware/run conditions, raw measurements, timing semantics, quantisation, memory, reproducibility and platform limitations. |

## How to review the candidate's work

For each claim, distinguish:
1. **Implemented** — present in the source tree.
2. **Tested** — exercised by a relevant automated or documented manual test.
3. **Measured** — supported by a recorded experiment with model, hardware, dataset/split and denominator.
4. **CI-verified** — passed on the referenced commit.
5. **Deployed/operated** — only claim when an actual deployment and operational evidence exist.

A plan, diagram, scaffold or Terraform validation is not deployment evidence. A mocked test is not a model-backed reliability result. Synthetic healthcare teaching data is not clinical validation.

## Current refinement priorities

1. Verify every CV link and the current default-branch HEAD before an application release.
2. Keep EvidenceOps architecture and human-review/recovery evidence current.
3. Keep independent Agent Reliability scoreboards separate and disclose blocked modes.
4. Preserve HIP citation-quality limitations and CTKG synthetic/non-clinical boundaries.
5. Keep inference claims tied to actual hardware and measured runs.
6. Update the CV only when the corresponding public evidence is available.

The CV remains a concise summary. This map is the route into the technical evidence; the repositories remain authoritative.


## Current two-page CV reviewer route — 28 December 2026

The application CV links directly to these project repositories:

- **EvidenceOps:** [repository](https://github.com/ai-xps/evidenceops) · [10-minute review](https://github.com/ai-xps/evidenceops/blob/main/docs/PORTFOLIO_REVIEW.md)
- **Healthcare Intelligence Platform:** [repository](https://github.com/ai-xps/healthcare-intel-platform) · [10-minute review](https://github.com/ai-xps/healthcare-intel-platform/blob/main/docs/PORTFOLIO_REVIEW.md)
- **Clinical Terminology Knowledge Graph:** [repository](https://github.com/ai-xps/clinical-term-kg) · [10-minute review](https://github.com/ai-xps/clinical-term-kg/blob/main/docs/PORTFOLIO_REVIEW.md)
- **Agent Reliability Benchmark:** [repository](https://github.com/ai-xps/agent-reliability-benchmark) · [10-minute review](https://github.com/ai-xps/agent-reliability-benchmark/blob/main/docs/PORTFOLIO_REVIEW.md)
- **LLM Inference Benchmark:** [repository](https://github.com/ai-xps/llm-inference-benchmark) · [10-minute review](https://github.com/ai-xps/llm-inference-benchmark/blob/main/docs/PORTFOLIO_REVIEW.md)

EvidenceOps should be reviewed as a bounded workflow, not merely an agent demo: API/task lifecycle → deterministic supervisor → bounded specialist roles → typed deny-by-default gateway → HIP/CTKG adapters → deterministic policy/verification → durable human review and recovery. The exact flow and each control must be checked against current source and tests before being described as implemented.

The application CV has **not yet generated interviews**. This map documents technical evidence only; it must not be used to imply recruitment outcomes.
