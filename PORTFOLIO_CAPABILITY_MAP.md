# AI-XPS portfolio capability map

**Purpose:** give reviewers, hiring managers and the portfolio owner one accurate map of the AI-XPS engineering work: what each repository is for, which capabilities it demonstrates, what evidence exists, and what must not yet be claimed.

**Positioning:** applied-statistics foundations combined with practical AI engineering: evidence-grounded LLM systems, bounded agent orchestration, evaluation and assurance, model adaptation, inference systems, and production engineering.

This is a dated portfolio map, not a substitute for repository-specific status. Git history, executable code, tests, evaluation artefacts and the matching Notion project record remain authoritative. Recheck the current default-branch SHA and local working tree before relying on any status below.

## The portfolio story

The central engineering question is:

> How do we build AI systems that can use models and tools productively while remaining evidence-grounded, bounded, inspectable, recoverable and accountable?

The flagship work should answer this with one integrated demonstrator and two independent forms of assurance:

1. **EvidenceOps + Healthcare Intelligence Platform + Clinical Terminology Knowledge Graph** — a synthetic, non-clinical end-to-end evidence workflow.
2. **Agent Reliability Benchmark** — an independent harness for testing tool-use safety, policy boundaries, adversarial behaviour and failure recovery.
3. **LLM Inference Benchmark** — reproducible systems measurements across hardware and inference backends.

Supporting repositories demonstrate deeper specialisms without becoming competing flagships: terminology engineering, claim-support evaluation, model adaptation, fine-tuning, classical ML lifecycle planning and deliberate technical learning.

The differentiator is not the use of a particular framework or the number of agents. It is the evidence chain across **retrieval → provenance → terminology → bounded reasoning → deterministic policy → verification → human review → durable recovery → independent evaluation**.

**Expert Health Systems** is the umbrella specification for that chain. The public G0 audit and accepted G1 scope live in [programmes/expert-health-systems/](programmes/expert-health-systems/README.md). The first slice reuses CTKG, HIP, and later EvidenceOps. It does not create a new monorepo. G2 code has not started. Teaching only; not clinically validated.

## Portfolio map

| Repository | Portfolio role | Capabilities demonstrated | Evidence boundary |
|---|---|---|---|
| [EvidenceOps](https://github.com/ai-xps/evidenceops) | **Primary flagship** | Python service engineering, typed APIs, bounded LangGraph orchestration, deterministic policy and tool gateways, evidence workflows, human review, durable state, tests, observability and AWS preparation | Latest public main observed: `10fbc2e` (30 Dec 2026). Concurrent review is on public `main`. AWS is prepare-only; do not claim deployment or production readiness. Synthetic teaching system only. |
| [Healthcare Intelligence Platform](https://github.com/ai-xps/healthcare-intel-platform) | Retrieval and evidence service integrated by EvidenceOps | Hybrid BM25/vector retrieval, reciprocal-rank fusion, citation provenance, evidence thresholds, abstention, extractive response, human-governed claims, API and containerisation | Latest public main observed: `34888f9` (30 Dec 2026). `POST /retrieve` is on public `main`. Independent citation labels remain open. Not clinically validated. |
| [Clinical Terminology KG](https://github.com/ai-xps/clinical-term-kg) | Terminology authority | Knowledge representation, synthetic ontology, OWL/Turtle, SHACL validation, versioned terminology releases, qualifier-aware normalisation, projection schemas and API contracts | Latest public main observed: `6d76fae` (30 Dec 2026). Matched concepts with graph edges and missing passage provenance abstain. Synthetic terminology only. Not clinically validated. |
| [Clinical NLP](https://github.com/ai-xps/clinical-nlp) | Synthetic human note extraction | Exact offsets, assertion, temporality, experiencer, local review and atomic audit, preliminary FHIR annotation previews | [Review lab release](https://github.com/ai-xps/clinical-nlp/commit/a8f8c0d) · [Live walkthrough](https://ai-xps.github.io/clinical-nlp/). Eval-v2 unseen paraphrase F1: 0.0. Eval-v3 is a regression check: 150 rows, 25 distinct bodies. Rules 0.8889 vs rules + local Llama 0.8485 exact-span F1. Not clinically validated. |
| [Agent Reliability Benchmark](https://github.com/ai-xps/agent-reliability-benchmark) | **Independent assurance flagship** | Scenario-driven evaluation, typed tool contracts, deterministic execution gateways, failure injection, permission and idempotency checks, trace/report generation and separate evaluation modes | Latest public main observed: `3ca6837` (30 Dec 2026). Public RESULTS records EvidenceOps HTTP 148/148 applicable, including 133 held-out cases; 88 of those cases are gateway denials. Hermes remains blocked without Nous authentication. |
| [LLM Inference Benchmark](https://github.com/ai-xps/llm-inference-benchmark) | **Systems-performance flagship** | MLX and Transformers backends, quantisation and context experiments, TTFT/decode/latency/memory measurement, append-only results, host manifests and reproducibility | Latest public main observed: `53e2d6b` (1 Jan 2027). [Live walkthrough](https://ai-xps.github.io/llm-inference-benchmark/). Historical Apple 10-run JSONL is preserved. Apple 30-run completion JSONL is published. RTX 5060 Laptop GPU (8 GB, Windows) 30-run NF4 context-length and INT8+NF4 quantisation JSONL is published. Qwen3-8B BF16 still OOMs on CUDA. ROCm and vLLM remain unclaimed. |
| [Model Adaptation Lab](https://github.com/ai-xps/model-adaptation-lab) | Supporting model-adaptation study | Apple Silicon MLX QLoRA, synthetic structured extraction, data splits, baseline-versus-adapted comparison, schema adherence and failure-inclusive metrics | Latest public main observed: `bdf5249` (1 Jan 2027). [Live viewing page](https://ai-xps.github.io/model-adaptation-lab/). Published adapted metrics remain the MLX run. A labelled CUDA NF4 track on an RTX 5060 is published separately; held-out schema pass rate fell after that CUDA adaptation. Scaling work is explicitly not started. Keep weights and adapters out of Git. |
| [Fine-tune Model Lab](https://github.com/ai-xps/finetune-model-lab) | Supporting policy fine-tuning study | LoRA/QLoRA, answer/abstain/refuse policy behaviour, protocol-first experimentation and controlled evaluation | Latest public main observed: `1e28a00` (1 Jan 2027). [Live walkthrough](https://ai-xps.github.io/finetune-model-lab/). Protocol cell G ran on an RTX 5060; selection stayed `mlx-r8-lr1e-5`. Keep its scope distinct from the enterprise structured-extraction adaptation lab. |
| [Claim Support Lab](https://github.com/ai-xps/claim-support-lab) | Focused evaluation component | Atomic claim-versus-passage assessment, fixed label taxonomy, exact/lexical/trigram baselines, annotation workflow, Track B fixture pairing and dataset controls | Latest public main observed: `e282e50` (30 Dec 2026). Pipeline checks using author-draft labels are not human agreement. Track B preference is not conducted. Reuse the useful evaluation logic; do not create a duplicate evaluator. |
| [AI Engineering Bridge](https://github.com/ai-xps/ai-engineering-bridge) | Portfolio map and explanation layer | System decomposition, repository boundaries, technical narrative and interview walkthrough | Public `main` observed: `a5a7650` (30 Dec 2026). [README.md](README.md) is the two-minute landing page. This map is the longer index. |
| [AI / DS Learning System](https://github.com/ai-xps/ai-ds-learning) | Personal learning and knowledge system | Structured technical learning, active recall, spaced review, source provenance, concept maps and small executable labs | Latest public main observed: `f599b46` (30 Dec 2026). Treat as a learning asset, not a production AI product. |
| [Production Predictive Modelling / MLOps](https://github.com/ai-xps/predictivemodelling-mlops) | Deferred future work | Specification for classical supervised-learning lifecycle, baselines, registry, inference, monitoring and reviewed retraining | Latest public main observed: `87d9129` (30 Dec 2026). Documentation only; no model or deployment exists. Keep deferred. |

The separate [Gather community events application](https://github.com/ai-xps/comms_events_v1) is not part of the AI-XPS AI-engineering narrative. Keep its own product goals, users, security controls and deployment path separate; do not modify it as part of this portfolio pass unless specifically requested.

## CV capability map

Use the strongest evidence from the following areas to construct a coherent CV. Do not list every repository as a separate project merely to increase project count.

| Capability area | Best evidence | What a reviewer should be able to inspect |
|---|---|---|
| Applied ML and statistical reasoning | Retrieval evaluation, claim-support experiments, model-adaptation protocols, inference measurements | Experimental design, leakage control, baselines, uncertainty, error analysis and honest interpretation |
| Retrieval-augmented generation | HIP | Chunking, hybrid retrieval, ranking/fusion, citation provenance, grounding and abstention |
| Knowledge graphs and semantics | CTKG + HIP projection | Ontology structure, validation, versioning, mapping contracts and semantic qualifiers |
| LLM and agent engineering | EvidenceOps | Model/runtime adapters, workflow state, bounded orchestration, typed tools, policy gates, verification and human review |
| Agent security and reliability | Agent Reliability Benchmark | Adversarial scenarios, prompt-injection/goal-hijack testing, least privilege, schema enforcement, retries, idempotency and failure handling |
| Fine-tuning and adaptation | Model Adaptation Lab + Fine-tune Model Lab | QLoRA/LoRA protocol, data curation, reproducible splits, baseline comparisons and failure-inclusive reporting |
| Inference and performance engineering | LLM Inference Benchmark | Quantisation trade-offs, context-length effects, TTFT, throughput, latency, memory and hardware-specific manifests |
| Production and platform engineering | EvidenceOps + HIP + assurance work | Packaging, CI, migrations, durable persistence, observability, threat modelling, Terraform and release/rollback preparation |
| Responsible AI and governance | Across P1–P3 | Provenance, uncertainty, abstention, human accountability, privacy, auditability, evaluation integrity and controlled permissions |

## CV-ready wording — only use when verified against the current code

These are drafting patterns, not claims that every acceptance gate has already passed:

- **EvidenceOps:** Engineered a bounded, evidence-grounded agent workflow for synthetic cases, combining typed service contracts, controlled tool execution, retrieval and terminology adapters, verification, durable human review and auditable task state.
- **RAG and knowledge representation:** Built a hybrid retrieval service and a separate validated terminology knowledge graph, preserving passage-level provenance, versioned semantic mappings and explicit abstention boundaries.
- **Agent assurance:** Developed an independent scenario-based reliability benchmark to test tool selection, schema validation, permission boundaries, adversarial inputs, idempotency and recovery across separately reported execution modes.
- **Inference systems:** Built a reproducible local LLM inference benchmark and measured quantisation and context-length trade-offs on Apple Silicon, with hardware-specific results and explicit limits on portability claims.
- **Model adaptation:** Implemented controlled LoRA/QLoRA experiments on synthetic data, comparing frozen baselines and adapted models using strict structured-output criteria and failure-inclusive metrics.
- **Production engineering:** Prepared containerised services, automated checks, persistence/recovery tests and AWS infrastructure/release artefacts; describe cloud deployment only after a real, approved deployment and operational drill.

Before a bullet goes onto the CV, attach its evidence: repository path, commit, test command/result, evaluation report, deployment artefact or reviewer walkthrough. Use verbs that match the evidence: designed, implemented, tested locally, CI-verified, model-backed, hardware-validated, deployed or operationally exercised. These are not interchangeable.

## What makes the portfolio distinctive

The strongest combined demonstration is the ability to reason across the complete system:

1. A language model is useful but not trusted with authority.
2. Retrieved evidence and terminology have explicit provenance and versions.
3. Model proposals pass deterministic contracts and policy checks before tools execute.
4. Verification can reject unsupported claims; abstention and human review are valid outcomes.
5. Workflow state and review decisions survive restart, with trace continuity.
6. An independent benchmark tries to break the boundaries and reports blocked modes honestly.
7. Inference experiments explain how model choice and quantisation affect the operating envelope.
8. Release and deployment decisions are tied to security, reliability, cost and observed operational evidence.

Do not claim that these ideas are novel research contributions merely because they are combined in this portfolio. Describe the engineering integration, measured trade-offs and reproducible implementation accurately.

## Shared philosophy and engineering rules

- **Evidence before assertion:** retain source passages, versions, run metadata and raw results; distinguish observation from inference.
- **Epistemic humility:** expose uncertainty, missing evidence and model limits. Abstain rather than invent or overstate.
- **Bounded agency:** models may propose; deterministic code authorises. Least privilege, explicit tool allowlists, budgets and human approvals govern consequential actions.
- **Human accountability:** keep review meaningful, recorded and recoverable. Do not use a human approval button as a substitute for a proper process.
- **Privacy by design:** synthetic or appropriately licensed public data only; minimise collection and retention; keep secrets out of prompts, logs, traces and source control.
- **Evaluation integrity:** freeze splits, preserve failures, separate offline and model-backed results, avoid held-out tuning and report denominators and uncertainty.
- **Security as architecture:** defend the actual execution boundary, not only the prompt. Test untrusted documents, prompt injection, output validation, identity, permissions and supply-chain risk.
- **Reproducibility and openness:** pin dependencies and configurations, document licences and provenance, provide clean-checkout commands, and preserve immutable raw evidence.
- **Simplicity and proportionality:** use multi-agent workflows, graph infrastructure and cloud services only when a measured requirement justifies their complexity.
- **Cost and sustainability:** local-first by default; account for model, infrastructure and operational costs; avoid always-on services without an actual need.
- **Truthful scope:** synthetic healthcare examples are teaching artefacts, not clinical systems, clinical validation or permission for patient-care use.

Reference the current [OWASP GenAI LLM Top 10 (2026)](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/), [OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/top-10-for-agentic-applications-2026/), [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) and [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/userguide/waf.html). Map controls to specific tests and evidence rather than adding standards badges without implementation.

## One-pass execution order

The single Cursor run should be a **coordinated audit and implementation pass**, not one uncontrolled mass refactor or one commit touching every repository.

1. **Inventory and preserve:** inspect the Projects workspace, every relevant repository path, remotes, branch, HEAD, dirty/untracked state, local Cursor/agent rules, README, architecture, tests, workflows, deployment files, licences, datasets and latest Notion record. Do not overwrite or discard local user changes.
2. **Build a status matrix:** classify each capability as planned, implemented, locally tested, CI-verified, model-backed, hardware-validated, deployed, operationally exercised, independently reviewed or blocked.
3. **Choose the highest-impact P1 gap:** complete the smallest coherent EvidenceOps/HIP/CTKG vertical slice and prove it. Do not start lower-priority work while a P1 release-blocking issue remains.
4. **Strengthen P2 independently:** test the real EvidenceOps boundary and relevant adversarial cases through the existing benchmark; maintain separate result boards.
5. **Finish P3 within available hardware:** preserve existing MLX evidence and add real CUDA/CPU runs only where genuine hardware is available. Do not rent hardware or download large models without approval.
6. **Reconcile support projects:** retain the distinct purposes of the two fine-tuning labs; reuse claim-support evaluation logic where appropriate; keep AI Engineering Bridge as the public map; keep predictive MLOps deferred; do not expand or merge projects just for uniformity.
7. **Standardise public reviewer experience:** each active repository should have an accurate README, safety/limitations statement, quick-start, clean-checkout verification, architecture, current results, known blockers and a 5–10 minute reviewer route. Add links to the central portfolio map where useful. Do not rewrite functioning documentation merely to make every README identical.
8. **Prepare AWS without spending:** complete architecture, threat model, justified Terraform, state strategy, IAM and network model, OIDC-based deployment workflow, image provenance, secrets, health checks, telemetry, cost envelope, approval gates and teardown procedure. Run static validation and reviewed plan-only checks where safe. No apply, account mutation, public deployment, managed-resource creation or paid service without separate explicit approval.
9. **Verify every change:** run repository-specific targeted and full checks, integration/contract tests, security tests, clean-checkout commands and docs validation. Preserve raw evaluation files. Create a focused commit or branch per repository; never force-push, rewrite history or combine unrelated repositories into a mega-commit.
10. **Synchronise Notion:** update existing project and task records only after evidence exists; record SHA, tests, results, scope, limitations and next action. Do not mark an item complete because its documentation or prompt has been written.
11. **Publish the portfolio evidence pack:** update the central capability map, architecture/decision records, demonstrations, benchmark reports, known-limitations register, CV evidence matrix and interview walkthroughs.

If the Cursor workspace does not contain every repository, do not guess paths or claim the missing repositories were changed. Complete the inventory for accessible repositories, list the missing checkouts and leave a precise handoff.

## Learning and demonstration plan

The owner should be able to explain the system, not merely operate an AI coding assistant. Produce a guided 7–14 day reading and demonstration path alongside the implementation:

- **Days 1–2:** trace one request through API, task state, retrieval, terminology, evidence and response.
- **Days 3–4:** explain the agent/controller boundary, tool contracts, deterministic policy, verifier, human-review lifecycle and recovery.
- **Days 5–6:** reproduce the reliability benchmark; explain its scoreboards, attack cases, denominators and blocked results.
- **Days 7–8:** reproduce an inference benchmark and explain quantisation, TTFT, decode throughput, context and memory trade-offs.
- **Days 9–10:** explain the model adaptation protocol, data splits, evaluation metrics and failure analysis.
- **Days 11–12:** trace container build, CI, migrations, observability, AWS architecture, IAM, deployment approvals and cost/teardown.
- **Days 13–14:** rehearse the 10-minute end-to-end demo, explain two important design decisions, show one failure and recovery, and state limitations without prompting.

For each project provide a short architecture walkthrough, a runnable command, a worked example, one important failure mode, one design trade-off, an evidence link and five to ten interview questions. Prioritise understanding the critical path and being able to trace the runtime; the goal is not to memorise every line of code.

## Release posture

The portfolio target is a reviewer-ready **production-style engineering demonstrator** with a reproducible local run, independent assurance, measured inference evidence and a well-prepared but separately approved AWS deployment path.

Do not label the portfolio production-ready until the relevant operating-environment gates have passed. Do not claim clinical validation, real patient-care suitability, fully autonomous reliability, model superiority, cross-platform parity or research novelty without evidence that specifically supports the claim.

**Last portfolio evidence snapshot:** 1 January 2027. Public HEADs above were rechecked against GitHub. AWS remains prepare-only. Native EvidenceOps 21/96, Hermes Nous, Qwen3-8B BF16 CUDA, ROCm, vLLM, remaining E11 multi-agent acceptance criteria, and independent human claim labels remain open. RTX 5060 CUDA 30-run cells that actually executed are published in the inference benchmark; they are an 8 GB laptop result, not a data-centre CUDA claim.
