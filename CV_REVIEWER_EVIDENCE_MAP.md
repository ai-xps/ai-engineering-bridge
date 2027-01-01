# CV reviewer evidence map

This page connects the two-page AI Engineering CV to the public repositories that substantiate its strongest project claims. It is a navigation aid. Source code, tests, raw results, and Git history remain authoritative.

## Start here

- [AI-XPS portfolio map](README.md) — two-minute landing page.
- [Capability map](PORTFOLIO_CAPABILITY_MAP.md) — roles, evidence, and claim boundaries.
- [EvidenceOps 10-minute review](https://github.com/ai-xps/evidenceops/blob/main/docs/PORTFOLIO_REVIEW.md)
- [Healthcare Intelligence Platform 10-minute review](https://github.com/ai-xps/healthcare-intel-platform/blob/main/docs/PORTFOLIO_REVIEW.md)
- [Clinical Terminology KG 10-minute review](https://github.com/ai-xps/clinical-term-kg/blob/main/docs/PORTFOLIO_REVIEW.md)
- [Clinical NLP 10-minute review](https://github.com/ai-xps/clinical-nlp/blob/main/docs/PORTFOLIO_REVIEW.md)
- [Agent Reliability Benchmark 10-minute review](https://github.com/ai-xps/agent-reliability-benchmark/blob/main/docs/PORTFOLIO_REVIEW.md)
- [LLM Inference Benchmark 10-minute review](https://github.com/ai-xps/llm-inference-benchmark/blob/main/docs/PORTFOLIO_REVIEW.md)
- [Claim Support Lab 10-minute review](https://github.com/ai-xps/claim-support-lab/blob/main/docs/PORTFOLIO_REVIEW.md)

## CV claim-to-evidence map

| CV area | Repository evidence | Reviewer should inspect |
| --- | --- | --- |
| Bounded AI orchestration and human review | [EvidenceOps](https://github.com/ai-xps/evidenceops) | Runtime architecture, typed tool gateway, deterministic policy and verification, review lifecycle, tests, demo, limitations. |
| Hybrid RAG and evidence-grounded retrieval | [Healthcare Intelligence Platform](https://github.com/ai-xps/healthcare-intel-platform) | BM25/vector retrieval, fusion, provenance, citation, abstention, synthetic-data boundary. |
| Knowledge representation and semantic normalisation | [Clinical Terminology KG](https://github.com/ai-xps/clinical-term-kg) | OWL/Turtle, SHACL, versioned imports, qualifier-aware normalisation, safety constraints. |
| Synthetic clinical note extraction | [Clinical NLP](https://github.com/ai-xps/clinical-nlp) | [Inspect four failures](https://ai-xps.github.io/clinical-nlp/) and the [rules versus local Llama comparison](https://github.com/ai-xps/clinical-nlp/blob/main/docs/benchmarks/eval_v3.md). Local API, reviewed decisions and audit trail. No clinical validation or hosted extraction service. |
| Agent reliability and security evaluation | [Agent Reliability Benchmark](https://github.com/ai-xps/agent-reliability-benchmark) | Separate scoreboards, exact denominators, unsupported or blocked cases, permission and idempotency tests. |
| Inference and performance engineering | [LLM Inference Benchmark](https://github.com/ai-xps/llm-inference-benchmark) | Model, hardware, raw measurements, quantisation, memory, and platform limits. |
| Claim-to-citation evaluation | [Claim Support Lab](https://github.com/ai-xps/claim-support-lab) | Unlabelled items, author-draft pipeline check, annotation tooling. Human agreement is not established. |

## How to review the work

For each claim, distinguish:

1. **Implemented** — present in the source tree.
2. **Tested** — exercised by a relevant automated or documented manual test.
3. **Measured** — supported by a recorded experiment with model, hardware, dataset/split, and denominator.
4. **CI-verified** — passed on the referenced commit.
5. **Deployed/operated** — only when an actual deployment and operational evidence exist.

A plan, diagram, scaffold, or Terraform validation is not deployment evidence. A mocked test is not a model-backed reliability result. Synthetic healthcare teaching data is not clinical validation. Author-draft claim labels are not human agreement.

## Current two-page CV reviewer route — 30 December 2026

The application CV links directly to these project repositories:

- **EvidenceOps:** [repository](https://github.com/ai-xps/evidenceops) · [10-minute review](https://github.com/ai-xps/evidenceops/blob/main/docs/PORTFOLIO_REVIEW.md) · public `main` `10fbc2e`
- **Healthcare Intelligence Platform:** [repository](https://github.com/ai-xps/healthcare-intel-platform) · [10-minute review](https://github.com/ai-xps/healthcare-intel-platform/blob/main/docs/PORTFOLIO_REVIEW.md) · public `main` `34888f9`
- **Clinical Terminology Knowledge Graph:** [repository](https://github.com/ai-xps/clinical-term-kg) · [10-minute review](https://github.com/ai-xps/clinical-term-kg/blob/main/docs/PORTFOLIO_REVIEW.md) · public `main` `6d76fae`
- **Agent Reliability Benchmark:** [repository](https://github.com/ai-xps/agent-reliability-benchmark) · [10-minute review](https://github.com/ai-xps/agent-reliability-benchmark/blob/main/docs/PORTFOLIO_REVIEW.md) · public `main` `3ca6837`
- **LLM Inference Benchmark:** [repository](https://github.com/ai-xps/llm-inference-benchmark) · [10-minute review](https://github.com/ai-xps/llm-inference-benchmark/blob/main/docs/PORTFOLIO_REVIEW.md) · public `main` `9d62a3d`

EvidenceOps should be reviewed as a bounded workflow: API and task lifecycle → deterministic supervisor → bounded specialist roles → typed deny-by-default gateway → HIP/CTKG adapters → deterministic policy and verification → durable human review and recovery.

The application CV has **not yet generated interviews**. This map documents technical evidence only.

## Current refinement priorities

1. Recheck every CV link and the current default-branch HEAD before an application release.
2. Keep EvidenceOps architecture and human-review/recovery evidence current.
3. Keep independent Agent Reliability scoreboards separate and disclose blocked modes.
4. Preserve HIP citation-quality limitations and CTKG synthetic/non-clinical boundaries.
5. Keep inference claims tied to actual hardware and measured runs.
6. Keep claim-support wording at pipeline-check level until independent human labels exist.
7. Update the CV only when the corresponding public evidence is available.
