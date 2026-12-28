# ADR 0002 — One graph persistence approach for the first slice

Date: 28 December 2026  
Status: accepted 28 December 2026

## Context

CTKG already stores OWL Turtle, SHACL shapes, and a JSON projection. HIP can walk a teaching graph and optionally export to Neo4j. The programme forbids adding both a triplestore and a property graph unless measured needs justify both.

## Decision

G2 uses the current CTKG release, projection, and HIP terminology/graph path payloads. No new graph database.

## Alternatives

- Stand up Neo4j for G2. Rejected: HIP already treats Neo4j as optional and `ask` still reads the in-memory graph.
- Add a separate RDF triplestore. Rejected: CTKG already loads Turtle in process.

## Consequences

Graph queries in G2 are whatever the current projection and HIP path payloads can answer. SPARQL stays off unless CTKG is started with `CTKG_ENABLE_SPARQL`.
