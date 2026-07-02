# MAGMA — Learning Build

A from-scratch implementation of the Multi-Graph Agentic Memory (MAGMA)
architecture, built module by module as a learning project.

Stack: **Neo4j** (four relation graphs) + **pgvector** (semantic vector store).

## Roadmap

| Module | Paper Section | Concept | Code |
|---|---|---|---|
| 0 | 3.1 | Architectural overview, why two stores | Docker env, connection clients |
| 1 | 3.2 (Data Structure 𝒢) | Unified schema across vector DB + 4 graphs | Schema + first memory write |
| 2 | 3.4 (Fast Path) | Synaptic Ingestion | Sync write pipeline |
| 3 | 3.4 (Slow Path) | Asynchronous Consolidation | Background consolidation job |
| 4 | 3.3 (Router) | Intent-Aware Router | Query classifier |
| 5 | 3.3 (Retrieval) | Adaptive Topological Retrieval | Graph traversal + vector search fusion |
| 6 | 3.3 (Synthesizer) | Context Synthesizer | Narrative generation from retrieved subgraph |
| 7 | End-to-end | Full pipeline | Integration + eval harness |

Each module ships as `src/<layer>/moduleN_*.py` with a matching notebook in
`notebooks/` for experimentation, and a `docs/moduleN.md` write-up.

## Setup

```bash
cd docker && docker compose up -d
cp .env.example .env
pip install -r requirements.txt
```

Neo4j browser: http://localhost:7474 (neo4j / magma_dev_pw)
