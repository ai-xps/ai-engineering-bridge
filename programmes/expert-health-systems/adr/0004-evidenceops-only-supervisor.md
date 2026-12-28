# ADR 0004 — EvidenceOps is the only supervisor

Date: 28 December 2026  
Status: accepted 28 December 2026

## Context

EvidenceOps already provides one LangGraph supervisor, typed HIP/CTKG adapters, policy, checkpoints, and human review. Native multi-agent comparison showed no gain: A/B/C/D all 21/96.

## Decision

Do not create a second EHS supervisor. G2 produces a deterministic trace first. EvidenceOps integration waits for G4, after checkpoint, idempotency, permissions, and resume behaviour remain the proven path.

## Alternatives

- LangGraph rewrite inside a new EHS package. Rejected.
- Multi-agent fan-out for the first demo. Rejected until a measured benefit exists.

## Consequences

G2 can be a small deterministic runner. It must not become a competing orchestrator.
