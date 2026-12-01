## D1: Provenance scope

**Choice:** Both layers — memories get transcript-ref attributes, graduated MindMap nodes get TranscriptRef NodeRefs
**Alternatives:**
- Memories only — nodes trace back via source-memory-id → memory → transcript-ref (two-hop lookup for every audit query)
- Nodes only — memories remain unlinked to transcripts
**Rationale:** Full chain (transcript → memory → node) enables direct audit at every tier without chasing indirections
**Trade-offs:** Slight duplication — the same transcript ref appears on both the memory and the graduated node
**Sources:** tiered-memory-architecture-research-2026-10-31.md (lines 36, 128), NodeRef/SubThoughtRef patterns in mindmap-api
**Exploration:** quick
**Status:** captured

## D2: Coordinate format

**Choice:** Single ZIP entry path + optional range (path..path for consolidated memories spanning ticks)
**Alternatives:**
- Path list — comma-separated list of all source paths. Precise but verbose for large tick ranges
- Tick ID only — decouples from storage format but requires tick-to-path resolver at read time
**Rationale:** Matches CorpusReader.read(path) API directly. Range captures consolidation span without listing every intermediate tick.
**Trade-offs:** Sparse non-contiguous sources (e.g., memory referencing ticks 42, 78, 120) lose intermediate gaps — only endpoints captured
**Sources:** corpus-api CorpusReader.read(path), CorpusStore design spec (2026-06-11)
**Exploration:** quick
**Status:** captured

## D3: Population mechanism

**Choice:** Types + convention only — neocortex defines TranscriptRef and attribute keys; consumers (agency) populate via ExperienceEvent.metadata()
**Alternatives:**
- Enrichment step in neocortex — CaseEnrichmentStep that resolves coordinates from turn-id/timestamp (more infrastructure, requires transcript coordinate index)
- Both — types for happy path, enrichment as fallback for memories without refs
**Rationale:** S-scale issue. The experience recorder in agency already has the transcript path at recording time. No new runtime infrastructure needed in neocortex.
**Trade-offs:** Memories created without refs (biographical import, reflection synthesis) will not have transcript links. Acceptable — those don't originate from transcripts.
**Sources:** ExperienceEvents.toMemoryInput() metadata merge, ExperienceAttributeKeys pattern
**Exploration:** quick
**Status:** captured

## D4: Consolidation propagation

**Choice:** Auto-propagate — ExperienceConsolidationPhase reads transcript-ref from seed memory and adds TranscriptRef NodeRef to graduated node, computing range across all sources
**Alternatives:**
- Resolve on demand — nodes trace back via source-memory-id → memory → transcript-ref (no duplication, but two-hop lookup)
**Rationale:** Graduated nodes already copy source-memory-id. Adding transcript-ref propagation is one code change in the existing phase. Direct lookup is worth the marginal duplication.
**Trade-offs:** Data duplication — transcript ref exists on both memory and node. If the memory's ref is corrected, the node's ref becomes stale (unlikely scenario — transcript paths are immutable).
**Sources:** ExperienceConsolidationPhase.graduatedNode() pattern (source-memory-id, recent-source-memory-ids)
**Exploration:** quick
**Depends on:** D1 (both layers), D2 (coordinate format)
**Status:** captured
