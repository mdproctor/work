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

## D3: Goal-outcome to disposition term mapping

**Choice:** Same dominant/auxiliary mapping as interactions. Completed goal → dominant term (success reinforces primary orientation). Abandoned/failed goal → auxiliary term (the backup orientation was engaged under strain). Dormant goals do not activate.
**Alternatives:**
- Drive-axis mapping — map the goal's originating drive axis to specific disposition terms via the derivation engine. More precise but complex, and goal nodes may not reliably carry drive-axis metadata
- Outcome-valence weighted — multiple activations for stronger outcomes. But JPAF is count-based, not weight-based, so magnitude would need repeated `recordActivation` calls
**Rationale:** Consistent with `InteractionPressureSource`. Uses the same psychological logic: success reinforces the primary type, failure engages the secondary. Simple and testable.
**Trade-offs:** All goal outcomes carry equal weight regardless of goal importance. A trivial completed goal and a major life achievement both produce one activation.
**Depends on:** D2 (GoalOutcomeRecorded event)
**Sources:** RelationshipPressureSource.java:37-42 (dominant/auxiliary mapping pattern), InteractionPressureSource.java (same pattern), issue #1060 comment 2 (polarity encoded by which term, not by valence flag)
**Exploration:** quick
**Status:** captured

## D4: Remove RelationshipPressureSource

**Choice:** Delete `RelationshipPressureSource`. It is dead code — never receives non-NEUTRAL events in production, and D1 explicitly designates `InteractionAppraised` as the sole interaction signal source.
**Alternatives:**
- Keep dormant with documentation — preserves code for a hypothetical future where `RelationshipRecorded` carries valence, but that contradicts D1
**Rationale:** Dead code creates confusion about which path is active. The dedup rule (one source per derivation chain) means it shouldn't coexist with `InteractionPressureSource`. Removing it makes the architecture honest about which event carries disposition signals.
**Trade-offs:** None — the code is unreachable in production. `DispositionSignalRecorder` still observes `RelationshipRecorded` but no `TraitPressureSource<RelationshipEvent>` will be found, so `record()` returns early at the null-source check.
**Depends on:** D1 (InteractionAppraised is sole source)
**Sources:** RelationshipPressureSource.java (entire file), DispositionSignalRecorder.java:69 (source lookup by event class)
**Exploration:** quick
**Status:** captured
