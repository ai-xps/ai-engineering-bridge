# AI Engineering Bridge

Segment 1 is the [Healthcare Intelligence Platform](https://github.com/ai-xps/healthcare-intel-platform). This repository is the map. It is not a second application.

The platform is a teaching retrieval service over fictional Northmere documents. It is not clinically validated and it is not for patient care. Hand-verified claim paths sit beside the text baseline. A teaching evidence posterior is attached only when the request asks for it, and it does not change the quote.

## Public repositories

These stay separate. None of them import the others.

| Repository | What it holds |
| --- | --- |
| [healthcare-intel-platform](https://github.com/ai-xps/healthcare-intel-platform) | The application and the evidence. Start at `docs/SYSTEM.md`. |
| [clinical-term-kg](https://github.com/ai-xps/clinical-term-kg) | Synthetic acute-coronary-syndrome terminology. It projects into the platform beside claim paths. |
| [finetune-model-lab](https://github.com/ai-xps/finetune-model-lab) | Policy LoRA / QLoRA: when to answer, abstain, or refuse. Facts stay in the platform. |
| [ai-ds-learning](https://github.com/ai-xps/ai-ds-learning) | Why evaluation floors are chosen on a development split and scored on held-out data. |
| [agent-reliability-benchmark](https://github.com/ai-xps/agent-reliability-benchmark) | Local tool-use reliability benchmark. Offline, Hermes, and HIP MCP scoreboards stay separate. Start at `docs/PORTFOLIO_REVIEW.md`. |

## Where Segment 2 lives

The governed claim is in the platform, not in this repository. ADR 0012 records it: a human yes/no beside `/ask`, and a stored refusal when the source span is missing. It is not a second application, and it is not for patient care.

## Where Segment 3 lives

Operational evaluation for agent tool use is in [agent-reliability-benchmark](https://github.com/ai-xps/agent-reliability-benchmark). It is a local teaching benchmark. Offline harness scores are not model scores. HIP is scored as an MCP boundary, not as an agent. The 22 December 2026 Hermes run was blocked because Nous Portal login had no access token. It is not clinically validated and it is not for patient care.

## Not in progress

Segment 4, Domain transfer.

## Later, not a segment

[predictivemodelling-mlops](https://github.com/ai-xps/predictivemodelling-mlops) holds a deferred specification for one classical model lifecycle. It is not Segment 3 or Segment 4. No model has been trained there.

## Explainer

Fifty questions for a walkthrough: [EXPLAINER_QA.md](EXPLAINER_QA.md).
