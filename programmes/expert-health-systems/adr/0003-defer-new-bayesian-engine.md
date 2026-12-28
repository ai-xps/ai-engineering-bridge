# ADR 0003 — Defer a new Bayesian engine

Date: 28 December 2026  
Status: accepted 28 December 2026

## Context

The programme includes a Bayesian module only when variables, states, DAG, priors, and CPDs can be specified and tested. HIP already has a teaching evidence-support network with those artefacts. It is not pgmpy and not a diagnosis model.

## Decision

G2 does not add pgmpy and does not require a posterior. If a later slice needs uncertainty, reuse the HIP sidecar first and keep the posterior typed and separate from the rule outcome.

## Alternatives

- Implement a new pgmpy network now. Rejected: no frozen uncertainty question in the C-17 slice requires it.
- Treat retrieval scores as probabilities. Rejected.

## Consequences

C-17 remains a deterministic contradiction. CQ23 stays a later check.
