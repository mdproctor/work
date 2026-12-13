## D1: Finding type strategy

**Choice:** Extend the existing `Finding` record with `question` and `context` fields
**Alternatives:**
- New `InspectionFinding` type — isolation but two finding types to map between
- Compose `Finding` + `QuestionContext` wrapper — finding stays pure but extra indirection
**Rationale:** Single finding type across the codebase. All consumers (DimensionGrade, QualityReport, GateResult) inherit the richer fields. `suggestedFix` is already a nullable remediation hint; `question` replaces it with an LLM-answerable version.
**Trade-offs:** Existing code that constructs `Finding` needs updating if new fields are non-nullable. Mitigated by making `question` and `context` nullable.
**Sources:** `cognition/src/main/java/.../review/Finding.java`, `DimensionGrade.java`, `QualityReport.java`
**Exploration:** quick
**Status:** captured

## D2: Module placement

**Choice:** `mindmap-intelligence` consolidation package
**Alternatives:**
- `cognition` — near review types but creates reverse dependency to mindmap-intelligence for gap detection
- New `quality-inspection` module — clean but overkill for a single phase
**Rationale:** Same package as all other consolidation phases. Direct access to MindMapStore, CaseMemoryStore, InformationGapDetector, MindMapAnalyzer (via mindmap-core dependency). Produces findings that cognition module can consume.
**Trade-offs:** Finding record extension lives in cognition-api (where Finding is defined); the phase that produces findings lives in mindmap-intelligence. This split already exists (ExperienceConsolidationPhase produces signals consumed by cognition).
**Sources:** `ConsolidationPhase.java`, `KnowledgeEnrichmentPhase.java`, `ExperienceConsolidationPhase.java`
**Exploration:** quick
**Status:** captured

## D3: Execution model

**Choice:** ConsolidationPhase with @Priority(50)
**Alternatives:**
- Standalone service called after runGestation() — more control but inconsistent with phase model, no ProgressScope wiring
**Rationale:** Consistent with all other post-gestation work. Gets ProgressScope, CDI lifecycle, beginTick for free. Priority 50 runs after all content-producing and confidence-adjusting phases.
**Trade-offs:** Runs inside the consolidation tick, so findings are computed per-tick rather than once at the end. For single-pass generation pipelines this is equivalent; for multi-pass it re-inspects each pass (which is actually useful for delta tracking).
**Sources:** `ConsolidationScheduler.java:342-408`, `GenerationPipeline.java:runGestation()`
**Exploration:** quick
**Status:** captured

## D4: Category scope

**Choice:** All 8 categories in this issue
**Alternatives:**
- 5 categories (existing detectors only) — smaller scope but incomplete framework
- 3 categories (minimal viable) — proves framework but too thin
**Rationale:** The framework value comes from comprehensive coverage. Missing references needs surface form trie scanning; structural anomalies need k-core analysis — both are available in existing code (RetokenisationPhase has trie building, MindMapAnalyzer has k-core). Complete coverage gives DarwinGestationTest a single API to replace its ad-hoc QualitySnapshot.
**Trade-offs:** Larger implementation scope (L/High). Some categories may produce noisy findings initially (noise node detection needs tuning thresholds).
**Sources:** Issue #1371 acceptance criteria, `MindMapAnalyzer.java` (orphans, contradictions, kCores), `InformationGapDetector.java`, `RetokenisationPhase.java` (trie building)
**Exploration:** quick
**Status:** captured

## D5: Delta comparison storage

**Choice:** Sentinel node property for delta summary
**Alternatives:**
- ConsolidationArtifact only — no persistence between ticks
- Both sentinel + artifact — redundant storage
**Rationale:** Follows the established sentinel pattern from ExperienceConsolidationPhase (`_consolidation-state` node with properties). Store serialised category counts as properties on a sentinel node. No new storage mechanism needed. Report also returned via `artifacts()` for callers to inspect.
**Trade-offs:** Sentinel node is in the graph alongside real data nodes. Established convention — `_consolidation-state` prefix marks it as infrastructure.
**Depends on:** D3 (ConsolidationPhase model provides artifacts() mechanism)
**Sources:** `ExperienceConsolidationPhase.java` sentinel pattern, `ConsolidationPhase.artifacts()`
**Exploration:** quick
**Status:** captured
