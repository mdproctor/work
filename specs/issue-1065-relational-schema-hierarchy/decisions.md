# Decisions — #1065 RelationalSchema Hierarchy

## D1: Wiring approach for powerAsymmetry in situational detection

**Choice:** Single field on RelationalSchema + generalized computeRelational dispatch. Add `double powerAsymmetry` to `RelationalSchema`, extend `SituationalEvidence` with `relationalPowerAsymmetry`, fix `computeRelational()` to dispatch on the config's `field` value. Wire `social_hierarchical` to `{field: powerAsymmetry, transform: positive_part}`.

**Alternatives:**
- Generalized relational field map (`Map<String, Double>` on SituationalEvidence) — future-proof but over-engineered for 2 fields, loses type safety
- Separate hierarchical gain channel (via SocialContextInputComputer) — avoids pipeline changes but breaks symmetry with collaborative/competitive which use the relational gain

**Rationale:** Follows the existing design intent — `RelationalConfig.field()` was already there but `computeRelational()` was hardcoded to trust. The fix is a 3-line switch. Maintains symmetry: all three social modes use the same relational gain mechanism with different fields and transforms.

**Trade-offs:** Hardcoded field name dispatch in `computeRelational()` — adding a third relational dimension would require a third case in the switch. Acceptable because relational dimensions are unlikely to proliferate (trust, power, and potentially intimacy/utility are the full set).

**Sources:** `SituationalDetector.java:94-100`, `SituationalEvidence.java`, `situational-personality.yaml`, `SignalConfig.RelationalConfig`

**Exploration:** quick
**Status:** captured

## D2: Inference mechanism for powerAsymmetry

**Depends on:** D1 (field exists on RelationalSchema)

**Choice:** CAPS input history — `RelationalSchemaEvolutionPhase` reads per-interlocutor experience memories carrying CAPS input activations (`power_asymmetry`, `controlled`, `submission`) and computes a running average to shift the perceived power differential. Authored values seed the initial state; inference adjusts over time with EMA smoothing.

**Alternatives:**
- Keyword-based memory scanning — fine-grained but fragile, language-dependent, duplicates what the CAPS classifier already does
- LLM-based inference during consolidation — most accurate but expensive for every idle tick, overkill for a signal that changes slowly

**Rationale:** CAPS inputs already encode power dynamics. The classifier identifies `power_asymmetry`, `controlled`, `submission` from interaction text. Reusing those signals avoids duplicating classification work. The signal changes slowly (power relationships are stable), so consolidation-time aggregation is the right granularity.

**Trade-offs:** Coarser than language-level inference — only shifts when the CAPS classifier detects power dynamics in the interaction. If the classifier misses subtle power signals, the relational power score won't update. Acceptable because authored values provide the baseline; inference is a refinement.

**Sources:** `RelationalSchemaEvolutionPhase.java`, `SocialContextInputComputer.computePowerAsymmetry()`, CAPS topology `power_asymmetry`/`controlled`/`submission` input nodes

**Exploration:** quick
**Status:** captured
