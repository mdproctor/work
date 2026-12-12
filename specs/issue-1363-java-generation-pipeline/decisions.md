## D1: Data flow — direct-to-store

**Choice:** Direct-to-store. No engram JSON intermediate.
**Alternatives:**
- Engram JSON intermediate — adds serialisation boundary, human-readable checkpoint, but unnecessary since store snapshots serve the same purpose
- Both (store + optional export) — extra maintenance for the export format
**Rationale:** Each passage writes directly to MindMapStore + CaseMemoryStore. The trie grows incrementally. Store snapshots (via Snapshottable) provide debuggability. InceptionPipeline already handles store→connectome.
**Trade-offs:** No human-readable intermediate artifact between raw text and stores. Debugging relies on store snapshots and connectome export.
**Sources:** InceptionPipeline design spec, EngramImporter, Snapshottable API
**Exploration:** quick
**Status:** captured

## D2: Module placement — new generation-pipeline module

**Choice:** New module `generation-pipeline`.
**Alternatives:**
- In memory-seeding — co-locates with import machinery but conflates generation and import concerns
- In mindmap-intelligence — where extraction lives, but adds heavy dependencies
**Rationale:** Clean separation of concerns. Single-purpose: raw text → connectome. Depends on entity-token, mindmap-intelligence, memory-seeding, cognition.
**Trade-offs:** One more module in the reactor.
**Sources:** Existing module structure, InceptionPipeline in cognition/world/
**Exploration:** quick
**Status:** captured

## D3: LLM access — plain Java with constructor injection

**Choice:** Plain Java with constructor injection. No CDI.
**Alternatives:**
- CDI @ApplicationScoped — richer lifecycle but ties pipeline to Quarkus runtime
**Rationale:** Consistent with EngramImporter and InceptionPipeline. Tests can supply mocks or stubs. The pipeline takes MindMapExtractor (already wired to LLM) + stores as constructor args.
**Trade-offs:** Manual wiring in CDI contexts (a producer or factory is needed).
**Sources:** EngramImporter, InceptionPipeline patterns
**Exploration:** quick
**Status:** captured

## D4: Input format — structured passage list

**Choice:** Structured passage list (JSON/YAML). Ordered text passages with optional metadata.
**Alternatives:**
- Free-form documents via CorpusReader — needs document→passage splitting logic
- SPI with adapters — more flexible but over-engineered for current needs
**Rationale:** Simple, predictable input. Each passage is a unit of extraction. Metadata (source, date, category) enables provenance tracking. Can add CorpusReader adapter later.
**Trade-offs:** Requires passages to be pre-split. No automatic document chunking.
**Sources:** Existing engram.json structure
**Exploration:** quick
**Status:** captured

## D5: LLM annotation — enriched context via AnnotatedPassage

**Choice:** PassageEntityAnnotator produces a structured AnnotatedPassage. MindMapExtractor gets a new overload: parse(AnnotatedPassage, tenantId).
**Alternatives:**
- Pre-tokenised text — simpler but LLM loses original surface forms
- System prompt injection — doesn't change MindMapExtractor API but less structured
**Rationale:** The LLM sees original text plus structured entity annotations. It disambiguates rather than discovers. The AnnotatedPassage carries matched entities (with node IDs), JW candidates (with similarity scores), and co-occurrence context (entities mentioned nearby).
**Trade-offs:** New overload on MindMapExtractor. AnnotatedPassage is a new type to maintain.
**Sources:** PassageEntityAnnotator concept from #1363 issue, SurfaceFormTrie API
**Exploration:** quick
**Status:** captured

## D6: Enrichment timing — inline in Pass 1

**Choice:** Extract enrichments (PAD, SEC, OCC, action tendencies, distortions) per passage during generation.
**Alternatives:**
- Separate Pass 1.5 — per-entity enrichment after all passages, more LLM calls
- Defer to gestation — loses passage-level context
**Rationale:** The LLM already reads the passage. Extracting enrichments in the same call is efficient and preserves passage context. The Python pipeline's separate enrichment step was an artefact of its batch architecture, not a design advantage.
**Trade-offs:** More complex extraction prompt. Enrichment quality depends on passage quality.
**Sources:** Python pipeline's enrichment step, EngramImporter's EntityEnrichmentPhase
**Exploration:** quick
**Status:** captured
