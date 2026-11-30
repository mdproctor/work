## D1: Interaction signal source for JPAF disposition evolution

**Choice:** `InteractionAppraised` is the sole JPAF signal source for interactions. `RelationshipRecorded` stays NEUTRAL — it records the relationship fact, not its valence. `RelationshipPressureSource` becomes dead code (never receives non-NEUTRAL events).
**Alternatives:**
- Make `RelationshipProcessor` derive valence, remove `InteractionAppraised` — more semantically aligned but requires passing appraisal context into `memory-core`, which has no cognition dependency
**Rationale:** `InteractionAppraised` already works and is wired into the disposition pipeline. It derives valence from the appraisal's SEC conduciveness dimension, which is the most accurate signal available. Avoids a cross-layer dependency and the dedup problem (same interaction surfacing as both `InteractionAppraised` and valenced `RelationshipRecorded`).
**Trade-offs:** `RelationshipPressureSource` becomes unused — should be removed or marked as dormant. The relationship memory itself carries no valence signal, which means offline analysis of relationship memories can't reconstruct the quality without joining back to the appraisal.
**Sources:** CognitionCore.java:649-656 (InteractionAppraised emission), CognitionCore.java:764-811 (deriveQualitySignal), RelationshipProcessor.java:53 (always NEUTRAL), DispositionSignalRecorder.java:62 (onInteractionAppraised)
**Exploration:** quick
**Status:** captured

## D2: Goal-outcome disposition signal delivery (revised after decision review R1-05/R1-07)

**Choice:** `GoalAffectPhase` returns a `GoalOutcomeDetected` variant of `ConsolidationArtifact` via its `artifacts()` method when a goal reaches a terminal state (completed/abandoned). The artifact flows through the existing consolidation pipeline: `ConsolidationScheduler` collects it → `ConsolidationCompleted` CDI event carries it → `ConsolidationMediator` stores it → `CognitionCore.drainForAgent()` picks it up and calls `DispositionSignalRecorder.onGoalOutcome()` via direct method call. Same delivery pattern as `InteractionAppraised`.
**Alternatives:**
- GoalAffectPhase fires a CDI event directly (original D2) — violates the consolidation pipeline's single-output-channel invariant. CDI event fires mid-consolidation before subsequent phases complete, creating a timing dependency and a side-channel. Creates a third inconsistent input mechanism for `DispositionSignalRecorder` (direct call, CDI @Observes, CDI event)
- Route through `ExperienceRecorderCore` — muddies dedup boundary
- Pull model from MindMap — breaks event-driven pattern
**Rationale:** Uses the existing consolidation data flow. CognitionCore remains the single orchestration point for disposition signals (consistent with InteractionAppraised). Goal outcomes are visible in `ConsolidationCompleted` for other consumers (attention, observability, journaling). Maintains ordering guarantees — disposition processing happens after all consolidation phases complete.
**Trade-offs:** One tick of latency between goal outcome detection and disposition activation (consolidation fires, next CognitionCore tick drains it). Acceptable given consolidation runs every 5 minutes and disposition evolution is a slow process.
**Sources:** ConsolidationScheduler.java:353-385 (artifact collection + ConsolidationCompleted), CognitionCore drainForAgent (RecurringThoughtDetected pattern match), GoalAffectPhase.java:154 (terminal state detection + outcome-emotion guard), decision review R1-05/R1-07
**Exploration:** quick → revised after decision review
**Status:** revised

## D3: Goal-outcome to disposition term mapping (revised after decision review R1-11)

**Choice:** Use OCC emotion data already computed by `GoalAffectPhase` to determine which disposition term to activate. The `GoalOutcomeDetected` artifact carries the OCC emotion type and intensity. Mapping:

| OCC Emotion | Disposition term | Psychological logic |
|-------------|-----------------|---------------------|
| Satisfaction | Dominant | Goal success affirms primary orientation |
| Relief | Auxiliary | Success despite difficulty — backup function was engaged |
| Disappointment | Auxiliary | Unmet expectations — the approach didn't work |
| Distress | Auxiliary | Painful failure — strong secondary activation |

Dormant goals do not activate — they can be reactivated, so the outcome isn't terminal for disposition purposes.

**Alternatives:**
- Binary positive/negative mapping (original D3) — collapses the OCC emotion data that is already computed and available. A completed goal that required deep auxiliary engagement (relief) would incorrectly reinforce the dominant
- Drive-axis mapping — complex, goal nodes may not carry drive-axis metadata reliably
**Rationale:** The OCC emotion data exists (GoalAffectPhase:142-168 computes it, stores it on the MindMap node as `outcome-emotion` and `outcome-emotion-intensity`). It provides richer dispositional information than a binary split. No additional computation needed — just passing the emotion type through the artifact into the pressure source. The mapping follows Jungian type dynamics: satisfaction reinforces the conscious primary function, relief and distress indicate the unconscious auxiliary was involved.
**Trade-offs:** More complex pressure source logic (4-way mapping vs 2-way). If GoalAffectPhase fails to compute an OCC emotion (appraisal unavailable), falls back to binary completed→dominant / abandoned→auxiliary.
**Depends on:** D2 (GoalOutcomeDetected artifact)
**Sources:** GoalAffectPhase.java:142-168 (OCC appraisal), GoalAffectPhase.java:154 (outcome-emotion storage), decision review R1-11 (OCC data already computed but ignored)
**Exploration:** quick → revised after decision review
**Status:** revised

## D4: Remove RelationshipPressureSource and dangling observer (amended after decision review R1-16)

**Choice:** Delete `RelationshipPressureSource` AND remove the `@Observes RelationshipRecorded` handler from `DispositionSignalRecorder`. Both are dead code — the pressure source never receives non-NEUTRAL events, and the observer always exits early at the null-source check after the pressure source is removed.
**Alternatives:**
- Keep dormant with documentation — contradicts D1
- Remove pressure source but keep observer — the observer fires on every RelationshipRecorded, enters record(), does sources.get(RelationshipEvent.class), gets null, returns. Wasted work proportional to relationship event frequency.
**Rationale:** Complete cleanup. D4's stated goal is to make the architecture honest about which path is active — keeping a CDI observer that always exits early contradicts that goal.
**Trade-offs:** None — both are unreachable in production.
**Depends on:** D1 (InteractionAppraised is sole source)
**Sources:** RelationshipPressureSource.java (entire file), DispositionSignalRecorder.java:58-61 (onRelationshipRecorded observer), decision review R1-16
**Exploration:** quick → amended after decision review
**Status:** revised
