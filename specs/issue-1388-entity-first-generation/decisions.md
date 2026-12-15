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

## D4: Inventory relationship to BioML — separate upstream input

**Choice:** Deferred — to be decided when designing the format.

**Status:** open
