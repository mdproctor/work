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

**Stream-back content and merge rule:** The D2 enrichment mechanism fires during connectome save (not during the import loop). When cycle 4's CAPS settling produces behavioral attractor values that characterize the agent's standing dispositions, those values stream back to BioML as `computed` overlay updates on entity-level `psych` blocks (annotation enrichment per D11 — no supersession). The write target is: entity `psych` block → `computed` sub-block. If cycle 3 previously wrote a partially-computed overlay for that psych block, the D2 stream-back overwrites it with the lived-experience values; the evidence-weight field updates from `partially-computed` to `fully-computed` (D3 continuum). No merge ambiguity arises because the evidence-weight order is total: fully-computed > partially-computed > declared — later in the evidence continuum always takes precedence. The pipeline-status header (D6/D11) does not add a D2-stream-back field — D2 enrichment is an ongoing lifecycle event across successive save cycles, not a one-time pipeline phase.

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

**Sources:** CapsWeightUpdater (precision-weighted delta rule, Pearce-Hall), contributor-guide §CAPS Learning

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

**Tier detectability:** The restoration tier is deterministic from the `@pipeline-status` header (D6/D11) — consumers read the header, not the content. A document with `cycle-3: complete` is in the "BioML + calibrated annotations" tier. A document without `cycle-3` in the header is in the "BioML alone" tier. A document with no `@pipeline-status` block at all should be treated as "BioML alone" regardless of content — content inspection (looking for `computed` sub-blocks) is not the detection mechanism because hand-authored BioML may contain `computed` blocks that weren't pipeline-generated.

**Calibrated annotations** in this document refers to the `computed` overlay sub-blocks written by cycle 3 of the import loop (D5, D16) — specifically the SEC dimensions, OCC emotions, and CAPS input node mappings written as `computed` sub-blocks inside `psych` blocks. Not manually tuned CAPS weights or any other external annotation mechanism.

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

**Overlay ownership:** Cycle 3 of the import loop is the component that produces the computed overlay. Cycle 3's two annotation passes (event-level, then theme-level) write `computed` blocks onto psych annotations in BioML. The compiler reads an already-present computed overlay without LLM invocation. The compiler's one-time LLM fallback fires only when compiling BioML authored outside the import loop (e.g., hand-authored or imported from an external tool), where no computed overlay has been written yet. In normal import-loop operation: cycle 3 writes overlay → compiler reads it.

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

**Block types:** Three primary top-level block types: `@entity`, `@event`, and `@theme`. Cognitive entry blocks (`@belief`, `@goal`, `@fear`) are secondary blocks anchored to holders. One metadata block type: `@pipeline-status` (see below).

**Pipeline-status block:** Each BioML document carries a single `@pipeline-status` block at the document root, before all entity/event/theme blocks. This is a metadata block — it is never compiled to a connectome node, never superseded, and never counted in block statistics. The pipeline orchestrator is the exclusive writer; no other component modifies this block.

```
@pipeline-status
  seed: complete
  seed-restructure: complete
  cycles-1-2: complete | iterations: 3
  cycle-3: complete
  cycle-4: complete
```

Fields:
- `seed:` — `complete` or `partial` (interrupted generation)
- `seed-restructure:` — `complete`, `pending`, or absent (not yet run)
- `cycles-1-2:` — `complete | iterations: N`, `pending`, or absent
- `cycle-3:` — `complete`, `pending`, or absent
- `cycle-4:` — `complete`, `pending`, or absent

Restoration tier (D4) is determined from this header — not from content inspection.

**Theme block syntax:** Themes are cross-cutting narrative elements (wounds, drives, tensions, muses) discovered in cycles 1-2. They are written as `@theme` blocks:

```
@theme conflict-avoidance
  type: wound
  description:
    Darwin's near-confrontation at Bahia triggered lifelong aversion
    to public conflict. Despite deep conviction, he suppressed
    disagreement systematically, deferring to avoid rupture.
  manifests-in: [slavery-argument, grey-reconciliation, lyell-disagreement-deferred]
  relates: vulnerability-to-fitzroy, sedgwick-rejection-fear
  evidence-weight: declared
```

**Theme fields:**
- `type:` — `wound`, `drive`, `tension`, or `muse`
- `description:` — prose account of the theme and its pattern
- `manifests-in:` — list of event IDs where this theme is instantiated (reference back to `@event` blocks)
- `relates:` — cross-references to other themes or entities
- `evidence-weight:` — declared / partially-computed / fully-computed

**Anchor syntax:** Layered consolidation (D11) uses two anchor fields to track supersession between blocks:

- `superseded-by: <block-id>` — on the original block: marks it as replaced by the canonical merged version
- `replaces: [block-id-1, block-id-2]` — on the canonical merged block: lists all originals it absorbed

```
@event slavery-argument-canonical
  replaces: [slavery-argument-scope1, slavery-argument-scope2]
  when: 1833
  ...

@event slavery-argument-scope1
  superseded-by: slavery-argument-canonical
  ...
```

The parser treats blocks with `superseded-by:` as lower-layer content; they are excluded from top-layer reads but accessible via depth queries. Compilation skips superseded blocks — only canonical blocks compile to connectome nodes.

**Trade-offs:** Requires a custom parser. But the parser is bounded in complexity — block-scoped with simple key-value internals. LLMs handle the format reliably at this nesting depth.

**Sources:** #1391 issue (proposed `@entity` syntax), existing custom parsers in codebase (MindMapExtractor, ChainManifest JSON parser)

**Exploration:** quick

**Status:** captured

## D7: Document structure — events as top-level blocks with participants

**Choice:** Three primary top-level block types: `@entity` (who they are — schema, personality, standing psych patterns), `@event` (what happened — participants, their perspectives, outcomes), and `@theme` (what connects events — cross-cutting narrative patterns discovered in cycles 1-2). Events are the natural multi-entity organizing structure. `@period` provides hierarchical temporal nesting. Events contain `@participant` blocks with per-entity psych annotations. Themes reference the events that instantiate them via `manifests-in:`.

**Depends on:** D6 (syntax)

**Alternatives:**
- Entity-centric only (events nested inside entities) — forces duplication when an event involves multiple people, potential inconsistency
- Event-centric only (no separate entity blocks) — loses the standing patterns and personality that persist across events
- Themes nested inside entities or events — themes are cross-cutting by definition; nesting under any single entity or event forces duplication and misrepresents their nature

**Rationale:** Events are naturally multi-entity — the slavery argument involves both Darwin and FitzRoy. Nesting events under one entity forces duplicating the event under every participant. Top-level events described once with per-participant perspectives is cleaner. Entity blocks still needed for standing patterns, personality, and relationships that aren't event-specific. `@period` nesting provides temporal hierarchy (voyage → SA period → Bahia stop → slavery argument). Themes are cross-cutting by definition — they reference multiple events across multiple periods and entities. Making them top-level (not nested in entities or events) is the only structure that avoids duplication and captures their cross-cutting nature.

**Trade-offs:** Three organizing structures to maintain. The relationship between entity-level patterns and event-level responses needs an explicit linking mechanism (`grounds:` on events, `relates:` for cross-cutting references). Theme structure must be defined before cycle 1-2 output can be represented.

**Sources:** Prose biography structure (chronological with multi-person events), GenerationPipeline.java (experience memories per passage), McAdams (1985) — thematic lines as cross-cutting narrative elements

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

**Choice:** BioML generation is exhaustive. The LLM captures every event, goal, belief, fear, reflection, and relationship it can derive — no artificial limits, no curation at generation time. Downstream processing (the **Seed Restructure phase**, described in D13 and D16) handles deduplication and supersession. The cycle 1-2 gestation loop handles relevance ranking and impact categorization.

**Note — scope of "exhaustive":** "Exhaustive" in D10 means **content breadth** — the LLM captures all events, goals, beliefs, relationships, and reflections it can derive from the inventory. It does NOT mean annotation depth. The seed has no `felt:`, `mechanism:`, or `computed` fields (D14); those are added in Cycle 3 (D16). Exhaustive generation + lightweight structural seed (D14) are complementary: the LLM writes everything it knows, as labelled prose, without being constrained by structured fields.

**Note — inventory:** The **inventory** referenced throughout D10-D16 is the entity completeness checklist produced by the upstream inventory pipeline (#1388). It is an independent input to this generation run — not produced by it. The inventory lists all known entities (people, places, organisations, concepts) with aliases, roles, relationships, and time ranges. It serves as both the generation prompt context and the hallucination check baseline (D16 dangling reference validation).

**Depends on:** D9 (generation strategy)

**Alternatives:**
- Quality targets (aim for N events, M goals) — artificially constrains the LLM, losing content it already knows
- Short generation then extraction passes — false economy; multiple LLM passes to recover what wasn't said costs more tokens and loses information

**Rationale:** Short generation is a false economy. The prose biography was 961 words for the Beagle period, covering 8/18 key topics. BioML at 7,659 words covered 18/18. Restricting generation then running multiple extraction passes to compensate is more expensive and lossier than spending tokens upfront on exhaustive structured generation. If content runs long, let it finish — the Seed Restructure phase handles splitting and relevance, seeing the complete output.

**Truncation detection:** LLM output truncation silently produces incomplete BioML. A complete BioML document has block depth 0 at EOF — all blocks are closed. `BiomlParser.validate()` checks this after parsing: if the parser exits with unclosed blocks (depth > 0 at EOF), the document is truncated and the generation is treated as a failure. Truncation triggers retry with the same prompt, up to 3 attempts with backoff. After 3 failures, `BiomlGenerationException` is thrown. The generator never returns null — an empty LLM response is treated as a truncation failure.

**Trade-offs:** Larger BioML documents. Needs the Seed Restructure phase. But the Seed Restructure phase sees the complete output and makes better decisions than mid-generation self-editing.

**Sources:** BioML spike session — comparison of 961-word biography vs 7,659-word BioML for Beagle SA period

**Exploration:** spike-validated

**Status:** captured

## D11: Layered anchored consolidation — content is permanent, understanding is layered

**Choice:** BioML uses layered content with anchored consolidation. Consolidation (merge, summarize, supersede) doesn't delete original content — it pushes content down, reducing visibility at higher levels. Consolidated summaries anchor back to the granular content they replaced.

Two distinct operations on BioML blocks:

1. **Content supersession** — a new block replaces an existing one (D13 merge step, cycles 1-2 consolidation). The original carries `superseded-by: <block-id>` pointing to its replacement; the replacement carries `replaces: [<block-id>, ...]` listing absorbed originals (see D6 §Anchor syntax). Two distinct records; the original filtered from default queries but retained for provenance. This follows the platform's `MindMapStore.supersede(targetId, supersedingId)` / `CaseMemoryStore.supersede(memoryId, supersedingMemoryId)` model.

2. **Annotation enrichment** — adding `psych` sub-blocks to existing blocks (Cycle 3). No new block version is created, no supersession occurs. The event block's content fields (`description:`, `when:`, `where:`, `source:`) are unchanged; `@participant` sub-blocks gain `psych` sub-sub-blocks. This is additive metadata, not content replacement. The block remains at its original layer.

The title — "content is permanent, understanding is layered" — encodes this distinction. Content (events, descriptions, participants, entities) is governed by the supersession model. Understanding (psych annotations, computed overlays) is enrichment within existing blocks. Cycle 3 adds understanding; it does not supersede content.

**Depends on:** D1 (lifecycle), D2 (enrichment feedback)

**Alternatives:**
- Pure append-only layers — breaks when consolidation merges content across layers
- Mutable layers — loses provenance, can't trace a belief back to its origin
- Flat consolidation (delete and replace) — loses granular content permanently

**Rationale:** Consolidation is zoom levels, not deletion. Retrieval hits the top layer by default (consolidated view). Depth queries follow anchors down to original content from the seed. Aligns with existing supersession in MindMapStore and CaseMemoryStore. Layers give supersession natural structure: layer N supersedes content from layers 0..N-1.

**Block-id addressing scheme:** A block-id is `type:name` — the block type prefix followed by the name token from the `@type name` marker. Examples: `event:slavery-argument`, `entity:sulivan`, `theme:intellectual-courage`, `period:beagle-voyage`. The type prefix is required because names may collide across types (an `@period bahia-arrival` and an `@event bahia-arrival` could both exist). Names must be unique within their type across the entire BioML document — not scoped to their parent block. No separate `id:` field is needed; the name after `@type` IS the block-id's name component. The parser validates within-type uniqueness at parse time and rejects documents with duplicate block-ids.

**Document-level pipeline tracking:** Block-level supersession anchors track content changes within the document. Pipeline progress is tracked separately via the `@pipeline-status` header block (D6) — a document-level metadata field recording which pipeline phases have been applied. These two tracking mechanisms serve different purposes: supersession anchors answer "which content is canonical?" while the pipeline-status header answers "which pipeline phases has this document been through?" The `@pipeline-status` block is excluded from block-id uniqueness validation and from layer/supersession logic.

**BioML anchor syntax:** Anchors are represented in BioML using `superseded-by:` and `replaces:` fields (see D6 for syntax), both referencing block-ids in `type:name` format. The Seed Restructure phase writes these anchors when merging duplicate events from overlapping scopes. Later gestation cycles may also write anchors when consolidating or summarizing. The anchor model maps directly to `MindMapStore.supersede()` semantics — a canonical block carries `replaces:` listing absorbed originals; each original carries `superseded-by:` pointing to its canonical. Retrieval follows anchors downward; compilation uses only canonical (non-superseded) blocks.

**Trade-offs:** Storage grows with each layer. Anchor maintenance adds complexity. But deletion loses information permanently, and BioML exists to be the complete record.

**Sources:** MindMapStore.supersede(), CaseMemoryStore.supersede(), consolidation pipeline, pipeline cycle (#1370)

**Exploration:** design-discussion

**Status:** captured

## D12: Pipeline shape — seed then gestation/generation cycles

**Choice:** Two distinct phases. The **seed** (exhaustive per-scope BioML generation + Seed Restructure phase) produces clean BioML layer 0. **Cycles** are gestation/generation passes that build progressively: compile BioML → connectome, then perform cycle-specific work (see D16). Discovery cycles (1-2) find themes and patterns; the annotation cycle (3) enriches existing blocks with `computed` overlays (D11 annotation enrichment — no supersession); the computation cycle (4) does mathematical settling (CAPS, PAD, trust). Not every cycle computes CAPS or produces new content blocks — the pipeline builds toward computation progressively.

**Depends on:** D10 (exhaustive generation), D11 (layered consolidation)

**Alternatives:**
- Single generation pass with no iteration — misses patterns that only emerge from the compiled graph
- Generation and gestation as separate concerns — artificial; gestation IS generation at a higher abstraction level

**Rationale:** Each cycle operates on richer input than the last. The seed works from raw knowledge. Cycle 1 sees the graph and finds contradictions, trajectories, gaps. Cycle 2 sees the patterns cycle 1 found. Discovery cycles (1-2) produce new content blocks; Cycle 3 enriches existing blocks (annotation enrichment per D11); Cycle 4 produces connectome runtime values. The content-computation boundary rule below determines where each output goes.

**Sequential execution constraint:** Phases within a cycle are strictly sequential. Each discovery cycle (1-2) appends exactly one BioML layer. No concurrent BioML writes within a cycle or across concurrent cycles. The cycle orchestrator runs one phase at a time and waits for completion before starting the next.

**Content-computation boundary rule:** A value belongs in BioML if it characterizes **behavior or meaning** (CAPS attractors, trust values, evidence weight, graduated propositions, psychological annotations). A value stays in the connectome if it characterizes **processing state** (access frequency, merge candidate scores, consolidation scheduling metadata, community summary hashes). This rule applies uniformly across all gestation phases. When a phase produces a computed value, classify it by this rule, not by convenience or phase identity. This formalizes D2's stream-update criteria into a general principle applicable to all phases. Enrichment feedback written to BioML must pass schema validation — the named exclusions (access frequency, merge state, consolidation scheduling, community summary hashes) are enforced mechanically, not by convention.

**Convergence criterion:** The cycles 1-2 loop terminates when **no new theme-class blocks** (`@theme` with any type) were added in the most recent iteration, OR when the **maximum iteration count** (4) is reached — whichever comes first. "No new blocks" means the previous iteration's BioML layer contains zero new theme-class entries compared to the layer before it. The convergence check is a mechanical block count performed by the cycle orchestrator — not an LLM judgment. A pipeline that runs all 4 iterations when themes converged after 2 wastes cost; a pipeline that uses the max-bound as a convergence proxy misses the distinction. **Secondary check:** if the most recent iteration's total content volume (across all block types, not just themes) is less than 5% of the previous iteration's volume, convergence is additionally signaled — diminishing returns have been reached even if a small number of theme blocks were added.

**Parser dependency:** The convergence check compares `@theme`-class block counts in consecutive BioML layers. This check produces correct results only if the parser correctly recognizes and counts `@theme` blocks (ROB-R1-09). A parser that silently drops `@theme` blocks will report zero new blocks after the first iteration regardless of output, satisfying convergence and causing the pipeline to exit after one effective discovery cycle. The D6 format definition (specifying `@theme` syntax) and the parser implementation of `@theme` block parsing are coupled — the format fix alone does not ensure convergence correctness. These two fixes must be validated together: validate that the convergence detector counts theme blocks correctly only after confirming the parser recognizes them.

**Targeted fixes:** Cycles 3 and 4 may flag specific content gaps. Each flag is resolved by a **targeted single-block LLM call** adding one missing entry to BioML. This is not a re-entry into the cycles 1-2 discovery loop and does not re-run convergence detection. The seed is never regenerated. The bounded fix is: one flag → one LLM call → one block → recompile the affected portion → continue the current cycle. The whole pipeline never re-runs from the seed.

**Trade-offs:** Multiple cycles = higher cost. The convergence detector needs to compare BioML layers across iterations (block count in theme-class types). Targeted fixes add implementation complexity but keep cost bounded.

**Sources:** Pipeline cycle (#1370), gestation pipeline phases, BioML spike session

**Exploration:** design-discussion

**Status:** captured

## D13: Generation scoping — overlapping threads, Seed Restructure phase, clean BioML

**Choice:** Seed generation uses overlapping scopes (like a Gantt chart — concurrent threads across time, not sequential periods). Each scope is an independent LLM call with the full inventory as context. No cumulative output fed between calls (doesn't scale with LLMs — eats context window, degrades quality). Duplicates from overlapping scopes are detected and merged by the **Seed Restructure phase** — a named pipeline phase that runs after seed generation and before cycle 1 — producing clean BioML layer 0.

**Depends on:** D10 (exhaustive generation), D11 (layered consolidation)

**Alternatives:**
- Non-overlapping periods — creates gaps at boundaries; cross-boundary content (coral reef theory spanning voyage → return → publication) gets dropped
- Each pass sees previous output — doesn't scale; cumulative context from previous passes dominates the window, leaving less room for generation; LLMs don't reliably avoid repeating content they see in context
- Merge in connectome instead of BioML — creates ambiguous anchoring; merged connectome node points to which BioML version?

**Rationale:** Life content is naturally interleaved (Gantt chart model). A relationship spans decades. A theory develops across continents. A psychological pattern recurs throughout. Forcing this into non-overlapping time slices creates artificial gaps. Overlapping scopes accept the interleaved nature and handle the resulting duplicates:

1. **Phase identification** — LLM identifies natural threads/scopes from inventory, with time ranges that overlap freely
2. **Per-scope generation** — exhaustive content coverage in labelled prose-body form per D14, full inventory context, independent calls
3. **Seed Restructure phase** — detect duplicates, LLM merge review, supersession anchors written in BioML; output is clean BioML layer 0
4. **Compile** — deterministic, every connectome node anchors to exactly one canonical BioML block
5. **Prose supplement generation** — a separate post-merge pass, one prose supplement per canonical event (not per scope). Runs after the Seed Restructure phase has produced clean BioML layer 0, so supplements anchor to canonical event IDs, not to pre-merge scope-specific IDs. This connects D9 (paired generation) with D13 (overlapping scopes): supplements are generated from the same inventory sources as BioML events, but only for canonical events

**Seed Restructure phase — interface and ownership:**

- **Input:** the full set of overlapping-scope BioML fragments (one document per scope, each containing independently generated blocks)
- **Output:** clean BioML layer 0 with canonical blocks; superseded originals marked with `superseded-by:` anchors; canonical blocks marked with `replaces:` lists (see D6, D11)
- **Duplicate detection:** mechanical comparison of structured fields — date ranges, participant entity IDs, event IDs, description text similarity. This is a **distinct component** from the connectome-level `MergeDetectionPhase`. `MergeDetectionPhase` operates on `MindMapNode` objects after compilation, using Jaro-Winkler name similarity and neighbor graph overlap on the connectome (`MergeDetectionPhase.java:28`). BioML-level detection operates pre-compilation on structured fields in BioML documents. These are different algorithms on different representations. The BioML-level duplicate detector is a new component, not a reuse of `MergeDetectionPhase`.
- **Merge review:** LLM shown both candidate versions, asked to produce a canonical form preserving everything unique; not a prose rewrite
- **ID policy:** canonical merged block receives a stable ID derived from its content; originals retain their original IDs, each with `superseded-by: <canonical-id>`
- **Supersession anchor ownership:** the Seed Restructure phase is the exclusive writer of supersession anchors for seed-level content; no other phase writes anchors for layer 0 blocks
- **Ordering constraint:** Seed Restructure must complete before cycle 1 begins; cycle 1 compiles from clean BioML layer 0

**Scope bounds:** Phase 1 (scope identification) is constrained to prevent pathological overlap patterns. Maximum scope count: 12 (configurable). Minimum scope count: 2 (a single scope is a degenerate case — the content has no overlapping structure). Overlap budget: total scope-time-span must not exceed 3× the subject's actual timeline span (prevents all scopes from being life-spanning). Diversity constraint: not all scopes may span the full timeline; at least half must be period-bounded. If the LLM's scope identification violates these bounds, the scope set is rejected and re-prompted once with the violated constraint named. Persistent violation → fall back to non-overlapping chronological periods (D13 alternative 1).

**Trade-offs:** Some redundant generation tokens from overlapping scopes. But gaps (from non-overlapping boundaries) are worse than duplicates (which merge detection already handles). Clean BioML before compilation keeps anchoring unambiguous.

**Seed Restructure phase cost:** Duplicate detection compares block candidate pairs across scopes. The comparison space is bounded by temporal overlap structure — only scopes with overlapping time ranges can generate duplicate events. For a Gantt chart design where each scope overlaps with K temporal neighbors on average, the pairwise candidate space is O(K × N × M) where N = scope count and M = average blocks per scope — not O(N² × M²) across all pairs. The mechanical pre-filter (date range overlap + participant ID intersection) further eliminates pairs without genuine overlap before the LLM merge review step, reducing LLM calls to genuine merge candidates only. **Recommended scope ceiling:** 20-30 scopes for a typical biography. The key cost driver is temporal overlap density — scope design should minimize unnecessary overlap. Overlapping scopes are correct for content that genuinely spans periods (a relationship that spans decades, a theory that develops across continents); they are not correct for administrative convenience in defining scope boundary positions.

**Sources:** BioML spike session discussions, Gantt chart model, MindMapStore.supersede() (connectome supersession semantics, structurally analogous but distinct)

**Exploration:** design-discussion

**Status:** captured

## D14: Lightweight structural seed — labelled entity-tagged prose, not full DSL

**Choice:** The seed BioML is structured headers with prose bodies, not a full structured DSL with psych fields. Block type labels (`@event`, `@period`, `@goal`, `@belief`, `@relationship`), entity references, time anchoring (`when:`, date ranges), and cross-references (`relates:`) provide navigation. The body is prose — rich, flowing, the LLM writing at its best. No `felt:`, `mechanism:`, `trigger:` fields at seed time.

**Depends on:** D10 (exhaustive generation), D13 (overlapping scopes)

**Alternatives:**
- Full structured DSL at seed time (what the spike built) — forces constrained generation, loses content quality to format compliance. Format deviations compound at scale. Novel DSL the LLM never saw in training.
- Pure prose with no structure — rich content but no navigation, no entity linking, no timeline.

**Rationale:** LLMs generate their richest content in prose. Structured fields become formulaic templates by block 30+. Lightweight structure gives navigation (what type, when, who, how it connects) while keeping the LLM in its natural generation mode. Structural depth (psych annotations, CAPS mappings) added in later cycles by focused LLM passes that read prose in context — annotation, not extraction. The gestation LLM has the full prose in context, so reconnecting and annotating is not lossy.

**Note — relationship to D5 (computed overlay):** D14 and D5 describe different stages, not alternative paths. **D14** says the seed has no psych fields — the LLM writes prose bodies at seed time. **D5** describes the layered vocabulary (human-readable + computed overlay) that exists after Cycle 3 annotates the seed. The primary annotation path is Cycle 3 (D16), which reads prose in context and writes `computed` overlays. The D5 "compiler fallback" (one-time LLM mapping) fires only during compilation of BioML authored outside the import loop (hand-authored or imported from external tools) where no Cycle 3 pass has run. In normal import-loop operation: Cycle 3 writes overlays → compiler reads them without LLM invocation.

**Sources:** BioML spike — parser hardened 3 times for format deviations; prose biography had deeper insight per word than structured BioML; McAdams (episodes are naturally narrative)

**Exploration:** first-principles analysis

**Status:** captured

## D15: Themes as emergent — discovered in gestation, not generated in seed

**Choice:** Cross-cutting narrative elements (themes, muses, tensions, wounds, drives) emerge in cycles 1-2 when the LLM discovers patterns from the **compiled connectome** — a queryable graph representation of all events, entities, and relationships. The seed generates episodes. Gestation discovers what connects them. Themes are written as `@theme` blocks (see D6, D7) — a first-class top-level block type with `type:`, `description:`, `manifests-in:`, and `relates:` fields linking back to the events that instantiate them.

**Scalability:** Theme discovery does not require the full raw BioML event corpus in a single LLM context window (which would contradict D16's scalability constraint). The compiled connectome provides a structured graph — entity nodes, relationship edges, experience memory summaries — that the cycle orchestrator queries selectively to build focused prompts for the LLM. The LLM receives graph-derived context (entity clusters, relationship patterns, temporal co-occurrence) rather than raw event text. Cross-period thematic coherence (Habermas & Bluck) is discoverable from the graph structure because the connectome preserves the multi-entity, multi-period relationships that the seed events established.

**Depends on:** D12 (seed then cycles), D14 (lightweight seed)

**Alternatives:**
- Generate themes alongside events in one pass — asks the LLM to simultaneously write the story and understand it (different cognitive operations)
- Predefined theme taxonomy — constrains discovery to expected patterns

**Rationale:** McAdams' life story model: thematic lines are discovered retrospectively, not stated alongside episodes. Habermas & Bluck (2000): thematic coherence is what makes a life story feel like it belongs to one person — discovered by looking across events, not by writing it alongside them. The `@theme` block type (D6/D7) gives themes a defined structure and clear compilation target — themes compile to recurring-thought scoring patterns in the connectome, with `manifests-in:` events compiling to the evidence graph.

**Sources:** McAdams (1985) — nuclear episodes, thematic lines; Habermas & Bluck (2000) — four types of global coherence; Bruner (1987) — life as narrative

**Exploration:** literature-grounded

**Status:** captured

## D16: Cycle architecture — progressive resolution with bounded feedback

**Choice:** Five pipeline phases progressing from raw generation to computed:

| Phase | Does | Input | Output |
|-------|------|-------|--------|
| Seed | What happened — exhaustive per-scope BioML | Inventory, sources | Overlapping-scope BioML fragments |
| Seed Restructure | Dedup and clean the seed | Overlapping-scope fragments | Clean BioML layer 0 (canonical blocks, supersession anchors) |
| Cycles 1-2 loop | What it means — discover cross-cutting patterns | Compiled connectome from layer 0 | `@theme` blocks (loop until convergence or max 4×) |
| Cycle 3 | How it works psychologically — annotation enrichment (D11) | BioML with themes | `computed` overlay sub-blocks added to existing `psych` blocks (2 ordered passes: event-level then theme-level; no new block versions, no supersession) |
| Cycle 4 | How the mind operates | BioML with computed overlay | CAPS initialization, connectome settling (no new BioML layer) |

**Convergence criterion (cycles 1-2):** Settled = no new `@theme`-class blocks added in the most recent iteration. Maximum bound = 4 iterations (cost control). Termination condition: convergence OR max iterations, whichever comes first. The convergence check compares theme-class block counts between consecutive BioML layers — a mechanical count by the cycle orchestrator, not an LLM judgment. A pipeline that runs all 4 iterations when themes converged after 2 wastes cost; a pipeline that uses max-iterations as a convergence proxy misses the distinction.

**Parser dependency:** The convergence check is correct only if the parser recognizes `@theme` blocks (see D12 §Parser dependency). The D6 format definition and the parser's `@theme` parsing implementation must both be in place and validated together before treating convergence detector output as meaningful.

**Targeted fixes (bounded feedback):** Cycle 3 or cycle 4 may flag specific gaps. Two gap types exist with different resolutions:

1. **Interpretive gap** — a missing wound assessment, an undiscovered thematic connection, an event that demonstrates a pattern cycles 1-2 didn't identify. Resolution: a targeted single-block LLM call adding one `@theme`/`@wound`/`@tension`/`@drive` entry to BioML. This is interpretive content that cycles 1-2 would have produced given more iterations.

2. **Dangling reference** — an annotation or theme references a block-id that does not exist in BioML (e.g., a `@theme` with `manifests-in: [event:some-event]` where `event:some-event` was never generated). Resolution: validate the reference against the inventory. If the entity/event exists in the inventory, a targeted single-block seed-style LLM call generates the missing block. If it does not exist in the inventory, the reference is flagged as a hallucination and the annotation is revised — no new content is generated.

   **Dedup safety for dangling-reference fixes:** A dangling reference by definition names a block-id that does not exist in BioML — if the block existed, the reference would resolve, not dangle. ID-level collision is therefore impossible (D11's within-type uniqueness constraint enforces this at parse time). The semantic overlap risk — the same real-world event already represented under a different block-id — requires a structural pre-filter before any new block is generated:

   1. **Structural pre-check (mechanical):** compare the referenced block-id's name against existing same-type block names using fuzzy matching (Jaro-Winkler or similar); for `@event` references, additionally check date range overlap against existing event blocks. This catches the case where a dangling reference names `event:slave-auction-1831` but `event:slavery-argument-canonical` already exists and covers the same real-world event under a different name.
   2. **Candidate review (LLM, conditional):** if the mechanical check identifies one or more candidates with high name similarity AND date range overlap, present both to an LLM for merge review. The LLM either confirms they are distinct (proceed to generation) or identifies the existing block as the correct target (correct the dangling reference to point to it, no new block generated).
   3. **Generation (only if no candidate found):** if the mechanical check finds no candidate, generate the new block. The full block index remains in the LLM prompt context to prevent semantic duplication at generation time.

   This three-step path provides structural guarantees that LLM-recall over the full block index alone cannot at scale (200+ events). The Seed Restructure phase's ordering constraint (D13) is not violated because targeted-fix blocks are added at the current cycle's layer, not at layer 0.

Both gap types produce at most one LLM call per flag. This is not a re-entry into the cycles 1-2 discovery loop. The cycles 1-2 convergence detector is not re-run. The seed is never regenerated in bulk. The bounded fix is: one flag → one LLM call → one block (or one annotation revision) → recompile the affected portion → continue the current cycle.

**Cycle 3 — annotation enrichment, not content supersession:** Cycle 3 adds `computed` overlay sub-blocks (see D5) to existing `psych` blocks within `@participant` and `@theme` entries. This is **annotation enrichment** per D11 — no new block versions are created, no supersession occurs. The event block's content fields are unchanged; the `psych` → `computed` sub-block is added within the existing block structure. The two ordered passes (event-level then theme-level) are for internal coherence (theme-level overlays may reference event-level appraisals). The `@pipeline-status` header (D6/D11) updates `cycle-3: complete` after both passes finish, recording that this document has been cycle-3 processed — no blocks are superseded. The compiler reads the enriched blocks directly on subsequent compilations without LLM invocation.

**Theme-level annotation format:** `@theme` blocks receive `psych` sub-blocks in Cycle 3's second pass (theme-level annotation). The `psych` sub-block on a `@theme` follows the same structure as `psych` on `@participant` — human-readable fields (`felt:`, `pattern:`, `mechanism:`) plus a `computed` overlay. Theme-level annotations describe the psychological mechanism of the cross-cutting pattern (e.g., how conflict-avoidance operates as a coping strategy) rather than a specific event response.

**Cycle 4 — computation only, no new BioML layer:** Cycle 4 runs CAPS settling on the compiled connectome — a mathematical operation (no LLM calls, no new BioML writes during the import loop). Its output is connectome runtime state (initialized CAPS weights, PAD baseline, trust graph). These are processing-state values (see D12 content-computation rule) and stay in the connectome. The cycle table's "no new BioML layer" is accurate for the import loop context — cycle 4 produces no BioML writes during import loop execution.

**Implausibility detection (Cycle 4):** After CAPS settling, the pipeline checks for implausible profiles using four concrete criteria:
1. **PAD baseline extremity** — any PAD dimension (Pleasure, Arousal, Dominance) settled outside [-0.8, 0.8] range (extreme values indicating unrealistic emotional baseline)
2. **Big Five consistency** — settled CAPS dispositions map to Big Five dimensions; any dimension diverging more than 2 standard deviations from the declared personality (D14 `@personality` block) indicates annotation/settling mismatch
3. **Disposition monotonicity** — all dispositions settled in the same direction (all positive or all negative) suggests the annotation layer lacks differentiation
4. **Belief strength clustering** — more than 80% of belief strengths settled to the same evidence-weight tier suggests the evidence-weight continuum (D3) is not being exercised

**CAPS oscillation** is a distinct failure mode from implausible profiles, requiring different intervention. Oscillation = CAPS weights that do not converge within the settling window, cycling between two or more attractor states. Implausibility = weights that converge to an unrealistic fixed point. Oscillation is diagnosed during settling (monitored per tick); implausibility is checked after settling completes. Oscillation triggers extended settling or dampening; implausibility traces the annotation chain back to specific BioML blocks for targeted fix (D16 targeted fix mechanism).

**D2 enrichment from Cycle 4 (post-import-loop lifecycle):** Behavioral attractor CAPS values settled during cycle 4 characterize the agent's dispositions. These values are NOT written to BioML during the import loop. The D2 enrichment mechanism (see D2 §Stream-back content and merge rule) is a separate lifecycle operation that fires during connectome save (after the agent has lived). At that point, settled attractor values stream back as fully-computed `computed` overlay updates on entity-level `psych` blocks (annotation enrichment per D11 — no supersession). This is not a cycle 4 output — it is a later-lifecycle event triggered by connectome save, using cycle 4's mathematical results as input. The `@pipeline-status` header records `cycle-4: complete` to indicate that CAPS initialization was performed; the D2 stream-back is an ongoing lifecycle operation that updates the document over successive save cycles.

**Parser requirements for theme-class blocks:** The parser must handle `@theme`, `@wound`, `@tension`, `@drive`, and `@muse` block types as valid top-level blocks. Unknown `@` markers must be logged as warnings — not silently dropped. Silent drop of unknown `@` markers causes the convergence detector to report zero new blocks after one iteration (see D12 §Parser dependency), prematurely terminating cycles 1-2.

The cycle architecture naturally produces the multi-resolution content hierarchy (D8): seed = full detail, themes = abstraction, annotations = metadata, CAPS = computational. Each layer anchors to the one below.

**Depends on:** D11 (layered consolidation), D14 (lightweight seed), D15 (emergent themes)

**Alternatives:**
- Single generation pass — misses emergent patterns
- Unbounded full-pipeline loop — expensive, diminishing returns
- Each cycle feeds full output to next — doesn't scale with LLMs (cumulative context eats window)

**Rationale:** Each phase is a natural LLM task at increasing abstraction. Discovery (1-2) loops because patterns emerge from patterns; convergence detection bounds cost. Annotation (3) is bounded — it reads existing content and annotates it. Computation (4) is mathematical. Maps to McAdams' three personality levels and Habermas & Bluck's four coherences.

**Sources:** McAdams three levels (actor/agent/author); Habermas & Bluck four coherences; pipeline cycle (#1370); CAPS (precision-weighted delta, Pearce-Hall)

**Exploration:** first-principles analysis

**Status:** captured

## D17: Schema enforcement — mechanical strip, catalog, evolve

**Choice:** BioML schema enforcement uses a generate-freely, strip-and-catalog, review-and-evolve pattern. The LLM generates BioML without format constraints beyond the prompt. A mechanical Java validator strips unknown fields and records each deviation (block type, field name, value, frequency) to a **deviation catalog**. Known deviation patterns get **mechanical fix scripts** that run deterministically on every generation. Novel deviations go to a fresh-context LLM review pass that either writes a new fix script, proposes a schema change, or marks as noise.

The deviation catalog accumulates across subjects over time. Cross-subject patterns (appearing in Darwin AND Franklin AND Frida) are strong schema evolution signals; subject-specific deviations are noise or personality. The schema converges toward what LLMs naturally want to express about minds.

**Depends on:** D10 (exhaustive generation), D14 (lightweight seed)

**Alternatives:**
- Mid-stream correction (inject feedback during generation) — can't inject into an ongoing LLM call; would require multi-turn per-block generation with high per-call overhead
- Constrained decoding (grammar-aware token sampling) — requires deep integration with LLM serving layer; not available in LangChain4j/Claude API
- YAML metadata sections — invites LLM creativity with YAML features (anchors, complex nesting); more permissive than needed; LLMs trained on YAML will get creative with it, and that creativity is the enemy of reliable parsing across cycles

**Rationale:** The LLM's context window is its memory within a generation call — it won't forget what it's doing mid-document. Corrections within a call aren't possible without stopping and restarting. Letting the LLM write freely preserves generation quality (D14's insight) while mechanical validation ensures downstream reliability. Fix scripts are the mechanical equivalent of "the LLM learning," but deterministic and persistent across sessions and subjects. This follows the same generate → inspect → remediate pattern used by QualityInspectionPhase and QualityRemediationPhase.

**Pipeline position:** The validator sits between LLM output and BiomlParser:

```
LLM output → BiomlSchemaValidator (strip + catalog) → clean BioML text → BiomlParser → BiomlDocument
```

Each `@` block type carries a closed set of known keys. The validator is a state machine: `EXPECT_BLOCK_HEADER → EXPECT_METADATA → PROSE → EXPECT_BLOCK_HEADER`. Within metadata mode, lines matching `key:` are checked against the block type's key set. Unknown keys are stripped and recorded. The transition to prose mode occurs at the first blank line after metadata.

**Fix script lifecycle:**
1. **Generation run** produces a deviation catalog — block type, field name, stripped value, frequency across subjects
2. **Fix scripts** handle known deviations mechanically: `significance` → drop, `catalyst_for` → map to `relates:`, `emotional_weight` → merge into `felt:`
3. **Fresh-context review** (periodic, not every run) examines novel deviations: write a new fix script, propose a schema change, or mark as noise
4. **Schema evolution** — accepted schema changes add new known keys; the fix script library grows; over time the deviation rate drops

**Cross-subject accumulation:** The deviation catalog is corpus-level, not per-subject. Early subjects (Darwin) are expensive in deviations and seed the fix script library. Later subjects (Franklin, Frida) benefit from accumulated fix scripts; novel deviations drop with each subject. Cross-subject patterns that appear across 3+ subjects with different eras, domains, and source material are almost certainly real schema gaps. Subject-specific deviations are noise or personality-specific expression.

**Trade-offs:** Small token waste on stripped fields (~5-10 tokens per deviation). The LLM never learns within a single generation call — it may keep generating invalid fields that get stripped. But the stripped content becomes a feedback signal, and fix scripts prevent the same deviations from reaching the parser in future runs.

**Sources:** QualityInspectionPhase, QualityRemediationPhase (existing inspection/remediation pattern), BlockTag (cognitive prompt block differentiation pattern — `[PERSONALITY]`, `[MOOD]`, `[BELIEFS]` as navigational labels around prose), deviation catalog concept

**Exploration:** design-discussion

**Status:** captured
