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
