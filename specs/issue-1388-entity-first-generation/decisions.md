# BioML Design Decisions

## D1: BioML lifecycle — persistent source of truth with stream updates

**Choice:** BioML is a persistent, append-mostly document that serves as the character's life record. It starts as authored biography, grows through the import loop, and optionally receives stream updates and selective connectome enrichment as the agent lives. Separate from the connectome snapshot.

**Alternatives:**
- Transient pipeline stage — simpler but no reviewable intermediate, no diffing, no forkability
- Isomorphic with connectome — broke down under adversarial challenge: BioML wants completeness, the cognitive model wants forgetting; a full dump captures degraded state and conflates the life record with current mind state

**Rationale:** The cognitive model is deliberately lossy (merge detection, memory hygiene, confidence decay, habituation). A lived agent's mind is shaped by what it has forgotten. BioML and the connectome serve different purposes: BioML is the life story (what happened), the connectome is the current mind (what's held now). They must be separate documents with different lifecycles.

**Trade-offs:** Two representations to maintain. Stream updates add pipeline complexity. The round-trip gap (recompile from BioML vs lived connectome) never fully closes — but selective enrichment narrows it over successive save cycles.

**Sources:** #1391 issue, existing AgentSnapshot for connectome save/restore, GenerationPipeline.java (current extraction path), cognitive model consolidation phases (MergeDetectionPhase, CommunitySummaryPhase, memory hygiene)

**Exploration:** deep-analysis

**Status:** captured

## D2: BioML–Connectome relationship — source code to compiled form with enrichment feedback

**Choice:** BioML compiles to the connectome (deterministic). The connectome is the runtime form the cognitive pipeline operates on. Optionally, during connectome save, significant events and useful computed data stream back to enrich BioML. Enriched BioML produces higher-fidelity recompilations — the round-trip gap narrows over successive save cycles.

**Depends on:** D1 (lifecycle separation)

**Alternatives:**
- One-way compilation only (BioML → connectome, no feedback) — simpler but BioML stagnates after initial authoring
- Full connectome dump to BioML — broke under adversarial challenge: captures degraded state, would undo deliberate forgetting on recompile

**Rationale:** Selective enrichment gives the best of both: BioML stays the complete record, gains useful computed data (CAPS attractors, trust values, graduated propositions, evidence weight), but doesn't try to capture runtime plumbing (access frequency, merge internals, scheduling state). Each enrichment cycle makes BioML a better seed for recompilation.

**Trade-offs:** Host must decide what to stream back. More enrichment = better recompilation fidelity but larger BioML. Less enrichment = leaner but wider round-trip gap.

**Sources:** CAPS learning (precision-weighted, Pearce-Hall), trust formation (wariness, betrayal recovery), ExperienceConsolidationPhase (graduation), BehavioralSynthesisPhase (attractors)

**Exploration:** deep-analysis

**Status:** captured

## D3: Evidence weight — continuum from declared to computed

**Choice:** BioML entries carry evidence weight metadata on a continuum: declared (heuristic from confidence + source count for biographical entries), partially computed (after import loop gestation cycles), fully computed (from lived experience with real CAPS precision). The connectome treats all three the same — the provenance layer records which kind it is.

**Depends on:** D2 (enrichment feedback)

**Alternatives:**
- Binary declared/computed only — loses the import loop's partial computation, which is the most common case
- No evidence weight — simpler but loses path-dependence information, recompiled agents have wrong dynamics (freshly compiled weights change too easily)

**Rationale:** Path dependence matters: a slowly-learned CAPS connection resists change differently than a freshly-compiled one. Evidence weight preserves this on recompile. The continuum reflects reality — biographical entries start declared, gain partial computation through gestation, and can reach full computation through lived experience.

**Trade-offs:** Adds a metadata dimension to every entry. Declared evidence weight is a heuristic, not a measurement — it approximates but can't perfectly match what lived experience would produce.

**Sources:** CapsWeightUpdater (precision-weighted delta rule, Pearce-Hall associability), contributor-guide §CAPS Learning

**Exploration:** deep-analysis

**Status:** captured

## D4: Connectome snapshot is optional — BioML sufficient for behavioral restoration

**Choice:** BioML with calibrated annotations is sufficient to restore a behaviorally equivalent agent without a connectome snapshot. The connectome is ephemeral — compiled from BioML when needed. Three restoration tiers exist:

1. **BioML alone** — good enough for most practical use (fork, transfer, restart). Gestation converges the compiled connectome from BioML's annotations.
2. **BioML + calibrated annotations** — experimentally tuned to minimize behavioral divergence from the lived connectome. The sweet spot for production use.
3. **Full connectome snapshot (AgentSnapshot)** — exact numerical replay for scientific reproducibility. Optional, not required for normal operation.

**Depends on:** D2 (enrichment feedback), D3 (evidence weight continuum)

**Alternatives:**
- Connectome snapshot required for restoration — simpler conceptually but makes BioML secondary; loses the "one portable format" benefit
- BioML replaces connectome snapshot entirely — too aggressive; exact replay has legitimate scientific uses

**Rationale:** CAPS weights are reproducible from BioML annotations if the annotations use the pipeline's own vocabulary (SEC dimensions, OCC emotions, CAPS input nodes). The key insight: biographical seeding already initializes CAPS from declarative descriptions — lived experience captured through stream updates produces the same kind of annotations, just more precise. The sequence of interactions doesn't matter; the outcome + evidence weight is enough.

**Trade-offs:** "Good enough" is not "exact." The recompiled connectome will diverge numerically from the lived one. The research question is how much annotation precision buys how much behavioral fidelity — a calibration loop that teaches us what BioML needs to capture.

**Sources:** DispositionWeightMapper (CAPS initialization from disposition), biographical seeding (already declarative → CAPS), EmotionReinforcementMapper (teaching from emotions), SituationClassifier (situation → CAPS input)

**Exploration:** deep-analysis

**Status:** captured

## D5: BioML psychological vocabulary — pipeline-native vs human-readable

**Choice:** Deferred — to be decided during format design. The core tension: using the pipeline's own vocabulary (SEC dimensions, OCC emotions, CAPS input nodes) makes compilation deterministic but verbose. Using human-readable annotations (felt, pattern, mechanism) is compact but requires LLM interpretation — reintroducing the lossy step BioML exists to eliminate.

**Depends on:** D4 (restoration fidelity requirement)

**Status:** open
