## D1: Interaction signal source for JPAF disposition evolution

**Choice:** `InteractionAppraised` is the sole JPAF signal source for interactions. `RelationshipRecorded` stays NEUTRAL — it records the relationship fact, not its valence. `RelationshipPressureSource` becomes dead code (never receives non-NEUTRAL events).
**Alternatives:**
- Make `RelationshipProcessor` derive valence, remove `InteractionAppraised` — more semantically aligned but requires passing appraisal context into `memory-core`, which has no cognition dependency
**Rationale:** `InteractionAppraised` already works and is wired into the disposition pipeline. It derives valence from the appraisal's SEC conduciveness dimension, which is the most accurate signal available. Avoids a cross-layer dependency and the dedup problem (same interaction surfacing as both `InteractionAppraised` and valenced `RelationshipRecorded`).
**Trade-offs:** `RelationshipPressureSource` becomes unused — should be removed or marked as dormant. The relationship memory itself carries no valence signal, which means offline analysis of relationship memories can't reconstruct the quality without joining back to the appraisal.
**Sources:** CognitionCore.java:649-656 (InteractionAppraised emission), CognitionCore.java:764-811 (deriveQualitySignal), RelationshipProcessor.java:53 (always NEUTRAL), DispositionSignalRecorder.java:62 (onInteractionAppraised)
**Exploration:** quick
**Status:** captured
