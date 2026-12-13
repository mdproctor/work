## D1: Execution model

**Choice:** ConsolidationPhase
**Alternatives:**
- Standalone service — more control but loses lifecycle wiring (ProgressScope, beginTick, automatic pipeline execution)
- Phase delegates to service — testable service with phase wrapper, but more code for marginal gain
**Rationale:** Consistent with KnowledgeEnrichmentPhase and all other consolidation work. Gets SessionPipeline, ProgressScope, beginTick for free. Runs automatically after QualityInspectionPhase (@Priority(50)) at @Priority(51).
**Trade-offs:** Coupled to consolidation pipeline lifecycle. Cannot be run standalone without a full pipeline tick.
**Sources:** `KnowledgeEnrichmentPhase.java`, `ConsolidationPhase.java`, `QualityInspectionPhase.java`
**Exploration:** quick
**Status:** captured

## D2: Data passing from inspection to remediation

**Choice:** Direct chaining — remediation injects QualityInspectionPhase, calls inspect()
**Alternatives:**
- Re-inspect independently — runs detectors twice, redundant
- Shared state via sentinel node — complex serialisation for loose coupling
**Rationale:** Matches how KnowledgeEnrichmentPhase internally creates InformationGapDetector. Direct reference means the report is computed once and consumed immediately. No serialisation overhead.
**Trade-offs:** Tight coupling between inspection and remediation phases. If inspection is removed, remediation breaks at compile time (which is desirable — it's a hard dependency).
**Depends on:** D1 (both are ConsolidationPhases in the same pipeline)
**Sources:** `KnowledgeEnrichmentPhase.java:84-98` (internal gap detection pattern)
**Exploration:** quick
**Status:** captured

## D3: LLM interaction pattern

**Choice:** Reuse MindMapExtractor (parse + apply)
**Alternatives:**
- Direct AgentProvider — more flexible but requires new prompt templates and JSON parsing
- Hybrid (extractor for entities, direct for judgments) — two code paths
**Rationale:** MindMapExtractor already handles prompt construction, LLM invocation, JSON parsing, entity resolution, edge creation, and confidence assignment. Remediation prompts produce the same entity/relationship structure. Reuse avoids duplicating ~400 lines of extraction logic.
**Trade-offs:** Limited to what ParsedExtraction can express. Cannot capture remediation-specific metadata in the LLM response (outcome classification must be heuristic). Remediation prompts must conform to the extractor's expected JSON schema.
**Depends on:** D1 (phase has access to MindMapExtractor via factory)
**Sources:** `MindMapExtractor.java:192-204` (parse), `MindMapExtractor.java:215-222` (apply), `KnowledgeEnrichmentPhase.java:131-149` (enrichTypeGroup pattern)
**Exploration:** quick
**Status:** captured

## D4: Outcome classification

**Choice:** Heuristic from extraction result
**Alternatives:**
- Two-pass (extract then classify) — doubles LLM cost
- Single structured response — requires MindMapExtractor schema changes
**Rationale:** ParsedExtraction result gives clear signals: non-empty entities/relationships → RESOLVED; partial match → PARTIALLY_RESOLVED; null/empty → UNRESOLVABLE. For REMOVAL_RECOMMENDED, check if the extractor's contradictions list flags the finding's entity. Simple, no extra LLM calls.
**Trade-offs:** Less accurate than explicit LLM classification. Edge cases (partial extraction that doesn't actually address the finding) may be misclassified as RESOLVED. Acceptable for first iteration — can add a classification pass later if needed.
**Sources:** `MindMapExtractor.java:192-204` (ParsedExtraction structure), `ParsedExtraction.java`
**Exploration:** quick
**Status:** captured

## D5: Unresolved finding routing

**Choice:** Return in RemediationReport, defer concern file to #1373
**Alternatives:**
- Define ConcernFile SPI now — upfront design cost
- Log and skip — loses structured data
**Rationale:** Clean interface boundary. RemediationReport contains all outcomes categorised by type. #1373 consumes this report to populate the concern file. No forward dependency on unimplemented code.
**Trade-offs:** Unresolved findings exist only in memory until #1373 persists them. Acceptable because the pipeline runs end-to-end — the report is available immediately after remediation completes.
**Depends on:** D4 (outcomes determine what goes to concerns)
**Sources:** Issue #1373 (concern management — blocked by this issue)
**Exploration:** quick
**Status:** captured
