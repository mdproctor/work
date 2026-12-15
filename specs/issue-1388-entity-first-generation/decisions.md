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

## D5: BioML psychological vocabulary — layered (human-readable + computed overlay)

**Choice:** Layered approach. LLM generates human-readable psychological annotations (felt, pattern, mechanism). The compiler adds a pipeline-native `computed` overlay (SEC dimensions, OCC emotions, CAPS input nodes). Both coexist in the same psych block. The human-readable layer is documentation and fallback; the computed overlay is what the pipeline reads.

**Depends on:** D4 (restoration fidelity requirement), D3 (evidence weight continuum)

**Alternatives:**
- Pipeline-native only — deterministic but LLMs can't generate it accurately without knowing the CAPS topology; hard to review ("is conduciveness: 0.7 right for this relationship?")
- Human-readable only — natural for LLMs, easy to review, but compiling it needs interpretation (an LLM or mapping layer), reintroducing the lossy step BioML exists to eliminate

**Rationale:** Plays to each system's strengths. LLMs are good at psychological description ("respected, safe, secure-attachment"). The compiler/pipeline is good at mapping to formal vocabulary. The layered approach maps directly to the D3 continuum: declared (human-readable only, no computed block) → partially computed (overlay added by compiler) → fully computed (overlay from lived experience). The human-readable layer stays as documentation forever — you can review what the annotation means even when the pipeline reads the computed values.

**Trade-offs:** Two representations of the same psychological content. Potential drift between human-readable and computed layers after many enrichment cycles. The human-readable layer may become stale if only the computed overlay is updated — but it remains useful as the original intent/documentation.

**Sources:** #1391 issue (proposed human-readable psych annotations), LlmAppraisalStrategy (SEC dimensions), EmotionMapper (OCC emotions), CapsSettler (CAPS input nodes), DispositionWeightMapper (disposition → weights)

**Exploration:** quick

**Status:** captured

## D6: Format syntax — custom indentation-based DSL

**Choice:** Custom indentation-based DSL with `@` block markers. No curly braces — indentation provides scoping, `@` markers delineate block types. Compact, purpose-built for LLM generation and consumption.

**Alternatives:**
- JSON — parsing free but verbose (quoted keys, commas), token-heavy, hard to review
- YAML — parsing free, less verbose, but generic (doesn't enforce BioML structure) and whitespace-sensitive in ways LLMs sometimes get wrong
- Custom brace-based DSL — braces are redundant when `@` markers already delineate blocks

**Rationale:** BioML is designed for LLM consumption and generation. The `@` markers provide strong enough structural signals that indentation errors are recoverable. Nesting is shallow (entity → period → psych → computed = 4 levels max). The format can be parsed with a straightforward block-scoped parser — simpler than the existing chain manifest parser in corpus.

**Trade-offs:** Requires a custom parser. But the parser is bounded in complexity — block-scoped with simple key-value internals. LLMs handle the format reliably at this nesting depth.

**Sources:** #1391 issue (proposed `@entity` syntax), existing custom parsers in codebase (MindMapExtractor, ChainManifest JSON parser)

**Exploration:** quick

**Status:** captured

## D7: Document structure — events as top-level blocks with participants

**Choice:** Two primary top-level block types: `@entity` (who they are — schema, personality, standing psych patterns) and `@event` (what happened — participants, their perspectives, outcomes). Events are the natural multi-entity organizing structure. `@period` provides hierarchical temporal nesting. Events contain `@participant` blocks with per-entity psych annotations.

**Depends on:** D6 (syntax)

**Alternatives:**
- Entity-centric only (events nested inside entities) — forces duplication when an event involves multiple people, potential inconsistency
- Event-centric only (no separate entity blocks) — loses the standing patterns and personality that persist across events

**Rationale:** Events are naturally multi-entity — the slavery argument involves both Darwin and FitzRoy. Nesting events under one entity forces duplicating the event under every participant. Top-level events described once with per-participant perspectives is cleaner. Entity blocks still needed for standing patterns, personality, and relationships that aren't event-specific. `@period` nesting provides temporal hierarchy (voyage → SA period → Bahia stop → slavery argument).

**Trade-offs:** Two organizing structures to maintain. The relationship between entity-level patterns and event-level responses needs an explicit linking mechanism (`grounds:` on events, `relates:` for cross-cutting references).

**Sources:** Prose biography structure (chronological with multi-person events), GenerationPipeline.java (experience memories per passage)

**Exploration:** quick

**Status:** captured

## D8: Multi-resolution memory hierarchy with linked prose supplements

**Choice:** BioML supports multiple resolution levels corresponding to the Psyche consolidation hierarchy. Core BioML is structured (entity schemas, event descriptions, psych annotations). Optional supplemental expansions are linked prose — factual accounts of what happened, loaded on demand when the cognitive system needs depth for deeper appraisal.

**Depends on:** D7 (event structure)

**Alternatives:**
- Single resolution (all detail inline) — bloats the core document, most detail is never needed for routine appraisal
- Structured detail blocks — over-engineers the expansion; detail is consumed as text by LLM appraisal, not compiled, so structure adds no value
- Detail generated on demand from source references — token-efficient but requires the source material to be available and the LLM to reconstruct accurately

**Rationale:** Maps directly to Psyche's existing consolidation architecture: nothing is ever forgotten, information consolidates into increasingly compressed levels. BioML preserves all levels while the connectome operates at its current working level. The supplement is prose because that's what it naturally is — a factual narrative consumed as text, not parsed structurally. The structured annotations in the core event already capture the psychological significance; the prose adds the substance behind them.

| Psyche level | BioML equivalent |
|---|---|
| Behavioral attractor | Entity-level `psych` pattern |
| Community summary | Period-level description |
| Graduated cognitive node | Event `description` |
| Raw experience memory | Linked prose supplement |
| Source material | `source:` references |

**Trade-offs:** Supplemental files add storage. Linked content can become orphaned. The boundary between "enough in the description" and "needs a supplement" is a judgment call.

**Sources:** Consolidation pipeline (CommunitySummaryPhase, ExperienceConsolidationPhase, memory hygiene), Psyche memory hierarchy, existing prose biography (biographies/darwin/beagle-sa-guided.md)

**Exploration:** deep-analysis

**Status:** captured

## D9: Generation strategy — paired BioML + prose from inventory, cross-validated

**Choice:** Generate BioML and prose supplements independently from the same inventory/sources. Cross-validate the pair — BioML claims without prose grounding are hallucination flags, prose events without BioML entries are coverage gaps. The pairing provides a richer validation surface than either representation alone.

**Depends on:** D7 (event structure), D8 (multi-resolution hierarchy)

**Alternatives:**
- BioML first, prose from BioML — risks hallucinating prose details to flesh out structured claims
- Prose first, BioML extracted — closer to old pipeline, re-introduces interpretation step
- BioML only, no prose — loses the expansion material and the validation pair

**Rationale:** The hallucination problem from #1388 experiments (96.5% coverage but no accuracy protection) is addressed by cross-validation rather than generation order. Independent generation from the same sources means disagreements between BioML and prose are quality signals. Consistent hallucination (both wrong the same way) is handled by the confidence/provenance system (STATED vs SPECULATED) and the import loop's quality inspection phases.

**Trade-offs:** Two independent generations per period/event — higher LLM cost. Cross-validation needs a validator (could be LLM-based or rule-based). The pair doesn't eliminate hallucination — it increases detection surface.

**Sources:** #1388 experiments (hallucination risk in guided prose), QualityInspectionPhase, QualityRemediationPhase, biographies/darwin/beagle-sa-guided.md (baseline prose)

**Exploration:** deep-analysis

**Status:** captured
