# Cursor execution prompt — CV and recruiter evidence refinement

Treat this as a coordinated, evidence-led refinement of the existing AI-XPS portfolio and two-page AI Engineering CV. The current CV has **not yet generated any interviews**; no interview invitations or responses have been received. Do not imply otherwise. The holiday period may contribute to slower responses, but this is unconfirmed. Improve application-to-interview conversion through evidence, role alignment and reviewer clarity without assuming the CV alone explains outcomes.

## Non-negotiable outcome
- Keep the CV single-column, ATS-readable and no longer than two pages.
- Add compact, verified links beside the flagship project names and one umbrella portfolio-map link.
- Improve architecture descriptions and personal ownership only where source, Git history, tests and results support them.
- Synchronise relevant GitHub documentation and existing Notion project records. GitHub code/tests/results are authoritative; Notion is the project and decision index.
- Do not invent production deployment, clinical validation, customer adoption, scale, leadership or performance claims.

## Priority order

### P0 — Reviewer journey and link integrity
Inspect the current default branch of each repository, record HEAD and verify public access, README, architecture, 10-minute review, setup, test commands, CI and limitations. Recheck every CV link in DOCX and PDF. Reuse the AI Engineering Bridge capability map as the portfolio index.

### P1 — EvidenceOps architecture and personal ownership
Audit actual runtime before editing. Where implemented and tested, explain: FastAPI task lifecycle → deterministic LangGraph supervisor → bounded role workers → deny-by-default typed tool gateway → HIP/CTKG HTTP integrations → deterministic policy and verification → durable PostgreSQL review checkpoints → human pause/resume and auditable outcome. Explain why control remains deterministic, why tools are allowlisted/schema-validated, and how idempotency and persistence support recovery. Separate mock, genuine native-model, Hermes and blocked modes.

### P2 — Human-review and recovery tests
Verify process restart while paused, durable decision persistence, duplicate submissions/decisions, concurrent reviewers, task isolation, request-more-information semantics, budget continuity and resume failure.

### P3 — Security and observability
Verify structured/correlated logs and traces, redaction, latency/error metrics, health/readiness, rate limits, prompt injection in retrieved content, malicious tool outputs, malformed schemas, forged citations, permission bypass, timeouts/retries, outages and database recovery.

### P4 — Independent evaluation
Reuse Agent Reliability Benchmark; do not create a duplicate harness. Keep offline, native-model, Hermes, HIP MCP and EvidenceOps HTTP scoreboards separate. Freeze scenarios/splits; report denominators, exclusions, variance, failures and blocked cases. Never tune on held-out labels.

### P5 — Supporting repositories
HIP: hybrid BM25/vector, RRF, optional embeddings/reranking, provenance, citation and abstention; citation precision remains an open evidence gap. CTKG: OWL/Turtle, SHACL, versioned snapshot/delta, qualifier-aware normalisation and auditable mappings. Inference: preserve Apple results; only add hardware runs actually completed. Bridge: maintain reviewer navigation, not duplicate implementation truth.

### P6 — Cloud readiness
Prepare a costed least-privilege deployment path, identity/OIDC, secrets, network, image provenance, telemetry, health checks, rollback, cost cap and teardown. No AWS apply, spend, public endpoint, paid inference or resource creation without explicit approval.

## Repositories
- https://github.com/ai-xps/evidenceops
- https://github.com/ai-xps/healthcare-intel-platform
- https://github.com/ai-xps/clinical-term-kg
- https://github.com/ai-xps/agent-reliability-benchmark
- https://github.com/ai-xps/llm-inference-benchmark
- https://github.com/ai-xps/ai-engineering-bridge

## CV evidence boundaries
- Kainos NHS 111 DUEC work is research-stage, not clinically validated or deployed for patient care.
- BGE-large top-10: 23/27 initial labelled examples; SapBERT and lexical matching: 19/27 each.
- HIP Recall@5 1.00 / MRR 0.708 is a 10-question synthetic evaluation; independent citation precision remains outstanding.
- QLoRA: schema pass 76.7%→94.4%; strategy accuracy 65.6%→92.2%; JSON parse rate regressed 100%→97.8%.
- Agent reliability 20/20 is synthetic/mock offline evidence, not general model reliability.
- Inference metrics must retain model, hardware, context length and run-count conditions.
- AWS OIDC/Terraform remains prepare-only until an approved deployment actually occurs.

## Execution protocol
1. Inventory workspace/repositories read-only; preserve dirty and untracked work.
2. Build an evidence matrix: implemented, tested, CI-verified, model-backed, hardware-validated, deployed, operationally exercised, independently reviewed or blocked.
3. Make small, justified changes. Update README, architecture, walkthroughs, tests/evaluation references and portfolio capability map only where there is a real gap.
4. Run focused tests, inspect diffs and publish focused commits/PRs consistent with branch protection. No force-push, protected-main bypass, merge or release without approval.
5. Update existing Notion records after evidence exists. Preserve history and avoid duplicate pages/tasks.
6. Regenerate the two-page CV only after repository links and claims are verified.
7. Report exact paths, before/after SHAs, commands, test results, CI URLs, blockers and CV claims supported by evidence.

## Definition of done
All CV project links work; each flagship has a concise reviewer route; architecture and ownership claims map to source and tests; evaluation evidence and limitations are current; Notion and GitHub agree; and a technical interviewer can reproduce a bounded demo and understand failure modes. Do not claim completion for inaccessible repositories or unrun checks.

## Application feedback loop
Maintain an application log by role family, CV version, date, source, role fit, salary/location fit, response and outcome. Assess conversion only across a meaningful sample. Do not attribute non-response to the CV alone or assume holiday timing is the sole explanation.

## 28 December 2026 — execution addendum

Recruitment status: the CV has generated no interviews to date. Do not claim interview conversion or infer that holiday-period silence proves the CV has failed. Improve application-to-interview conversion through clearer impact, targeted role fit, working project links and verifiable reviewer evidence.

### Two-page CV acceptance criteria
- Single-column, ATS-readable, exactly two pages.
- Direct links on flagship project names plus one AI Engineering Bridge portfolio-map link.
- Explain architecture decisions and control boundaries rather than listing frameworks.
- Use precise ownership verbs only where supported by source, Git history, tests and authored artefacts.
- Keep Kainos NHS 111 DUEC work research-stage and subject to clinical review; no clinical validation or deployment claims.
- Keep independent portfolio work clearly synthetic/non-clinical and separate from employer/NHS work.

### Reviewer journey
Start at the AI Engineering Bridge portfolio capability map, then the 10-minute review pages for EvidenceOps, HIP, CTKG, Agent Reliability Benchmark and LLM Inference Benchmark. Verify public access, default branch, current HEAD, README, setup, tests, CI, architecture and limitations before linking a claim.

### Execution priority
1. P0: verify CV links and reviewer walkthroughs; record HEAD SHAs and CI evidence.
2. P1: finish EvidenceOps durable human review, restart/resume, idempotency, concurrent-reviewer and task-isolation evidence.
3. P2: security and observability tests, including prompt injection, malicious tool output, forged citations, permission bypass, timeouts, retries and database recovery.
4. P3: extend the existing Agent Reliability Benchmark; preserve separate offline, native-model, Hermes, HIP MCP and EvidenceOps HTTP scoreboards and denominators.
5. P4: close HIP citation-precision gap and preserve CTKG provenance, schema and abstention boundaries.
6. P5: preserve Apple inference measurements; complete non-Apple tracks only on actual available hardware.
7. P6: prepare least-privilege deployment, telemetry, rollback, cost cap and teardown. No AWS apply, paid API, cloud GPU or spend without explicit approval.

### Evidence gates
Separate implemented, tested, CI-verified, measured, model-backed, hardware-validated, deployed, operationally exercised and blocked. Mock results are not model reliability. Synthetic evidence is not clinical validation. Code or Terraform presence is not deployment. Record commands, raw results, test denominators, exclusions, commit SHAs and limitations.

### Cursor working protocol
Inspect repository status, branch, HEAD, remotes, dirty and untracked files before edits. Preserve user work. Audit runtime rather than relying on diagrams. Make the smallest complete increment, run focused tests, inspect the diff, update docs and Notion, and report exact evidence. Never force-push, reset, bypass branch protection, merge or release without approval.