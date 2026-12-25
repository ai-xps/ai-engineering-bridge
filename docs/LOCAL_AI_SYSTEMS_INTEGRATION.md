# AI-XPS Local AI Systems — Portfolio Integration Contract

**Date:** 25 December 2026  
**Status:** architecture proposal and coordination contract; no production deployment or clinical validation is claimed.  
**Primary hardware research:** [LLM Inference Benchmark](https://github.com/ai-xps/llm-inference-benchmark).  
**Implementation playbook:** [M5 Max Enterprise Local AI Systems Playbook](https://github.com/ai-xps/llm-inference-benchmark/blob/research/m5-max-capacity-lab/docs/M5_MAX_ENTERPRISE_LOCAL_AI_PLAYBOOK.md).  
**Cursor prompt:** [M5 Max Enterprise Local AI Systems](https://github.com/ai-xps/llm-inference-benchmark/blob/research/m5-max-capacity-lab/prompts/CURSOR_MASTER_PROMPT_M5_MAX_ENTERPRISE_LOCAL_AI.md).

## Purpose

Coordinate the M5 Max local AI programme across the AI-XPS portfolio without duplicating applications or changing project ownership. The central proposition is to demonstrate when local inference can improve data control, operating cost, resilience and workflow performance, and when a hosted or human-led option remains better.

The M5 Max is a research/development host. No repository should describe it as a production enterprise platform until security, reliability, performance, recovery, access control and cost gates have been demonstrated.

## Shared operating principles

1. Keep each repository independently installable, testable and reviewable.
2. Use versioned APIs, schemas and thin adapters rather than uncontrolled cross-repository package imports.
3. Preserve existing raw results, data splits, model revisions, safety constraints and benchmark definitions.
4. Distinguish model quality, agent reliability, inference speed, retrieval support, security and economics; never compress these into one opaque score.
5. Local execution is not automatically private or secure. Enforce permissions, secret controls, sandboxing, network boundaries, audit and retention.
6. No paid inference, cloud provisioning, production write, hardware purchase, public network exposure or remote change without explicit approval.
7. Model-generated changes are proposals. Tests, deterministic tools, independent verification and human approval establish whether they can be accepted.
8. No autonomous self-training, self-promotion, merge or deployment.

## Responsibility map

| Repository | Owns | Receives from local AI programme | Must not absorb |
|---|---|---|---|
| [llm-inference-benchmark](https://github.com/ai-xps/llm-inference-benchmark) | Model/runtime performance, memory, context, serving, hardware reproducibility and cost/energy experiments | Five candidate model profiles, local serving comparison, residency/concurrency, hardware envelope and raw measurements | End-to-end agent quality, clinical validity, production orchestration |
| [evidenceops](https://github.com/ai-xps/evidenceops) | Bounded evidence workflows, governance, policy and human review | Local model gateway adapter and measured model/profile recommendations | Model inference engine, clinical decision authority |
| [agent-reliability-benchmark](https://github.com/ai-xps/agent-reliability-benchmark) | Tool-use correctness, state transitions, retries, recovery, side-effect controls and task success | Frozen task-suite evaluation across the five local profiles and orchestrations | Raw GPU/MLX performance or blended model scores |
| [healthcare-intel-platform](https://github.com/ai-xps/healthcare-intel-platform) | Hybrid retrieval, source provenance, abstention and cited answer contracts | Optional local embedding and answer-model adapters behind current interfaces | Patient data, clinical validation, terminology authority |
| [clinical-term-kg](https://github.com/ai-xps/clinical-term-kg) | Terminology/ontology meaning, releases and deterministic validation | Optional local semantic candidate discovery with strict downstream validation | Model-authored clinical truth or unreviewed terminology decisions |
| [claim-support-lab](https://github.com/ai-xps/claim-support-lab) | Claim-to-passage support labels, annotation and human agreement | Evaluation of locally generated claims/citations against frozen human-labelled cases | Treating an LLM judge as ground truth |
| [model-adaptation-lab](https://github.com/ai-xps/model-adaptation-lab) | Controlled QLoRA research, baseline-vs-adapted model evaluation | Evidence of a repeatable base-model failure worth adapting | Fine-tuning as a default optimisation for every task |
| [finetune-model-lab](https://github.com/ai-xps/finetune-model-lab) | Behaviour adaptation and answer/abstain/refuse experiments | Reproducible failure cases and frozen evaluation sets | Production policy authority |
| [predictivemodelling-mlops](https://github.com/ai-xps/predictivemodelling-mlops) | Deferred supervised ML lifecycle demonstration | Reusable deployment/monitoring concepts only if reprioritised | Automatic activation of deferred work |
| [ai-engineering-bridge](https://github.com/ai-xps/ai-engineering-bridge) | Portfolio capability map, dependency boundaries and shared standards | Cross-project navigation, decision links, claim boundaries and coordinated release evidence | A second implementation of the products |

## Five local model profiles

The current programme uses five candidate profile families. These are research candidates and not yet certified for the named tasks.

| Profile | Candidate model | Intended function |
|---|---|---|
| Coordinator | Qwen3-8B, MLX affine 4-bit; compare 8-bit | Low-latency routing, classification, extraction and routine work |
| Deep analyst | Qwen3-32B, 4-bit; BF16 control | Complex analysis, long-document synthesis and evidence review |
| Coding specialist | Qwen3-Coder-Next, MLX 4-bit candidate | Local repository engineering and code review |
| Visual document analyst | Qwen3-VL-8B-Instruct, MLX 4-bit candidate | Scans, screenshots, diagrams and structured visual extraction |
| Retrieval specialist | Qwen3-Embedding-0.6B, MLX 8-bit candidate | Semantic search and private local retrieval |

Candidate revisions, conversion revisions, artefact hashes, licenses, context limits and memory fit must be frozen before download. Model-specific details and their caveats live in the inference benchmark playbook and research manifest.

## Shared orchestration contract

Any project that calls the local model service must provide:
- caller identity, project identity and request/trace ID;
- data-sensitivity classification and permission context;
- approved model/profile or deterministic route policy;
- strict request/output schema, context and token budgets;
- timeout, cancellation and retry ceiling;
- typed tool allow-list and read/write capability declaration;
- evidence/source references and content hashes where retrieval is involved;
- explicit human approval state for all external side effects;
- safe error/abstention behavior;
- audit metadata without raw sensitive content by default.

The local gateway should expose stable, versioned endpoints or a documented OpenAI-compatible API. Project adapters remain thin. Cross-repo tests verify the contract without requiring a model download. Hardware and model-backed tests are explicit, opt-in and clearly labelled.

## Five enterprise demonstrations

1. **Private knowledge and research:** permission-filtered hybrid retrieval, source citations and evidence checks; evaluate HIP and EvidenceOps interfaces.
2. **Secure software engineering:** local codebase analysis, proposed patch, isolated tests/lint/SAST, independent review and human approval; evaluate the Coder profile and Agent Reliability Benchmark.
3. **Visual document operations:** local visual extraction, page/region provenance, strict schema validation and human review; evaluate the VLM path.
4. **Finance and operational intelligence:** deterministic SQL/Python calculations, source-grounded explanations and analyst sign-off; use synthetic/public licensed data.
5. **IT/security triage:** redacted event intake, local runbook retrieval, read-only diagnostics, safe proposal and operator approval; never allow unapproved infrastructure actions.

Each demonstration needs a business baseline, fixed workload, measurable quality and latency requirements, security tests, local TCO and dated cloud price benchmark. It must show the outcome for the organisation, not simply that a model answered a prompt.

## Economics contract

Cloud baseline includes input/output/cached tokens, embeddings/reranking, tool/API charges, egress and platform fees. Local TCO includes measured electricity, storage, maintenance, operator time and (for an enterprise decision) hardware amortisation.

Report marginal cost for already-owned hardware separately from fully loaded enterprise TCO. Net savings are only claimed after quality gates pass and measured workload volume, local electricity/operations and dated provider pricing are recorded. Privacy/risk reduction is reported as a control benefit unless a defensible monetary model exists.

## Security contract

- Local loopback-only default; no public or LAN binding without approval and a separate security review.
- Permission filtering before retrieval content is sent to a model.
- Synthetic, public or explicitly licensed data only; no patient-identifiable or confidential employer/client data.
- No secrets in prompts, datasets, Git, traces or reports.
- Generated code in a disposable sandbox with no host secrets and no default network.
- Typed allow-listed tools, read-only first and human approval for state changes.
- Telemetry metadata by default; prompt/document/output capture off unless justified, redacted and access-controlled.
- Threat tests for prompt injection, ACL leakage, command injection, secret exposure, tool overreach, resource exhaustion and supply-chain risk.
- No self-training, auto-promotion, auto-merge or auto-deployment.

## GitHub and Notion synchronisation

For each coherent implementation slice, Cursor must:
1. identify the correct repository and Notion project page from this responsibility map;
2. inspect the current branch, dirty tree, main head, open PRs and page before editing;
3. work on a focused feature branch; do not push directly to main or force-push;
4. update code/tests/docs and add an informative commit;
5. open or update the appropriate PR, then verify CI and report exact statuses;
6. update only affected repository READMEs, ADRs, capability map sections and integration docs;
7. update the matching Notion page with a dated checkpoint, PR/commit links, files, test/CI results, measured outcomes, blockers and next gate;
8. update related Notion project pages only if their interface, dependency or decision changes;
9. preserve child pages and unrelated content; use targeted inserts/updates, not broad replace-all;
10. read back uncertain/async Notion writes and never state that an update or push succeeded unless the tool confirms it.

If GitHub or Notion tools are not connected in the current Cursor session, prepare the exact patch and clearly report sync as blocked. Do not expose tokens or credentials. GitHub is the code/evidence source of truth; Notion is the project, decision and learning index. Keep the links bidirectional.

## Definition of done

The portfolio integration is valid only when:
- local profiles have pinned artefacts and successful hardware evidence or explicit blockers;
- serving and routing are tested as distinct capabilities;
- at least one end-to-end workload demonstrates quality, privacy controls and measurable benefit;
- Agent Reliability Benchmark independently evaluates agent/task behavior;
- human approval and audit traces work;
- local and cloud economics are transparent and reproducible;
- affected projects have focused changes/PRs with passing relevant CI;
- Notion project pages link to the exact branches, commits, tests and reports;
- all synthetic/non-clinical and not-production-ready boundaries remain explicit.

## References to inspect before adoption

- [oMLX](https://github.com/jundot/omlx) — Apple Silicon serving, continuous batching, tiered KV cache and model residency.
- [MLX-Serve](https://github.com/ddalcu/mlx-serve) — local OpenAI/Anthropic/Ollama-compatible endpoints and client integrations.
- [LangGraph](https://github.com/langchain-ai/langgraph) — durable stateful workflows and human-in-the-loop interrupts.
- [LiteLLM](https://github.com/BerriAI/litellm) — AI gateway, unified APIs, spend controls and guardrails.
- [OpenTelemetry GenAI Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai) — LLM/agent telemetry conventions.
- [Promptfoo](https://github.com/promptfoo/promptfoo) — repeatable evaluation and red-team testing.
- [Qdrant](https://github.com/qdrant/qdrant) — vector search and metadata filters where a separate service is justified.

These projects are inspiration and design references, not dependencies to install automatically. Audit current releases, licence, maintenance, security and operational fit before adoption.


## Expanded LM Studio / Ollama constellation and 100-scenario evaluation — 25 December 2026

The inference workstream now owns a broader candidate catalogue and role model:
- [LM Studio and Ollama catalogue plus 24 candidate roles](https://github.com/ai-xps/llm-inference-benchmark/blob/research/m5-max-capacity-lab/docs/LOCAL_MODEL_CATALOGUE_AND_CONSTELLATION.md).
- [100 enterprise scenarios with forecast efficacy/effectiveness hypotheses](https://github.com/ai-xps/llm-inference-benchmark/blob/research/m5-max-capacity-lab/docs/100_ENTERPRISE_SCENARIOS.md).
- [96-hour model constellation test campaign](https://github.com/ai-xps/llm-inference-benchmark/blob/research/m5-max-capacity-lab/docs/96_HOUR_MODEL_CONSTELLATION_TEST_CAMPAIGN.md).
- [24-role design-only registry](https://github.com/ai-xps/llm-inference-benchmark/blob/research/m5-max-capacity-lab/research/model_constellation_registry.yaml).
- [Read-only local model inventory utility](https://github.com/ai-xps/llm-inference-benchmark/blob/research/m5-max-capacity-lab/scripts/discover_local_model_runtimes.py).

The 24 roles expand the original five anchor profiles across routing, classification, structured extraction, general/deep reasoning, independent critique, coding, SQL, visual/video analysis, embeddings, retrieval/reranking, multilingual processing, graph extraction, planning and tool calling.

The 100 scenario scores are explicitly forecast hypotheses. The four-day campaign is a planned staged protocol, not an active remote process. Model families, public catalogue entries, installed local artefacts, loaded runtime state, smoke-tested capability and approved production roles are six different states and must remain distinct.

Portfolio project integrations should be proposed only when a scenario demonstrates a concrete quality, cost, privacy or operational benefit. Do not create an adapter in every repository merely because a role exists in the registry.
