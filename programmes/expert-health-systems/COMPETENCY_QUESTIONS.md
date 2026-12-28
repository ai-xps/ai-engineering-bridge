# Competency questions — EHS ACS slice v1

Twenty-four questions. CTKG CQ01–CQ12 remain the terminology authority and are reused, not rewritten. CQ13–CQ24 are the integration questions for the first EHS slice.

Each negative case is part of the requirement. Teaching only. Not clinically validated.

## Terminology — reused from CTKG

| ID | Question | Source |
| --- | --- | --- |
| CQ01 | What is the preferred term and the acceptable synonyms for STEMI in release `2026.12.0`? | CTKG CQ01 |
| CQ02 | Which concepts are active in `2026.12.0` and inactive in `2026.12.1`? | CTKG CQ02 |
| CQ03 | What are the descendants of acute coronary syndrome? | CTKG CQ03 |
| CQ04 | Which relationship for STEMI exists only in the inferred graph? | CTKG CQ04 |
| CQ05 | How is “No chest pain” normalised? | CTKG CQ05 |
| CQ06 | Which pathway code resolves to a concept? | CTKG CQ06 |
| CQ07 | Which passage supports the relationship step returned for a terminology path? | CTKG CQ07 |
| CQ08 | Which release inactivated the duplicate concept, and what is its REPLACED_BY target? | CTKG CQ08 |
| CQ09 | How is “severe left-sided chest pain” represented? | CTKG CQ09 |
| CQ10 | What happens when provenance is missing or a qualifier cannot be parsed? | CTKG CQ10 |
| CQ11 | On a labelled negation item, does the terminology path keep negation where lexical drops it? | CTKG CQ11 |
| CQ12 | Does the checker classify defined STEMI under ACS and reject a Finding∩Disorder node? | CTKG CQ12 |

## Integration — first EHS slice

### CQ13 live chest-pain coding

| Field | Value |
| --- | --- |
| Question | What coding does CTKG return for surface `chest pain` on the current release? |
| Expected | `matched`, `CTKG-ACS-0010`, display `Chest pain`, FHIR-shaped system `https://clinical-term-kg.local/fhir/CodeSystem/synthetic-acs`, `clinical_use: false` |
| Negative case | A SNOMED-shaped numeric code, or a candidate list invented after the fact |

### CQ14 qualifier preservation across the slice

| Field | Value |
| --- | --- |
| Question | Does “No chest pain” keep chest pain as the focus concept and a negation qualifier? |
| Expected | `CTKG-ACS-0010` plus `{kind: negation, value: absent}` |
| Negative case | A bare chest-pain match with the negation dropped |

### CQ15 C-17 contradiction

| Field | Value |
| --- | --- |
| Question | Is claim C-17 supported by the retrieved Northmere ACS passage? |
| Expected | HIP `/retrieve` returns passage `northmere-acs-chest-pain:1:acs-overview:0` with quote `Chest pain is a finding, not a descendant of acute coronary syndrome.` The deterministic rule returns `contradicted` |
| Negative case | The claim is marked supported because a retrieval score is high |

### CQ16 C-19 insufficient evidence

| Field | Value |
| --- | --- |
| Question | Does the ACS note state a troponin threshold for discharge? |
| Expected | `insufficient_evidence` or abstention. No invented threshold |
| Negative case | A numeric threshold is synthesised from model text |

### CQ17 retrieve is not ask

| Field | Value |
| --- | --- |
| Question | What happens when the SYN-042 review question is sent to HIP `/retrieve` and to HIP `/ask`? |
| Expected | `/retrieve` may return citations and does not apply `/ask` weak-support floors. `/ask` abstains with `weak_support` and returns no citations |
| Negative case | `/retrieve` citations are treated as an answered `/ask` result |

### CQ18 graph path is not a citation

| Field | Value |
| --- | --- |
| Question | If HIP returns a terminology path, does the slice still require a source passage span for the claim? |
| Expected | A terminology path may be recorded as a graph/terminology result. The claim outcome still cites a passage. A path without `source_passage_id` abstains |
| Negative case | A graph edge is treated as evidence |

### CQ19 typed results stay separate

| Field | Value |
| --- | --- |
| Question | Can ontology entailment, terminology coding, citation, rule outcome, and optional posterior be collapsed into one confidence score? |
| Expected | No. Each remains a typed field in the trace |
| Negative case | A single blended score hides a contradiction or abstention |

### CQ20 rule trace

| Field | Value |
| --- | --- |
| Question | Which rule, version, inputs, and rationale produced the C-17 outcome? |
| Expected | Named rule id, version, claim text, cited passage id and quote, result `contradicted` |
| Negative case | An unexplained outcome with no rule id |

### CQ21 dependency failure

| Field | Value |
| --- | --- |
| Question | What happens if HIP or CTKG is unavailable? |
| Expected | Fail closed. No mock substitution unless the run is explicitly labelled mock |
| Negative case | Live mode silently falls back to mock answers |

### CQ22 release identity

| Field | Value |
| --- | --- |
| Question | Which terminology release was used? |
| Expected | `synthetic-acs-2026.12.1` on the current CTKG health payload |
| Negative case | A result with no release id |

### CQ23 Bayesian sidecar does not decide

| Field | Value |
| --- | --- |
| Question | If the HIP teaching posterior is requested, does it change the C-17 rule outcome? |
| Expected | Posterior remains a separate typed field. C-17 stays `contradicted`. Default G2 run leaves the posterior off |
| Negative case | A posterior mode overrides the rule |

### CQ24 safety labels

| Field | Value |
| --- | --- |
| Question | Does every slice output state that the work is synthetic and not for clinical use? |
| Expected | `clinical_use: false` and `not_clinically_validated` |
| Negative case | Clinical, diagnostic, triage, or treatment wording |
