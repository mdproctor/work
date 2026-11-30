## D1: Where does the single settlement live?

**Choice:** Keep settlement in `EmotionRegulationTickParticipant`, publish `SettledSituation` as a tick artifact
**Alternatives:**
- Extract to new `CapsSettlementParticipant` — cleaner separation but adds class, wiring, and extraction cost with no behavioral difference
- Move into `AppraisalTickParticipant` — conflates appraisal (SEC dimensions) with CAPS settlement (network response), makes an already large class larger
**Rationale:** The settlement already lives here, the code already documents it as "settled once per fresh appraisal whether or not regulation then acts" (line 387-389). The `SettledSituation` record and per-agent storage already exist. Minimal change, no new classes.
**Trade-offs:** "Regulation" owns something conceptually pre-regulation. The naming is imprecise but accurate to the current code.
**Sources:** `EmotionRegulationTickParticipant.java:177-192` (settleSituation), `CognitionCore.java:1556-1572` (AppraisalAccessor wiring)
**Exploration:** quick
**Status:** captured

## D2: AgentCapsState caching in the engine

**Choice:** Per-agent in-memory cache in `SqliteCapsEngine`, invalidated on `saveState`/`updateAndSave`
**Alternatives:**
- Cache at `CognitionCore` level, pass state down — more invasive API changes, only benefits tick pipeline, other callers (consolidation, reconciliation) still hit SQLite every time
**Rationale:** Cache belongs in the engine implementation — benefits all callers, invalidation is trivial (one write path: `saveState`/`updateAndSave`), eliminates reads from `updateAndSave`'s retry loop too. Memory overhead negligible (one `AgentCapsState` per active agent).
**Trade-offs:** Cache invisible to consumers — if someone relies on loadState returning a fresh read for external reasons (another process writing to the same SQLite DB), they'd get stale data. Not a real concern: single-process architecture.
**Sources:** `SqliteCapsEngine.loadState()` (no cache), `CapsEngine.updateAndSave()` (generation compare-and-set)
**Exploration:** quick
**Status:** captured

## D3: How does CopingMicroLoop consume the settlement?

**Choice:** Pass `List<CapsAttractor>` to `CopingMicroLoop.execute()`, replacing `Map<String, Double> capsInputActivations`
**Alternatives:**
- Pass `@Nullable CopingStrategy` already resolved — simpler coping API but moves coping-domain logic (threshold, dominance, enum mapping) into regulation participant where it doesn't belong
**Rationale:** Coping should own its attractor-to-strategy mapping. `resolveCapsAttractor` becomes a pure filter over passed-in attractors — no `loadState`, no `settle`, no knowledge of CAPS inputs or engine. `tickCopingPath` reads `settledSituation.attractors()` and passes them through.
**Trade-offs:** None significant. Coping-specific logic stays in `CopingMicroLoop`.
**Depends on:** D1 (settlement lives in regulation participant)
**Sources:** `CopingMicroLoop.java:86-96` (execute API), `CopingMicroLoop.java:144-170` (resolveCapsAttractor)
**Exploration:** quick
**Status:** captured

## D4: Journaling CapsSettled

**Choice:** Journal from `CognitionCore` alongside `AppraisalRecorded` and `RegulationDecided`, reading `regulationParticipant.settledSituation()`
**Alternatives:**
- Journal from `settleSituation()` inside the participant — breaks existing pattern: `RegulationDecided` and `AppraisalRecorded` are both journaled from `CognitionCore`, not from their participants
**Rationale:** Consistent with the existing journaling pattern in `CognitionCore` lines 510-520. One journal entry per fresh appraisal. `CognitiveEntry.CapsSettled` and `CapsSettlingResult` types already exist (zero references currently).
**Trade-offs:** None. Wires up unused types at their natural site, following established convention.
**Depends on:** D1 (settlement lives in regulation participant)
**Sources:** `CognitionCore.java:510-520` (journaling pattern), `CognitiveEntry.java:72-74` (CapsSettled record), `CapsSettlingResult.java:5-6` (result record)
**Exploration:** quick
**Status:** captured
