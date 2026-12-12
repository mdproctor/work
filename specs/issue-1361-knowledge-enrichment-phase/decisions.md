## D1: Graph mutation scope

**Choice:** Full graph mutation — properties, edges, and new child nodes
**Alternatives:**
- Properties only — lower risk but wastes LLM capability
- Properties + edges to existing nodes — mid-ground but still limits value
**Rationale:** The LLM already reasons about entities and relationships; limiting output to properties discards that capability
**Trade-offs:** Higher complexity in validation; risk of hallucinated entities entering the graph (mitigated by INFERRED confidence)
**Sources:** Issue #1361 acceptance criteria; InformationGapScore.java (gap types include CONNECTED_UNKNOWN which implies missing connections)
**Exploration:** quick
**Status:** captured

## D2: LLM interaction pattern

**Choice:** Reuse MindMapExtractor — build synthetic prompts per gap-node, feed through existing parse() → apply() pipeline
**Alternatives:**
- Custom structured JSON output — more control but duplicates entity resolution, subgraph placement, confidence handling
- Per-field prompts — simplest parsing but explodes call count and can't produce edges/nodes
**Rationale:** MindMapExtractor already solves entity resolution, dedup, subgraph routing, and structured JSON parsing. The parse(AnnotatedPassage) overload provides pre-matched entity context. Only new code needed is prompt construction and phase orchestration.
**Trade-offs:** Extraction JSON schema designed for passage text, not gap-filling — system prompt must steer the LLM toward filling gaps rather than narrating
**Depends on:** D1 (full mutation requires extraction-grade output)
**Sources:** MindMapExtractor.java:190 (parse method); AnnotatedPassage (from #1363 work); SelfStandardDerivationPhase.java (SessionPipeline pattern)
**Exploration:** quick
**Status:** captured
