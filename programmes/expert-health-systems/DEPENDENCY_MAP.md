# Dependency map — first EHS slice

```mermaid
flowchart LR
  Case[Frozen SYN-042 case] --> CTKG[CTKG POST /normalise]
  Case --> HIP[HIP POST /retrieve]
  CTKG --> Trace[Typed slice trace]
  HIP --> Trace
  HIP --> Rule[Deterministic C-17 rule]
  Rule --> Trace
  Trace --> Abstain[Abstain or fail closed]
```

## Runtime dependencies for G2

| Need | Provider | Current state |
| --- | --- | --- |
| Terminology | CTKG `:8001` | Live, release `synthetic-acs-2026.12.1` |
| Evidence | HIP `:8000` | Live, `/retrieve` available |
| Rule | To be added in G2 as a small versioned Python rule | Not implemented |
| Orchestration | EvidenceOps `:8081` | Live in mock mode; G4, not G2 |
| Evaluation | Agent reliability benchmark | Later; do not duplicate |
| Hardware evidence | Inference benchmark | Campaign running; do not interrupt |

## Non-dependencies for G2

- LLM worker
- Hermes
- MLX server
- Neo4j
- pgmpy
- Snowstorm / SNOMED
- AWS
- Lenovo
- A second supervisor

## Order

G2 needs CTKG and HIP. EvidenceOps integration waits until the deterministic trace exists. The 08 campaign is a preservation dependency: G2 must not contend with it by starting extra model workloads.
