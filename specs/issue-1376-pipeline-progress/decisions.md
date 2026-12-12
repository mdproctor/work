## D1: Abstraction strategy — thin local interface, not direct platform dependency

**Choice:** Define a thin `PipelineProgress` interface in neocortex with no dependency on `casehub-work-progress-api`. The hosting app provides a CDI producer that adapts to `ProgressService`.
**Alternatives:**
- Direct `ProgressService` dependency — simpler wiring but couples neocortex to platform progress infrastructure, breaks the foundation-tier zero-dep principle
- Hybrid (local interface for phases, direct ProgressService for pipeline) — unnecessary split, same coupling problem at the pipeline level
**Rationale:** Follows the established pattern in neocortex: `SessionPipeline`, `CognitiveJournal`, `Clock` are all thin interfaces defined in the repo's own domain language, injected via default setters, with no-op defaults. Each foundation repo owns its ports; the hosting app owns the adapters. Standard hexagonal architecture at the multi-repo level.
**Trade-offs:** Hosting app must write a small adapter class to bridge to `ProgressService`. Worth it for testability and decoupling.
**Sources:** ConsolidationPhase.java (setSessionPipeline pattern), casehub-work-progress-api JAR (ProgressService surface), issue #1376 comment 3
**Exploration:** quick
**Status:** captured

## D2: Interface shape — scoped/AutoCloseable with nesting

**Choice:** `PipelineProgress.beginStage(name, description, totalItems)` returns a `ProgressScope extends AutoCloseable` with `item(current, succeeded, failed, detail)` and `beginSubStage(name, description, totalItems)` for nesting.
**Alternatives:**
- Flat callbacks (stageStarted/itemProgress/stageCompleted) — caller must remember to call stageCompleted, no structural enforcement of nesting, easy to forget completion on exception paths
**Rationale:** Matches the pipeline's natural nesting: generation → passages, gestation → phases → discovery/resolution. Try-with-resources handles completion automatically. Maps cleanly to ProgressService: beginStage → attachChild, item → updateState, close → complete.
**Trade-offs:** Slightly more complex interface (two types instead of one). Justified by the nesting requirement.
**Sources:** Issue #1376 comment 1 (composite stage model), comment 2 (discovery→resolution pattern)
**Exploration:** quick
**Status:** captured

## D3: Module placement — cognition-api

**Choice:** `PipelineProgress` and `ProgressScope` interfaces go in `cognition-api`.
**Alternatives:**
- `mindmap-api` — lower in the dep tree but PipelineProgress isn't a mindmap concept, forced fit
- `generation-pipeline` — would create circular dependency since `ConsolidationPhase` in `mindmap-intelligence` needs to reference the setter type
**Rationale:** Consistent with where the other injectable service interfaces live (`SessionPipeline`, `CognitiveJournal`). The generation pipeline already depends on `cognition-api`. `ConsolidationPhase` in `mindmap-intelligence` already depends on `cognition-api` for `SessionPipeline`.
**Trade-offs:** None significant — this is the natural home.
**Sources:** cognition-api module structure, ConsolidationPhase.java imports
**Exploration:** quick
**Status:** captured

## D4: Phase injection — ProgressScope, not PipelineProgress

**Choice:** Phases receive a pre-created `ProgressScope` via `default void setProgressScope(ProgressScope scope) {}`. The orchestrator creates the per-phase scope as a sub-stage of the gestation scope and injects it before `run()`. Phases optionally create sub-stages (discovery/resolution) within their scope.
**Alternatives:**
- Inject root `PipelineProgress` — phase calls `progress.beginStage(name)`, but the resulting stage is a child of the root, not of the gestation scope. Correct nesting would require implicit scope stacking (fragile, thread-unsafe).
**Rationale:** First-principles analysis. The orchestrator knows the phase's name and position in the pipeline; the phase knows its internal work. The entity that holds the information should report it. `ProgressScope` gives the phase its position in the tree without exposing the pipeline structure above it. Phases that don't report internal progress ignore the scope entirely — the orchestrator still wraps `run()` in a scope for automatic start/complete tracking. Existing injectable services (`SessionPipeline`, `CognitiveJournal`, `Clock`) are stateless — progress is inherently tree-structured, so injecting the positional scope rather than the root service is the correct adaptation.
**Trade-offs:** Orchestrator takes on scope lifecycle management. Already does this for timing/journal — natural fit.
**Sources:** ConsolidationScheduler.runPhases() (existing per-phase injection + timing), ConsolidationPhase.java (setter pattern), first-principles analysis
**Exploration:** deep-analysis
**Status:** captured

## D5: Default implementations — NoOp and Logging

**Choice:** Two built-in implementations. `PipelineProgress.NOOP` — static singleton returning `NoOpProgressScope` that ignores all calls; this is the default when no progress is wired. `LoggingPipelineProgress` — returns scopes that emit structured log messages (`[generation 3/10] Charles Darwin sailed on HMS Beagle...`), lives in `generation-pipeline` module for tests and debugging. The hosting app provides its own `ProgressService`-backed impl — outside neocortex scope.
**Alternatives:**
- No defaults, require explicit wiring — adds boilerplate to every test and standalone usage
**Rationale:** NoOp is essential for the setter pattern to work (phases must function without progress). Logging impl is cheap and immediately useful for the generation pipeline's existing LOG.info pattern. Keeps the same zero-cost-when-unwired principle as `SessionPipeline`.
**Trade-offs:** None — both are trivial.
**Sources:** Existing no-op patterns in ConsolidationPhase default methods
**Exploration:** quick
**Status:** captured
