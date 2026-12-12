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
