# ADR 0005 — HIP `/retrieve` is not HIP `/ask`

Date: 28 December 2026  
Status: accepted 28 December 2026

## Context

Live probes on 28 December 2026 showed:

- `/ask` on the SYN-042 review question abstained with `weak_support` and returned no citations.
- `/retrieve` on the same question returned citations and did not apply those floors.
- `/retrieve` on the C-17 claim text returned the ACS overview passage that contradicts the claim.

EvidenceOps already prefers `/retrieve` and ignores generated answers.

## Decision

G2 uses `/retrieve` for citations and `claim_text`. Abstention for weak support remains an `/ask` or rule-level decision. `/retrieve` citations are not treated as an answered question.

## Consequences

CQ17 is mandatory. A G2 report that scores `/retrieve` hits as `/ask` answers fails the slice.
