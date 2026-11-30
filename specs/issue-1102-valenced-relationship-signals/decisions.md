## D1: Interaction signal source for JPAF disposition evolution

**Choice:** `InteractionAppraised` is the sole JPAF signal source for interactions. `RelationshipRecorded` stays NEUTRAL — it records the relationship fact, not its valence. `RelationshipPressureSource` becomes dead code (never receives non-NEUTRAL events).
**Alternatives:**
- Make `RelationshipProcessor` derive valence, remove `InteractionAppraised` — more semantically aligned but requires passing appraisal context into `memory-core`, which has no cognition dependency
**Rationale:** `InteractionAppraised` already works and is wired into the disposition pipeline. It derives valence from the appraisal's SEC conduciveness dimension, which is the most accurate signal available. Avoids a cross-layer dependency and the dedup problem (same interaction surfacing as both `InteractionAppraised` and valenced `RelationshipRecorded`).
**Trade-offs:** `RelationshipPressureSource` becomes unused — should be removed or marked as dormant. The relationship memory itself carries no valence signal, which means offline analysis of relationship memories can't reconstruct the quality without joining back to the appraisal.
**Sources:** CognitionCore.java:649-656 (InteractionAppraised emission), CognitionCore.java:764-811 (deriveQualitySignal), RelationshipProcessor.java:53 (always NEUTRAL), DispositionSignalRecorder.java:62 (onInteractionAppraised)
**Exploration:** quick
**Status:** captured

## D2: Goal-outcome disposition signal source

**Choice:** `GoalAffectPhase` emits a new `GoalOutcomeRecorded` CDI event when a goal reaches a terminal state (completed/abandoned/dormant). A `GoalOutcomePressureSource` implements `TraitPressureSource<GoalOutcomeRecorded>` and translates the outcome into trait activations. `DispositionSignalRecorder` observes the event.
**Alternatives:**
- Route goal observations through `ExperienceRecorderCore` so they fire `ExperienceRecorded` — reuses existing infrastructure but muddies the dedup boundary since `ExperienceRecorded` already cascades into `RelationshipProcessor`
- Read goal outcomes directly from MindMap during the reflection phase (pull model) — simpler but breaks the event-driven pattern the rest of the pipeline uses
**Rationale:** Clean boundary: consolidation detects the outcome, disposition pipeline consumes it. Follows the existing pressure source pattern (one event type, one source). No dedup complications — goal outcomes are a separate derivation chain from interactions.
**Trade-offs:** Requires `GoalAffectPhase` to depend on CDI events (it currently uses internal `pendingSignals`). The event must carry enough context for the pressure source to decide which disposition term to activate.
**Sources:** GoalAffectPhase.java:129-192 (applyOccAppraisal, terminal goal detection), DispositionSignalRecorder.java:58-62 (observer pattern), TraitPressureSource interface
**Exploration:** quick
**Status:** captured
