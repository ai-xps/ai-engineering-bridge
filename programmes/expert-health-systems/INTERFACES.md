# Typed interfaces — current contracts

These are the live contracts inspected on 28 December 2026. G2 must consume them. It must not invent a parallel schema.

## CTKG `POST /normalise`

Request:

```json
{"surface": "chest pain", "release_id": null}
```

Matched result fields: `outcome`, `coding.system`, `coding.code`, `coding.display`, `coding.key`, `qualifiers[]`, `release_id`, `audit_rule_id`, `safety.clinical_use`, `safety.validation`.

Abstain reasons already defined: `unknown_span`, `ambiguous_candidates`, `inactive_concept`, `mapping_not_accepted`, `qualifier_unparsed`, `provenance_missing`, `release_mismatch`.

The live EvidenceOps contract returns no candidate list. Do not invent candidates after an abstention.

## HIP `POST /retrieve`

Request: `question`, `corpus`, `top_k`, `include_graph`.

Response: `outcome` (`retrieved` / `empty` / `abstained`), `citations[]` with `passage_id`, `document_id`, `version`, `section`, `quote`, plus `retrieval.terminology_paths` and `retrieval.graph_paths`. Generator name is `none`. The writer is not called.

`/retrieve` does not apply `/ask` weak-support floors. EvidenceOps already prefers `/retrieve` and discards `/ask` answers.

## HIP `POST /ask`

Used only as the abstention comparator. Generated `answer` is untrusted. SYN-042 review question abstains with `weak_support`.

## HIP teaching Bayesian sidecar

`src/hip/bayesian/network.py` enumerates a 486-atom joint. Engine name `enumerated_joint_v1`. Not pgmpy. Default `/ask` leaves `evidence_support` null unless `include_bayesian` is true. EvidenceOps live retrieve currently sends `include_bayesian: false` on the `/ask` fallback.

## EvidenceOps

Default integration mode is mock. Live mode is opt-in. One LangGraph supervisor owns routing, policy, checkpoints, and human review. G2 may produce a deterministic trace before EvidenceOps integration. G4 is the durable orchestration gate.

## Slice trace — required typed fields for G2

A G2 trace must keep these classes separate:

- `terminology`: CTKG normalise result
- `evidence`: HIP retrieve citations
- `graph_or_terminology_path`: optional path with `source_passage_id`
- `rule`: rule id, version, inputs, result, rationale
- `posterior`: optional, default absent
- `disposition`: outcome, abstain or fail-closed reason
- `safety`: synthetic labels

No composite confidence score.
