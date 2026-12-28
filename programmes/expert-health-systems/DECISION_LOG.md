# Decision log

| Date | Decision | Alternatives | Evidence | Trade-off | Reconsider when |
| --- | --- | --- | --- | --- | --- |
| 2026-12-28 | Keep EHS as an umbrella over existing repos | New EHS monorepo | G0 audit found working CTKG, HIP, EvidenceOps, 07, and 08 | Integration work stays distributed | A typed adapter cannot express a required contract |
| 2026-12-28 | First slice is SYN-042 / ACS teaching cases | New domain | Existing C-17, C-18, C-19 fixtures and Northmere ACS note | Narrow demo | ACS slice is reproducible and a second domain is justified |
| 2026-12-28 | G2 is deterministic | Start with an LLM worker | Native EvidenceOps A/B/C/D remain 21/96 | Less fluent prose | A measured deterministic limitation is recorded |
| 2026-12-28 | Reuse CTKG OWL/SHACL/JSON projection | Add a triplestore or Neo4j for G2 | CTKG health shows ontology parse, SHACL conform, projection present | Two graph styles already exist inside CTKG/HIP; do not add a third | A measured query cannot be answered by current projection or allowlisted SPARQL |
| 2026-12-28 | Do not add pgmpy in G2 | Rewrite HIP Bayesian sidecar in pgmpy | HIP already enumerates the teaching joint | Less library familiarity | The frozen uncertainty question cannot be answered by the existing sidecar |
| 2026-12-28 | EvidenceOps remains the only supervisor | New EHS orchestrator | EvidenceOps already has LangGraph, review, and HIP/CTKG adapters | G2 may run before EvidenceOps integration | EvidenceOps cannot host the typed slice trace |
| 2026-12-28 | Leave the 08 campaign running | Pause it for EHS measurements | PID 13744 still writing cycles | EHS M5-B/C waits | Campaign ends or owner accepts contention |

Owner/reviewer: An. Cursor recorded the evidence. G1 was accepted on 28 December 2026. G2 code has not started.
