# 7–14 day learning and demonstration route

This is a rehearsal path for the portfolio owner. It is not a claim that every gate has passed. Synthetic teaching systems only. Not clinically validated. AWS remains prepare-only.

Use the [capability map](PORTFOLIO_CAPABILITY_MAP.md) as the index. Repository code, tests, and raw results remain authoritative.

## Days 1–2 — Trace one request

- EvidenceOps: [10-minute review](https://github.com/ai-xps/evidenceops/blob/main/docs/PORTFOLIO_REVIEW.md)
- Command: `uv run python scripts/demo.py` in EvidenceOps. Expect mock C-17 `contradicted`.
- HIP: `POST /retrieve` returns citations; `/ask` can abstain.
- CTKG: `POST /normalise` matches or abstains with a closed reason.

Worked example: SYN-042 / C-17, claim text “Chest pain is a descendant of acute coronary syndrome.”

Failure mode: live HIP `/ask` on the published SYN-042 review question still abstains.

Trade-off: retrieve skips `/ask` weak-support floors so citation consumers can inspect passages; answer generation stays on `/ask`.

## Days 3–4 — Control, review, recovery

- Graph nodes never call HIP or CTKG directly; tools go through the gateway.
- Human review pause/resume needs the Postgres checkpointer. Memory checkpoints are not restart-safe.
- Command: `uv run pytest tests/e2e/test_review_lifecycle.py tests/integration/test_postgres_review_restart.py -q` with Postgres.

## Days 5–6 — Independent assurance

- Agent Reliability Benchmark: keep offline, HIP MCP, EvidenceOps HTTP, and Hermes boards separate.
- Commands: `python -m agent_reliability run --mode offline` and `--target ai_xps --mode mcp` and `--target evidenceops --mode http`.
- Hermes remains blocked without Nous auth. Blocked is not a pass and not a zero.
- Claim Support Lab: `llmeval run` is a pipeline check until independent human labels exist.

## Days 7–8 — Inference measurement

- Preserve historical Apple 10-run JSONL.
- Read the 25 December 2026 Apple 30-run completion tables in the inference RESULTS page.
- Explain TTFT, decode throughput, context length, and why MLX 4-bit is not bitsandbytes NF4.
- RTX 5060 Laptop GPU 30-run NF4/INT8 cells are published. Qwen3-8B BF16 CUDA, ROCm, and vLLM stay unclaimed until those hosts actually run.

## Days 9–10 — Adaptation protocols

- Model Adaptation Lab: structured extraction QLoRA. Scaling is not started.
- Fine-tune Model Lab: answer / abstain / refuse. Keep the two labs separate.

## Days 11–12 — Operations and AWS prepare-only

- EvidenceOps Compose, migrations, `/health`, `/metrics`, restore drill.
- Terraform `fmt`, `init -backend=false`, `validate` with `enable_paid_resources=false`.
- No apply. AWS/cloud stays 7.5/10. Production operations stays 6.5/10.

## Days 13–14 — Ten-minute demonstration

1. State the non-clinical boundary.
2. Run the mock C-17 demo.
3. Show one denied tool or cross-tenant 404.
4. Show review pause, then explain Postgres restart.
5. Show one independent scoreboard and one blocked mode.
6. Name two trade-offs and the remaining unproven claims.

## Interview questions

1. Why can a model propose a tool call that never executes?
2. Why does `/retrieve` exist beside `/ask`?
3. Why is a blocked Hermes run not scored as 0/20?
4. Why are Apple unified memory and CUDA VRAM not one metric?
5. Why does AWS stay prepare-only after Terraform validate succeeds?
6. Why are author-draft claim labels not human agreement?
7. Why is native 21/96 reported as a null multi-agent gain?
