# Explainer Q&A — AI Engineering Bridge

**One line:** Segment 1 plan and continuity notes; the real application lives in healthcare_intel_platform.

**How to read this:** Start at Q1. Later answers build on earlier ones. No prior knowledge of this repo is assumed. When an answer claims something exists, it names a file or folder you can open.

**Audience:** Anyone who opened this folder wondering where the code is.

**Related repositories:**

- [healthcare-intel-platform](https://github.com/ai-xps/healthcare-intel-platform) — the application and evidence
- [clinical-term-kg](https://github.com/ai-xps/clinical-term-kg) — synthetic terminology
- [finetune-model-lab](https://github.com/ai-xps/finetune-model-lab) — behaviour training
- [ai-ds-learning](https://github.com/ai-xps/ai-ds-learning) — evaluation method

---

## Foundations (start here)

### Q1. What is this folder?

Continuity and plan text for Segment 1 of the production-workflow portfolio. It is not a second app.

### Q2. Where is the code?

[healthcare-intel-platform](https://github.com/ai-xps/healthcare-intel-platform). Read `docs/SYSTEM.md` there.

### Q3. Why keep a separate bridge folder?

So the plan, sequencing, and sibling links stay readable without duplicating the application tree.

### Q4. What is Segment 1?

Build and evidence the Healthcare Intelligence Platform teaching RAG service.

### Q5. What is not in progress here?

Segments 3 and 4. The governed claim beside `/ask` is already in the platform (ADR 0012). It is not in this folder.

### Q6. Is this clinically validated?

No. The platform it points to is educational and synthetic-only.

### Q7. Who owns delivery evidence?

Git history, tests, and docs inside `healthcare_intel_platform`.

### Q8. What should a visitor read first?

This README, then the platform README and SAFETY.md.

### Q9. Does this folder import the platform?

No. Repositories stay separate.

### Q10. What does 'bridge' mean?

A focused transition plan from learning into a demonstrable AI engineering deliverable.

---

## What this project does

### Q1. What deliverable does the bridge define?

One end-to-end teaching retrieval app with tests, evaluation, docs, and a short demo.

### Q2. What learning pathway sits beside it?

Practical AI engineering learning, with the evaluation method in [ai-ds-learning](https://github.com/ai-xps/ai-ds-learning).

### Q3. Does the bridge contain FastAPI code?

No. FastAPI lives under `healthcare_intel_platform/src/hip`.

### Q4. Does the bridge contain eval datasets?

No. Those live under `healthcare_intel_platform/eval/`.

### Q5. What continuity links does it list?

The platform, the terminology authority, the fine-tune lab, and the evaluation-method vault. Nothing else is part of this map.

### Q6. What is the claim-path note?

Hand-verified claim paths sit beside the text baseline in the platform; they do not replace the quote.

### Q7. When does a Bayesian posterior appear?

Only when the platform request asks for it; it does not change the quote.

### Q8. How do you show progress?

Point at platform commits, tests, CI, and Notion tasks synced from that evidence.

### Q9. Is there a second RAG app here?

No.

### Q10. What happens after Segment 1?

Governed demo on the same service: human stop and one deploy — not a new platform.

---

## How it works

### Q1. How do folders relate on disk?

This map and the platform are separate GitHub repositories. The table in the README is the link. A local checkout may still place the folders side by side; the published pages use the GitHub URLs.

### Q2. How should agents use this folder?

As orientation. Implement and verify in the platform repo.

### Q3. Where are interview talking points for RAG?

`healthcare_intel_platform/docs/INTERVIEW.md` and `docs/EXPLAINER_QA.md`.

### Q4. Where is the system guide?

`healthcare_intel_platform/docs/SYSTEM.md`.

### Q5. Where are ADRs?

`healthcare_intel_platform/docs/adr/`.

### Q6. How is sequencing enforced?

By discipline and Notion segment fields, not by a build monorepo.

### Q7. Can I delete this folder?

Only if you move its continuity text somewhere durable first. The platform does not need it to run.

### Q8. Does CI run here?

No application CI here; platform has `.github/workflows`.

### Q9. Where do reading notes live?

Outside these repositories. Papers are not copied into the platform.

### Q10. What is the honesty rule?

Do not claim Segment 3 or 4 from this folder. The governed claim is platform work (ADR 0012), not a bridge feature. Say that Segments 3 and 4 are not started.

---

## Quality, safety, and limits

### Q1. How do you avoid duplicate apps?

Bridge README states this folder is not a second application.

### Q2. How do you avoid clinical overclaim?

Always defer to platform SAFETY.md language.

### Q3. What if Notion tasks disagree with git?

Prefer repository evidence; update Notion.

### Q4. What is good enough for Segment 1?

App runs from docs; tests/CI; eval + limitations; explainable architecture; five-minute demo.

### Q5. What is out of scope?

Unlimited research, second platforms, clinical validation claims.

### Q6. How is learning time bounded?

Notion sprint plan: small M/W/F blocks; optional short Tue/Thu learning.

### Q7. What evidence is interview-ready?

Platform demo script + SYSTEM.md + tests.

### Q8. What should not be pasted into chat logs?

Secrets, patient data, proprietary employer code.

### Q9. Are unrelated notebooks part of the bridge?

No. This repository only maps Segment 1.

### Q10. How do you keep siblings from coupling?

No imports across sibling repos; links in docs only.

---

## How it connects to other work

### Q1. Link to Healthcare Intelligence Platform?

Primary code home: [healthcare-intel-platform](https://github.com/ai-xps/healthcare-intel-platform). Synthetic terminology: [clinical-term-kg](https://github.com/ai-xps/clinical-term-kg). Open the platform explainer next.

### Q2. Link to finetune-model-lab?

Behaviour lab for answer, abstain, and refuse: [finetune-model-lab](https://github.com/ai-xps/finetune-model-lab). It is not required to finish Segment 1.

### Q3. Link to ai-ds-learning?

Method for choosing eval floors and studying concepts: [ai-ds-learning](https://github.com/ai-xps/ai-ds-learning).

### Q4. Where are ports and decision records?

Applied in the platform, in `src/hip/retrieve/ports.py` and `docs/adr/`.

### Q5. Is there another clinical app in Segment 1?

No. Segment 1 is the teaching retrieval platform and the siblings in the table above. It is not a disposition system and it is not for patient care.

### Q6. Link to Notion Bridge project?

Status and tasks; keep synced from git evidence.

### Q7. Where is the governed claim?

In the platform, beside `/ask`, under ADR 0012. A missing source span is refused and stored. A human yes/no is required before approval. This folder does not implement it.

### Q8. Link to Domain transfer?

Segment 4; synthetic company records later.

### Q9. Link to AI Reading pack?

Research notes feed judgement; not runtime deps.

### Q10. What should a curious person ask next?

Open platform Q1–Q10, then ask to see `scripts/demo.sh`.

---

*Generated for interview and walkthrough use. Prefer repo evidence over memory. Update answers when the code changes.*
