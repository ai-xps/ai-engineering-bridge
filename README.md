# AI-XPS portfolio map

This repository is the public map of the AI-XPS teaching portfolio. It is **not** a second application.

The work asks one engineering question:

> How do we build AI systems that can use models and tools while remaining evidence-grounded, bounded, inspectable, recoverable, and accountable?

**Teaching systems only. Not clinically validated. Not for patient care. Not production-ready.**

## Start here

| If you have | Open |
| --- | --- |
| 2 minutes | This page |
| 10 minutes | One flagship [10-minute review](#flagship-repositories) |
| 30 minutes | [PORTFOLIO_CAPABILITY_MAP.md](PORTFOLIO_CAPABILITY_MAP.md) |
| A CV claim | [CV_REVIEWER_EVIDENCE_MAP.md](CV_REVIEWER_EVIDENCE_MAP.md) |

Repository code, tests, raw results, and Git history remain authoritative. This map is a dated navigation aid.

## How the pieces fit

```mermaid
flowchart LR
  HIP[HIP retrieval and citations]
  CTKG[CTKG terminology]
  EO[EvidenceOps bounded review]
  ARB[Agent reliability benchmark]
  INF[Inference benchmark]
  CSL[Claim support lab]
  CNLP[Clinical NLP notes]

  HIP -->|POST /retrieve| EO
  CTKG -->|POST /normalise| EO
  ARB -->|separate scoreboards| EO
  ARB -->|HIP MCP| HIP
  CSL -.->|claim-to-passage evaluation| HIP
  INF -.->|separate measurements| EO
  CNLP -.->|later CTKG HTTP| CTKG
```

Solid arrows are live contracts. Dashed arrows are related evaluation work. Scoreboards stay separate.

## Flagship repositories

| Repository | Role | 10-minute review | Public `main` on 30 Dec 2026 |
| --- | --- | --- | --- |
| [EvidenceOps](https://github.com/ai-xps/evidenceops) | Primary flagship. Bounded evidence review. | [Review](https://github.com/ai-xps/evidenceops/blob/main/docs/PORTFOLIO_REVIEW.md) | `10fbc2e` |
| [Healthcare Intelligence Platform](https://github.com/ai-xps/healthcare-intel-platform) | Retrieval, citations, abstention. | [Review](https://github.com/ai-xps/healthcare-intel-platform/blob/main/docs/PORTFOLIO_REVIEW.md) | `34888f9` |
| [Clinical Terminology KG](https://github.com/ai-xps/clinical-term-kg) | Synthetic terminology authority. | [Review](https://github.com/ai-xps/clinical-term-kg/blob/main/docs/PORTFOLIO_REVIEW.md) | `6d76fae` |
| [Agent Reliability Benchmark](https://github.com/ai-xps/agent-reliability-benchmark) | Independent tool-use assurance. | [Review](https://github.com/ai-xps/agent-reliability-benchmark/blob/main/docs/PORTFOLIO_REVIEW.md) | `3ca6837` |
| [LLM Inference Benchmark](https://github.com/ai-xps/llm-inference-benchmark) | Local inference measurement. | [Live walkthrough](https://ai-xps.github.io/llm-inference-benchmark/) | `53e2d6b` |

## Supporting repositories

| Repository | Role | Current boundary |
| --- | --- | --- |
| [Clinical NLP](https://github.com/ai-xps/clinical-nlp) | Synthetic human note extraction, offsets and assertion. | [Live failure walkthrough](https://ai-xps.github.io/clinical-nlp/) and [local review lab](https://github.com/ai-xps/clinical-nlp/blob/main/docs/LOCAL_REVIEW.md). Adding Llama 3.2 3B produced 18 extra false positives without increasing recall. Not clinically validated. |
| [Claim Support Lab](https://github.com/ai-xps/claim-support-lab) | Does a cited passage support a claim? | Public `main` `e282e50`. Pipeline check only. Human agreement is not established. Track B preference is not conducted. |
| [Model Adaptation Lab](https://github.com/ai-xps/model-adaptation-lab) | MLX QLoRA extraction study. | [Live viewing page](https://ai-xps.github.io/model-adaptation-lab/). Public `main` `bdf5249`. Published adapted metrics remain MLX. A labelled CUDA track is reported separately. |
| [Fine-tune Model Lab](https://github.com/ai-xps/finetune-model-lab) | Answer / abstain / refuse policy study. | [Live walkthrough](https://ai-xps.github.io/finetune-model-lab/). Public `main` `1e28a00`. Distinct from the adaptation lab. |
| [AI / DS Learning](https://github.com/ai-xps/ai-ds-learning) | Learning notes and small labs. | Not a production AI product. |
| [Predictive modelling / MLOps](https://github.com/ai-xps/predictivemodelling-mlops) | Deferred specification. | No model trained. |

[Expert Health Systems](programmes/expert-health-systems/README.md) is the public G0/G1 specification for a synthetic ACS teaching slice. G2 code has not started.

## What is evidenced, and what is not

| Evidenced | Not evidenced |
| --- | --- |
| Local teaching services, tests, and published scoreboards | Clinical validation or patient-care use |
| HIP `POST /retrieve` on public `main` | A live AWS deployment |
| Separate offline, HIP MCP, and EvidenceOps HTTP reliability boards | A Hermes pass. Nous authentication remains blocked. |
| Apple inference measurements, plus RTX 5060 8 GB CUDA 30-run NF4/INT8 cells | Qwen3-8B BF16 CUDA, ROCm, or vLLM results |
| Claim-support pipeline checks against author drafts | Independent human labels or Track B preference |

Native EvidenceOps A/B/C/D all scored 21/96. That null result stays labelled.

## More routes

- Owner rehearsal: [LEARNING_ROUTE.md](LEARNING_ROUTE.md)
- Longer explanation: [EXPLAINER_QA.md](EXPLAINER_QA.md)
- Capability detail: [PORTFOLIO_CAPABILITY_MAP.md](PORTFOLIO_CAPABILITY_MAP.md)

The Gather community calendar, [comms_events_v1](https://github.com/ai-xps/comms_events_v1), is a separate product and is not part of this AI-engineering narrative.

Never infer clinical validation, patient-care suitability, a real AWS deployment, cross-hardware performance, or model-backed reliability from project plans, code presence, or mocked results alone.
