# MIF Converters

Reference converters between AI-memory systems and the **Memory Interchange
Format** ([MIF](https://github.com/modeled-information-format/MIF)). They read a
vendor memory store and emit a portable envelope — the **MPF Corpus Envelope**,
proposed in [MIF issue #77](https://github.com/modeled-information-format/MIF/issues/77)
as a **MIF Container Profile** (a multi-record container around MIF memory units +
DoclingDocument document records).

> **Status.** These emit the MPF v0.2 envelope today. As the Container Profile
> proposal lands, the envelope folds into MIF (kind=memory → MIF memory;
> kind=document → DoclingDocument; fact/event → MIF memories with `memoryCategory`).
> Intended to transfer to the `modeled-information-format` org once accepted.

## Adapters (`adapters/`)

| Adapter | Source system | Reads | Emits |
|---|---|---|---|
| `mempalace` | MemPalace palaces | palace store | envelope (level-1, already upstream in MIF) |
| `mem0` | [Mem0](https://github.com/mem0ai/mem0) | Qdrant vector store + SQLite history, or Mem0 Platform | memories + entity triples + history facts |
| `letta` | [Letta](https://github.com/letta-ai/letta) | Letta agent memory | core/archival memories |
| `cognee` | [Cognee](https://github.com/topoteretes/cognee) | Cognee knowledge engine | memories + knowledge-graph relations |
| `graphiti` | [Graphiti](https://github.com/getzep/graphiti) | Neo4j / FalkorDB temporal KG | temporal facts + entities |

Each adapter is a standalone CLI (no runtime dependency on MNEMOS):

```bash
python -m adapters.mem0 --qdrant-path /tmp/qdrant --emit-history-facts --out mem0.envelope.json
python -m adapters.graphiti --neo4j-uri bolt://localhost:7687 --neo4j-user neo4j --out graphiti.envelope.json
python -m adapters.letta  --out letta.envelope.json
```
All accept `--out <file>` and most accept `--post <mnemos-url> --api-key <token>`
to stream straight into a MIF/MPF-speaking store.

## Tools (`tools/`)

- `docling_import` — ingest source documents (PDF/PPTX/HTML/…) via
  [Docling](https://github.com/docling-project/docling) into `kind: document`
  records (so source documents travel with the memories derived from them).
- `mpf_validate` — validate an envelope against the schema.

## MIF level mapping

Adapters target **level 1–2** (minimal/standard) by default and carry **level-3
citations** where the source provides provenance (e.g. mem0 history, graphiti
temporal edges). Lossiness per adapter is documented in each module's docstring.

## Relationship to Charon

The live import/export REST service (`/v1/import`, `/v1/export`) is
[MNEMOS Charon](https://github.com/ncz-os/charon); these are the extracted,
dependency-free **reference** converters intended for the MIF ecosystem.

## License
MIT (matches MIF).
