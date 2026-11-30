## D1: Approach for PAD on non-person entities

**Choice:** Option 1 — extend extraction prompt to request PAD on all entity types
**Alternatives:**
- Derive entity PAD from memory PAD — chicken-and-egg: no initial PAD → no affect memories → nothing to derive from; can't bootstrap
- Both (extract + derive) — adds a consolidation phase, bumps scope beyond S/Med; the trajectory system already handles evolution once extraction seeds the value
**Rationale:** The data model (`NodeInput`, `NodeUpdate`, `MindMapNode`) and downstream consumers (`AffectTrajectoryDecorator`, `ModulationFactors`, `ModulationProfiles`) already support PAD on any entity type. The only gap is the extraction prompt and `ParsedEntity`. Once extraction seeds PAD, `AffectTrajectoryDecorator` fires on subsequent changes, building the trajectory automatically. `GoalAffectPhase` already demonstrates non-person PAD working end-to-end.
**Trade-offs:** Derivation from accumulated memories (option 2) would give a more stable, grounded PAD value over time. But the existing trajectory system handles that once the first seed exists. A dedicated derivation consolidation phase can be a follow-up if needed.
**Sources:** `MindMapExtractor.java:51-89` (extraction prompt — no PAD), `ParsedEntity.java:7-12` (no PAD fields), `NodeInput.java:19-21` (PAD fields exist), `GoalAffectPhase.java` (non-person PAD pattern), `AffectTrajectoryDecorator.java` (fires for all entity types), `ModulationFactors.java:48-67` (null PAD → no boost)
**Exploration:** quick
**Status:** captured

## D2: PAD on existing entity re-mentions

**Choice:** Update PAD on existing entities via `NodeUpdate` when extraction produces non-null PAD
**Alternatives:**
- Only set PAD on new entities, never update — loses evolving affect ("the hospital felt safe this time")
- Always overwrite — same as chosen, since `AffectTrajectoryDecorator` records the previous value before the overwrite
**Rationale:** Each re-mention in an affective context is an observation of current affect. `AffectTrajectoryDecorator` already intercepts `updateNode` PAD changes and records domain="affect" memories, preserving history. The node's PAD value represents the most recent observation, like `NodeActivity.observed()` does for recency. Re-mentions without affect (neutral context) return null PAD from the LLM and don't overwrite.
**Trade-offs:** None significant. The LLM might occasionally produce noisy PAD — but that's handled by confidence (INFERRED, not STATED) and the trajectory system averaging over time.
**Depends on:** D1 (extraction-based approach)
**Sources:** `MindMapExtractor.java:397-409` (existing entity re-mention path), `AffectTrajectoryDecorator.java` (records PAD changes as affect memories)
**Exploration:** quick
**Status:** captured
