# ADR 0001 — Reuse existing components

Date: 28 December 2026  
Status: accepted 28 December 2026

## Context

EHS needs terminology, evidence, orchestration, and evaluation. Those capabilities already exist in CTKG, HIP, EvidenceOps, the agent-reliability benchmark, and the inference benchmark.

## Decision

The first slice reuses those repositories through their current HTTP or documented contracts. No EHS monorepo, second RAG stack, or second supervisor.

## Alternatives

- Copy the healthcare cluster into empty slot `01-ai-xps`. That copy remains a separate hold-back decision.
- Build a new integrated service. Rejected for G2 because it would duplicate working contracts.

## Consequences

G2 is an integration trace, not a new platform. Component READMEs stay authoritative for run instructions.
