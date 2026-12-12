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

## Not in progress

Segment 2, Governed demo. Segment 3, Operational evaluation. Segment 4, Domain transfer.

## Explainer

Fifty questions for a walkthrough: [EXPLAINER_QA.md](EXPLAINER_QA.md).
