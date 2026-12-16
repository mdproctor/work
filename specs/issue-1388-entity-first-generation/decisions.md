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
2. **BioML + calibrated annotations** — experimentally tuned to minimize behavioral divergence from the lived connectome. The sweet spot for production use. Calibrated annotations are the structural psych annotations produced by Cycle 3 of the import loop (see D16). The calibration research loop — measuring divergence between recompiled and lived connectomes, then adjusting what Cycle 3 captures — teaches which annotations are load-bearing for behavior.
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

## D10: Exhaustive generation — capture everything, rank downstream

**Choice:** BioML generation is exhaustive. The LLM captures every event, goal, belief, fear, reflection, and relationship it can derive — no artificial limits, no curation at generation time. Downstream processing (restructuring pass, gestation cycles) handles relevance ranking and impact categorization.

**Note:** 'Exhaustive' here means content breadth — the full set of events, goals, beliefs, fears, reflections, and relationships derivable from the source material. It does not mean annotation depth. Seed BioML has prose bodies but no psych annotation fields (`felt:`, `mechanism:`, `trigger:`); those are added in Cycle 3 (see D14, D16). The **inventory** referenced throughout D10–D16 is the entity completeness checklist from upstream processing (#1388) — a structured manifest of entities, events, and known relationships for the character, independent of this generation run.

**Depends on:** D9 (generation strategy)

**Alternatives:**
- Quality targets (aim for N events, M goals) — artificially constrains the LLM, losing content it already knows
- Short generation then extraction passes — false economy; multiple LLM passes to recover what wasn't said costs more tokens and loses information

**Rationale:** Short generation is a false economy. The prose biography was 961 words for the Beagle period, covering 8/18 key topics. BioML at 7,659 words covered 18/18. Restricting generation then running multiple extraction passes to compensate is more expensive and lossier than spending tokens upfront on exhaustive structured generation. If content runs long, let it finish — a post-generation restructuring pass handles splitting and relevance, seeing the complete output.

**Trade-offs:** Larger BioML documents. Needs a restructuring pass. But the restructuring pass sees the complete output and makes better decisions than mid-generation self-editing.

**Sources:** BioML spike session — comparison of 961-word biography vs 7,659-word BioML for Beagle SA period

**Exploration:** spike-validated

**Status:** captured

## D11: Layered anchored consolidation — content is permanent, understanding is layered

**Choice:** BioML uses layered content with anchored consolidation. Each gestation cycle adds a layer. Consolidation (merge, summarize, supersede) doesn't delete original content — it pushes content down, reducing visibility at higher levels. Consolidated summaries anchor back to the granular content they replaced.

**Depends on:** D1 (lifecycle), D2 (enrichment feedback)

**Alternatives:**
- Pure append-only layers — breaks when consolidation merges content across layers
- Mutable layers — loses provenance, can't trace a belief back to its origin
- Flat consolidation (delete and replace) — loses granular content permanently

**Rationale:** Consolidation is zoom levels, not deletion. Retrieval hits the top layer by default (consolidated view). Depth queries follow anchors down to original content from the seed. Aligns with existing supersession in MindMapStore and CaseMemoryStore. Layers give supersession natural structure: layer N supersedes content from layers 0..N-1.

**Layer representation in BioML format:** Each block carries an optional `layer: N` field (integer; seed = 0, Nth gestation cycle = N). Consolidated blocks that replace earlier content carry `supersedes: [block-id, ...]` naming the blocks they replace — this is the anchor syntax that makes "consolidated summaries anchor back to the granular content they replaced" concrete in the DSL. These fields must be defined in the companion design doc and produced by the consolidation pipeline step.

**Trade-offs:** Storage grows with each layer. Anchor maintenance adds complexity. But deletion loses information permanently, and BioML exists to be the complete record.

**Sources:** MindMapStore.supersede(), CaseMemoryStore.supersede(), consolidation pipeline, pipeline cycle (#1370)

**Exploration:** design-discussion

**Status:** captured

## D12: Pipeline shape — seed then gestation/generation cycles

**Choice:** Two distinct phases. The **seed** is pure generation from raw material (inventory, chat log, literature) — a one-shot producing the initial BioML. **Cycles** are gestation/generation passes: compile BioML → connectome, generate from the compiled graph, stream results back to BioML as a new layer. What each cycle does depends on its type (see D16): discovery cycles (1-2) find themes and patterns; the annotation cycle (3) adds psych markup; the computation cycle (4) does mathematical settling (CAPS, PAD, trust). Not every cycle computes CAPS — the pipeline builds toward computation progressively, with Cycle 4 as the sole computation step.

**Depends on:** D10 (exhaustive generation), D11 (layered consolidation)

**Alternatives:**
- Single generation pass with no iteration — misses patterns that only emerge from the compiled graph
- Generation and gestation as separate concerns — artificial; gestation IS generation at a higher abstraction level

**Rationale:** Each cycle generates from richer input than the last. The seed works from raw knowledge. Cycle 1 sees the graph and finds contradictions, trajectories, gaps. Cycle 2 sees the patterns cycle 1 found. Gestation produces content (new BioML layers) across cycles 1-3, and computation (connectome runtime values) in Cycle 4 — the lifecycle split determines where each goes.

**Trade-offs:** Multiple cycles = higher cost. Convergence detection needed. The boundary between content (→ BioML) and computation (→ connectome state) is a judgment call per gestation phase.

**Sources:** Pipeline cycle (#1370), gestation pipeline phases, BioML spike session

**Exploration:** design-discussion

**Status:** captured

## D13: Generation scoping — overlapping threads, mechanical detection, LLM merge, clean BioML

**Choice:** Seed generation uses overlapping scopes (like a Gantt chart — concurrent threads across time, not sequential periods). Each scope is an independent LLM call with the full inventory as context. No cumulative output fed between calls (doesn't scale with LLMs — eats context window, degrades quality). Duplicates from overlapping scopes are detected mechanically, reviewed and merged by LLM, and resolved in the BioML itself before compilation.

**Depends on:** D10 (exhaustive generation), D11 (layered consolidation)

**Alternatives:**
- Non-overlapping periods — creates gaps at boundaries; cross-boundary content (coral reef theory spanning voyage → return → publication) gets dropped
- Each pass sees previous output — doesn't scale; cumulative context from previous passes dominates the window, leaving less room for generation; LLMs don't reliably avoid repeating content they see in context
- Merge in connectome instead of BioML — creates ambiguous anchoring; merged connectome node points to which BioML version?

**Rationale:** Life content is naturally interleaved (Gantt chart model). A relationship spans decades. A theory develops across continents. A psychological pattern recurs throughout. Forcing this into non-overlapping time slices creates artificial gaps. Overlapping scopes accept the interleaved nature and handle the resulting duplicates:

1. **Phase identification** — LLM identifies natural threads/scopes from inventory, with time ranges that overlap freely
2. **Per-scope generation** — exhaustive content coverage (all events, goals, relationships the inventory supports for this scope, in labelled prose-body form per D14). Full inventory as context. Independent calls, no cross-scope context feeding.
3. **Restructure in BioML** — detect duplicates mechanically (timeline + entity overlap + text similarity from structured fields), LLM reviews and merges candidates, originals superseded (not deleted), producing clean BioML
4. **Compile** — deterministic, every connectome node anchors to exactly one canonical BioML block
5. **Prose supplement generation** — a separate pass after the merge step, one supplement per canonical event. Not generated per scope. See D9.

Detection is mechanical (structured BioML makes this easy — dates, entity IDs, event IDs). Merge needs LLM judgment (is this the same event or distinct? what's unique in each?). The LLM is shown both versions explicitly, asked to preserve everything unique, not smooth into a rewrite. Originals stay superseded underneath — merge is verifiable.

**Trade-offs:** Some redundant generation tokens from overlapping scopes. But gaps (from non-overlapping boundaries) are worse than duplicates (which merge detection already handles). Clean BioML before compilation keeps anchoring unambiguous.

**Sources:** MergeDetectionPhase (alias-aware matching), BioML spike session discussions, Gantt chart model

**Exploration:** design-discussion

**Status:** captured

## D14: Lightweight structural seed — labelled entity-tagged prose, not full DSL

**Choice:** The seed BioML is structured headers with prose bodies, not a full structured DSL with psych fields. Block type labels (`@event`, `@period`, `@goal`, `@belief`, `@relationship`), entity references, time anchoring (`when:`, date ranges), and cross-references (`relates:`) provide navigation. The body is prose — rich, flowing, the LLM writing at its best. No `felt:`, `mechanism:`, `trigger:` fields at seed time.

**Depends on:** D10 (exhaustive generation), D13 (overlapping scopes)

**Alternatives:**
- Full structured DSL at seed time (what the spike built) — forces constrained generation, loses content quality to format compliance. Format deviations compound at scale. Novel DSL the LLM never saw in training.
- Pure prose with no structure — rich content but no navigation, no entity linking, no timeline.

**Rationale:** LLMs generate their richest content in prose. Structured fields become formulaic templates by block 30+. Lightweight structure gives navigation (what type, when, who, how it connects) while keeping the LLM in its natural generation mode. Structural depth (psych annotations, CAPS mappings) added by **Cycle 3** (see D16) — focused LLM passes that read the full prose in context, annotating what's already there rather than extracting. The seed never has psych fields; Cycle 3 adds them. This is annotation, not extraction — the gestation LLM has the full prose in context, so reconnecting and annotating is not lossy.

**Note on D5 relationship:** D5 describes a compiler-time LLM fallback that generates the computed overlay when no psych annotations exist at compile time. This fallback handles legacy or partial BioML; Cycle 3 is the primary annotation path for new generation. The two are not the same: Cycle 3 runs before compilation and writes psych fields to BioML; D5's compiler fallback runs during compilation as a last resort if Cycle 3 was skipped.

**Sources:** BioML spike — parser hardened 3 times for format deviations; prose biography had deeper insight per word than structured BioML; McAdams (episodes are naturally narrative)

**Exploration:** first-principles analysis

**Status:** captured

## D15: Themes as emergent — discovered in gestation, not generated in seed

**Choice:** Cross-cutting narrative elements (themes, muses, tensions, wounds, drives) emerge in cycles 1-2 when the LLM reads all events together and discovers patterns. The seed generates episodes. Gestation discovers what connects them.

**Depends on:** D12 (seed then cycles), D14 (lightweight seed)

**Alternatives:**
- Generate themes alongside events in one pass — asks the LLM to simultaneously write the story and understand it (different cognitive operations)
- Predefined theme taxonomy — constrains discovery to expected patterns

**Rationale:** McAdams' life story model: thematic lines are discovered retrospectively, not stated alongside episodes. Habermas & Bluck (2000): thematic coherence is what makes a life story feel like it belongs to one person — discovered by looking across events, not by writing it alongside them.

**Sources:** McAdams (1985) — nuclear episodes, thematic lines; Habermas & Bluck (2000) — four types of global coherence; Bruner (1987) — life as narrative

**Exploration:** literature-grounded

**Status:** captured

## D16: Cycle architecture — progressive resolution with bounded feedback

**Choice:** Four cycle types progressing from concrete to abstract to structured to computed:

| Cycle | Does | Output |
|-------|------|--------|
| Seed | What happened | Labelled entity-tagged prose |
| 1-2 loop | What it means | Themes, wounds, drives (loop 2-4× until settled) |
| 3 | How it works psychologically | Structural annotations — 2 passes: event-level then theme-level |
| 4 | How the mind operates | CAPS computation, connectome (mathematical settling) |

**Convergence criterion (cycles 1-2):** 'Settled' means no new themes, wounds, drives, or cross-event connections were discovered in this pass that were not present in the prior pass. The minimum of 2 passes ensures at least one cross-pass opportunity — Cycle 2 can discover patterns across the patterns Cycle 1 found. The maximum of 4 caps cost: discovery yields diminish steeply after round 2; rounds 3-4 are refinements, not novel discoveries.

**Cycle 3 as calibrated annotations:** Cycle 3's structural annotations are D4's 'calibrated annotations'. The calibration research loop — measuring divergence between recompiled and lived connectomes — teaches what Cycle 3 must annotate to minimize that divergence. The annotation passes (event-level, then theme-level) are the mechanism; the calibration loop is the ongoing tuning that determines what those passes should focus on.

**Theme-level annotation format:** Cycle 3's theme-level annotation pass requires a `@theme` block with a `psych` sub-block in the BioML format. This block type is not yet defined in the companion design doc and must be specified before Cycle 3's second pass can be implemented. A GitHub issue must be filed to track this format gap.

**Surgical feedback mechanism:** When Cycle 3 flags a content gap, the feedback triggers a targeted scope-limited re-run of cycles 1-2 against the affected content — not a full pipeline restart. The result is a new BioML layer (D11) on affected blocks, following the `layer: N` / `supersedes: [...]` structure. When Cycle 4 finds an implausible CAPS profile, it traces the anchor chain (D11 `supersedes` links) to the specific BioML block producing the implausible input, then issues a targeted annotation correction — a new layer on that block which Cycle 3 re-annotates for the affected events and Cycle 4 recomputes locally. The pipeline never re-runs in full because the layer model (D11) localizes the fix to the affected anchor chain.

The cycle architecture naturally produces the multi-resolution content hierarchy (D8): seed = full detail, themes = abstraction, annotations = metadata, CAPS = computational. Each layer anchors to the one below.

**Depends on:** D11 (layered consolidation), D14 (lightweight seed), D15 (emergent themes)

**Alternatives:**
- Single generation pass — misses emergent patterns
- Unbounded full-pipeline loop — expensive, diminishing returns
- Each cycle feeds full output to next — doesn't scale with LLMs (cumulative context eats window)

**Rationale:** Each cycle is a natural LLM task at increasing abstraction. Discovery (1-2) loops because patterns emerge from patterns. Annotation (3) is bounded. Computation (4) is mathematical. Maps to McAdams' three personality levels and Habermas & Bluck's four coherences.

**Sources:** McAdams three levels (actor/agent/author); Habermas & Bluck four coherences; pipeline cycle (#1370); CAPS (precision-weighted delta, Pearce-Hall)

**Exploration:** first-principles analysis

**Status:** captured
