# PipelineProgress Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** `docs/specs/issue-1376-pipeline-progress/2026-12-12-pipeline-progress-design.md`
**Focal issue:** #1376 — PipelineProgress structured progress reporting
**Issue group:** #1376

**Goal:** Add a thin `PipelineProgress` / `ProgressScope` callback interface that lets orchestrators (`GenerationPipeline`, `ConsolidationScheduler`) report structured, tree-shaped progress to any consumer — logging, test assertions, or the platform's `ProgressService` via an adapter.

**Architecture:** Two interfaces in `cognition-api`: `PipelineProgress` (root entry point, `beginStage` → `ProgressScope`) and `ProgressScope` (AutoCloseable tree node, `item` / `beginSubStage` / `close`). Orchestrators hold `PipelineProgress` and create per-phase scopes. Phases receive `ProgressScope` via the established setter injection pattern. `LoggingPipelineProgress` in `generation-pipeline` for debugging.

**Tech Stack:** Java 21, Quarkus 3.39.3, JUnit 5, AssertJ

## Global Constraints

- No dependency on `casehub-work-progress-api` — neocortex stays decoupled
- Follow existing setter injection pattern: `default void setX(X x) {}` on `ConsolidationPhase`
- `PipelineProgress.NOOP` and `ProgressScope.NOOP` are static constants, not separate classes
- `ProgressScope` extends `AutoCloseable` with `close()` declared to throw no checked exception

---

## Batch 1: Interfaces and ConsolidationPhase setter

### Task 1: PipelineProgress and ProgressScope interfaces

**Files:**
- Create: `cognition-api/src/main/java/io/casehub/neocortex/cognition/progress/ProgressScope.java`
- Create: `cognition-api/src/main/java/io/casehub/neocortex/cognition/progress/PipelineProgress.java`
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConsolidationPhase.java:1-36`
- Test: `cognition-api/src/test/java/io/casehub/neocortex/cognition/progress/PipelineProgressTest.java`

**Interfaces:**
- Produces: `PipelineProgress` — `ProgressScope beginStage(String name, String description, int totalItems)`, `PipelineProgress.NOOP`
- Produces: `ProgressScope` — `void item(int current, int succeeded, int failed, String detail)`, `ProgressScope beginSubStage(String name, String description, int totalItems)`, `void close()`, `ProgressScope.NOOP`
- Produces: `ConsolidationPhase.setProgressScope(ProgressScope scope)` — default no-op setter

- [ ] **Step 1: Write failing test for ProgressScope.NOOP**

```java
package io.casehub.neocortex.cognition.progress;

import org.junit.jupiter.api.Test;
import static org.assertj.core.api.Assertions.assertThat;

class PipelineProgressTest {

    @Test
    void noopScopeIgnoresAllCalls() {
        var scope = ProgressScope.NOOP;
        scope.item(1, 1, 0, "test");
        var sub = scope.beginSubStage("sub", "sub stage", 5);
        assertThat(sub).isSameAs(ProgressScope.NOOP);
        scope.close();
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl cognition-api -Dtest=PipelineProgressTest#noopScopeIgnoresAllCalls -Dsurefire.failIfNoSpecifiedTests=false`
Expected: compilation failure — `ProgressScope` does not exist

- [ ] **Step 3: Create ProgressScope interface**

```java
package io.casehub.neocortex.cognition.progress;

public interface ProgressScope extends AutoCloseable {
    ProgressScope NOOP = new ProgressScope() {
        @Override public void item(int current, int succeeded, int failed, String detail) {}
        @Override public ProgressScope beginSubStage(String name, String description, int totalItems) { return this; }
        @Override public void close() {}
    };

    void item(int current, int succeeded, int failed, String detail);
    ProgressScope beginSubStage(String name, String description, int totalItems);
    @Override void close();
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `mvn test -pl cognition-api -Dtest=PipelineProgressTest#noopScopeIgnoresAllCalls`
Expected: PASS

- [ ] **Step 5: Write failing test for PipelineProgress.NOOP**

Add to `PipelineProgressTest`:

```java
@Test
void noopProgressReturnsNoopScope() {
    var progress = PipelineProgress.NOOP;
    var scope = progress.beginStage("test", "test stage", 10);
    assertThat(scope).isSameAs(ProgressScope.NOOP);
}
```

- [ ] **Step 6: Run test to verify it fails**

Run: `mvn test -pl cognition-api -Dtest=PipelineProgressTest#noopProgressReturnsNoopScope`
Expected: compilation failure — `PipelineProgress` does not exist

- [ ] **Step 7: Create PipelineProgress interface**

```java
package io.casehub.neocortex.cognition.progress;

@FunctionalInterface
public interface PipelineProgress {
    PipelineProgress NOOP = (name, description, totalItems) -> ProgressScope.NOOP;

    ProgressScope beginStage(String name, String description, int totalItems);
}
```

- [ ] **Step 8: Run test to verify it passes**

Run: `mvn test -pl cognition-api -Dtest=PipelineProgressTest#noopProgressReturnsNoopScope`
Expected: PASS

- [ ] **Step 9: Write failing test for nested NOOP sub-stages**

Add to `PipelineProgressTest`:

```java
@Test
void noopNestsArbitrarilyDeep() {
    var scope = PipelineProgress.NOOP.beginStage("root", "root", 1);
    var sub1 = scope.beginSubStage("a", "a", 0);
    var sub2 = sub1.beginSubStage("b", "b", 0);
    sub2.item(1, 1, 0, "deep");
    assertThat(sub2).isSameAs(ProgressScope.NOOP);
    sub2.close();
    sub1.close();
    scope.close();
}
```

- [ ] **Step 10: Run test to verify it passes**

Run: `mvn test -pl cognition-api -Dtest=PipelineProgressTest#noopNestsArbitrarilyDeep`
Expected: PASS (NOOP returns itself from beginSubStage)

- [ ] **Step 11: Add setProgressScope to ConsolidationPhase**

Add to `ConsolidationPhase.java` after the `setClock` method (line 24), using `ide_insert_member`:

```java
default void setProgressScope(io.casehub.neocortex.cognition.progress.ProgressScope scope) {}
```

- [ ] **Step 12: Verify build compiles with new setter**

Run: `mvn compile -pl cognition-api,mindmap-intelligence`
Expected: BUILD SUCCESS

- [ ] **Step 13: Write test verifying default setter is a no-op**

Add to `PipelineProgressTest`:

```java
@Test
void consolidationPhaseDefaultSetterIsNoOp() {
    ConsolidationPhase phase = new ConsolidationPhase() {
        @Override public String name() { return "test"; }
        @Override public void run(String tenantId, java.util.List<String> subgraphPriority) {}
    };
    phase.setProgressScope(ProgressScope.NOOP);
    // should not throw — verifies the default method exists and accepts the type
}
```

Add import: `import io.casehub.neocortex.mindmap.intelligence.consolidation.ConsolidationPhase;`

Note: this test requires `mindmap-intelligence` on the test classpath. If `cognition-api` tests don't have that dependency, move this test to `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConsolidationPhaseProgressTest.java` instead.

- [ ] **Step 14: Run test to verify it passes**

Run: `mvn test -pl cognition-api -Dtest=PipelineProgressTest` or if moved: `mvn test -pl mindmap-intelligence -Dtest=ConsolidationPhaseProgressTest`
Expected: PASS

- [ ] **Step 15: Commit**

```
git add cognition-api/src/main/java/io/casehub/neocortex/cognition/progress/ \
       cognition-api/src/test/java/io/casehub/neocortex/cognition/progress/ \
       mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConsolidationPhase.java
git commit -m "feat(progress): PipelineProgress and ProgressScope interfaces with ConsolidationPhase setter

Refs #1376"
```

---

## Batch 2: Orchestrator wiring and exemplar

### Task 2: LoggingPipelineProgress and GenerationPipeline wiring

**Files:**
- Create: `generation-pipeline/src/main/java/io/casehub/neocortex/generation/LoggingPipelineProgress.java`
- Create: `generation-pipeline/src/main/java/io/casehub/neocortex/generation/LoggingProgressScope.java`
- Modify: `generation-pipeline/src/main/java/io/casehub/neocortex/generation/GenerationPipeline.java`
- Test: `generation-pipeline/src/test/java/io/casehub/neocortex/generation/LoggingPipelineProgressTest.java`
- Modify: `generation-pipeline/src/test/java/io/casehub/neocortex/generation/GenerationPipelineTest.java`

**Interfaces:**
- Consumes: `PipelineProgress`, `ProgressScope` from Task 1
- Produces: `LoggingPipelineProgress implements PipelineProgress` — structured log output
- Produces: `GenerationPipeline` constructor gains nullable `PipelineProgress` parameter

- [ ] **Step 1: Write failing test for LoggingPipelineProgress**

```java
package io.casehub.neocortex.generation;

import io.casehub.neocortex.cognition.progress.PipelineProgress;
import io.casehub.neocortex.cognition.progress.ProgressScope;
import org.junit.jupiter.api.Test;

import java.util.ArrayList;
import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

class LoggingPipelineProgressTest {

    @Test
    void beginStageReturnsUsableScope() {
        var progress = new LoggingPipelineProgress();
        try (var scope = progress.beginStage("generation", "Processing passages", 10)) {
            assertThat(scope).isNotNull();
            assertThat(scope).isNotSameAs(ProgressScope.NOOP);
        }
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl generation-pipeline -Dtest=LoggingPipelineProgressTest#beginStageReturnsUsableScope -Dsurefire.failIfNoSpecifiedTests=false`
Expected: compilation failure — `LoggingPipelineProgress` does not exist

- [ ] **Step 3: Create LoggingProgressScope**

```java
package io.casehub.neocortex.generation;

import io.casehub.neocortex.cognition.progress.ProgressScope;

import java.util.logging.Logger;

class LoggingProgressScope implements ProgressScope {

    private final String name;
    private final Logger log;
    private final int depth;

    LoggingProgressScope(String name, Logger log, int depth) {
        this.name = name;
        this.log = log;
        this.depth = depth;
    }

    @Override
    public void item(int current, int succeeded, int failed, String detail) {
        String prefix = "  ".repeat(depth);
        log.info(prefix + "[" + name + " " + current + "/" + (succeeded + failed)
                + "] " + detail);
    }

    @Override
    public ProgressScope beginSubStage(String name, String description, int totalItems) {
        String prefix = "  ".repeat(depth);
        log.info(prefix + "[" + name + "] " + description
                + (totalItems > 0 ? " (" + totalItems + " items)" : ""));
        return new LoggingProgressScope(name, log, depth + 1);
    }

    @Override
    public void close() {
        // logging scope needs no explicit close action
    }
}
```

- [ ] **Step 4: Create LoggingPipelineProgress**

```java
package io.casehub.neocortex.generation;

import io.casehub.neocortex.cognition.progress.PipelineProgress;
import io.casehub.neocortex.cognition.progress.ProgressScope;

import java.util.logging.Logger;

public class LoggingPipelineProgress implements PipelineProgress {

    private static final Logger LOG = Logger.getLogger(
            LoggingPipelineProgress.class.getName());

    @Override
    public ProgressScope beginStage(String name, String description, int totalItems) {
        LOG.info("[" + name + "] " + description
                + (totalItems > 0 ? " (" + totalItems + " items)" : ""));
        return new LoggingProgressScope(name, LOG, 1);
    }
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `mvn test -pl generation-pipeline -Dtest=LoggingPipelineProgressTest#beginStageReturnsUsableScope`
Expected: PASS

- [ ] **Step 6: Write test for sub-stage nesting**

Add to `LoggingPipelineProgressTest`:

```java
@Test
void subStagesNestWithoutError() {
    var progress = new LoggingPipelineProgress();
    try (var stage = progress.beginStage("gestation", "Consolidation", 14)) {
        try (var sub = stage.beginSubStage("merge-detection", "Detecting merges", 0)) {
            try (var inner = sub.beginSubStage("discover", "Scanning", 0)) {
                inner.item(1, 5, 0, "found 5 candidates");
            }
        }
    }
}
```

- [ ] **Step 7: Run test to verify it passes**

Run: `mvn test -pl generation-pipeline -Dtest=LoggingPipelineProgressTest#subStagesNestWithoutError`
Expected: PASS

- [ ] **Step 8: Wire PipelineProgress into GenerationPipeline**

Modify `GenerationPipeline.java`:

1. Add field: `private final PipelineProgress progress;`
2. Add import: `import io.casehub.neocortex.cognition.progress.PipelineProgress;`
3. Add `PipelineProgress progress` as the last constructor parameter (nullable):
   ```java
   public GenerationPipeline(
           MindMapStore mindMap, CaseMemoryStore memory,
           CapsEngine caps, SituationClassifier classifier,
           MindMapExtractor extractor, CognitiveDefaultsRegistry registry,
           GenerationConfig config, PipelineProgress progress) {
       // ... existing assignments ...
       this.progress = progress != null ? progress : PipelineProgress.NOOP;
   }
   ```
4. Wrap the passage loop (lines 68-91) in a try-with-resources:
   ```java
   int succeeded = 0;
   int failed = 0;
   try (var gen = progress.beginStage("generation", "Processing passages", passages.size())) {
       for (int i = 0; i < passages.size(); i++) {
           Passage passage = passages.get(i);

           trieProvider.invalidate(tenantId);
           var trie = trieProvider.trieForTenant(tenantId);
           var annotated = PassageEntityAnnotator.annotate(
                   passage, trie, mindMap, tenantId, window);

           var parsed = extractor.parse(annotated, tenantId);
           if (parsed != null) {
               var result = extractor.apply(parsed, tenantId);
               entities += result.entities().size();
               edges += result.relationships().size();
           }

           var memoryInput = MemoryInput.of(
                   new Subject("person", config.subjectSlug()),
                   new MemoryDomain("experience"),
                   tenantId,
                   passage.text());
           memory.store(memoryInput);
           memories++;
           succeeded++;
           gen.item(i + 1, succeeded, failed,
                   passage.text().substring(0, Math.min(60, passage.text().length())));
       }
   }
   ```
5. Wrap the gestation loop in `runGestation` (lines 153-158):
   ```java
   for (int pass = 0; pass < config.consolidationPasses(); pass++) {
       try (var gestation = progress.beginStage("gestation",
               "Consolidation pass " + (pass + 1) + "/" + config.consolidationPasses(),
               phases.size())) {
           for (int pi = 0; pi < phases.size(); pi++) {
               var phase = phases.get(pi);
               try (var phaseScope = gestation.beginSubStage(phase.name(), phase.name(), 0)) {
                   phase.setProgressScope(phaseScope);
                   phase.beginTick();
                   phase.run(tenantId, List.of());
               }
               gestation.item(pi + 1, pi + 1, 0, phase.name());
           }
       }
   }
   ```
6. Remove the old `LOG.info("Processing passage ...")` line (line 70).

- [ ] **Step 9: Fix GenerationPipelineTest — add null progress parameter**

In `GenerationPipelineTest.setUp()`, update the constructor call (line 90-91):

```java
pipeline = new GenerationPipeline(
        mindMap, memory, caps, classifier, extractor, registry, config, null);
```

- [ ] **Step 10: Write test verifying progress events fire**

Add to `GenerationPipelineTest`:

```java
@Test
void progressEventsFireDuringGeneration() {
    var events = new ArrayList<String>();
    PipelineProgress progress = (name, description, totalItems) -> {
        events.add("stage:" + name + ":" + totalItems);
        return new ProgressScope() {
            @Override public void item(int current, int succeeded, int failed, String detail) {
                events.add("item:" + name + ":" + current);
            }
            @Override public ProgressScope beginSubStage(String n, String d, int t) {
                events.add("sub:" + n);
                return ProgressScope.NOOP;
            }
            @Override public void close() {
                events.add("close:" + name);
            }
        };
    };
    var config = new GenerationConfig(TENANT, "darwin", "Charles Darwin", "darwin");
    var pipeline = new GenerationPipeline(
            mindMap, memory,
            new InMemoryCapsEngine(),
            new RuleBasedSituationClassifier(new InMemoryCapsEngine().topology()),
            new MindMapExtractor(mindMap, unsatisfied(), unsatisfied(), unsatisfied(), unsatisfied()),
            new CognitiveDefaultsRegistry(), config, progress);

    pipeline.generate(List.of(
            new Passage("Charles Darwin was born in 1809."),
            new Passage("He sailed on HMS Beagle.")));

    assertThat(events).contains("stage:generation:2");
    assertThat(events).contains("item:generation:1", "item:generation:2");
    assertThat(events).contains("close:generation");
}
```

Add imports for `PipelineProgress`, `ProgressScope`, `ArrayList`.

- [ ] **Step 11: Run all generation-pipeline tests**

Run: `mvn test -pl generation-pipeline`
Expected: all tests PASS

- [ ] **Step 12: Commit**

```
git add generation-pipeline/src/main/java/io/casehub/neocortex/generation/LoggingPipelineProgress.java \
       generation-pipeline/src/main/java/io/casehub/neocortex/generation/LoggingProgressScope.java \
       generation-pipeline/src/main/java/io/casehub/neocortex/generation/GenerationPipeline.java \
       generation-pipeline/src/test/java/io/casehub/neocortex/generation/LoggingPipelineProgressTest.java \
       generation-pipeline/src/test/java/io/casehub/neocortex/generation/GenerationPipelineTest.java
git commit -m "feat(progress): LoggingPipelineProgress + GenerationPipeline wiring

Wire PipelineProgress into passage and gestation loops.
LoggingPipelineProgress for structured debug output.

Refs #1376"
```

### Task 3: ConsolidationScheduler wiring

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConsolidationScheduler.java`
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConsolidationSchedulerTest.java`

**Interfaces:**
- Consumes: `PipelineProgress`, `ProgressScope` from Task 1
- Produces: `ConsolidationScheduler.setPipelineProgress(PipelineProgress)` setter

- [ ] **Step 1: Write failing test for scheduler progress injection**

Add to `ConsolidationSchedulerTest.java` (or create a new test class `ConsolidationSchedulerProgressTest.java` if the existing test has complex setup):

```java
@Test
void runPhasesInjectsProgressScopeIntoPhases() {
    var receivedScopes = new ArrayList<ProgressScope>();
    ConsolidationPhase trackingPhase = new ConsolidationPhase() {
        @Override public String name() { return "tracking"; }
        @Override public void run(String tenantId, List<String> sub) {}
        @Override public void setProgressScope(ProgressScope scope) {
            receivedScopes.add(scope);
        }
    };

    var scheduler = new ConsolidationScheduler(
            List.of(trackingPhase), idleTracker, memoryStore, null);
    var events = new ArrayList<String>();
    scheduler.setPipelineProgress((name, desc, total) -> {
        events.add("stage:" + name);
        return new ProgressScope() {
            @Override public void item(int c, int s, int f, String d) {}
            @Override public ProgressScope beginSubStage(String n, String d2, int t) {
                events.add("sub:" + n);
                return ProgressScope.NOOP;
            }
            @Override public void close() {}
        };
    });
    scheduler.registerTenant(TENANT);
    scheduler.tick();

    assertThat(receivedScopes).hasSize(1);
    assertThat(receivedScopes.get(0)).isNotSameAs(ProgressScope.NOOP);
    assertThat(events).contains("sub:tracking");
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl mindmap-intelligence -Dtest=ConsolidationSchedulerTest#runPhasesInjectsProgressScopeIntoPhases -Dsurefire.failIfNoSpecifiedTests=false`
Expected: compilation failure — `setPipelineProgress` does not exist on `ConsolidationScheduler`

- [ ] **Step 3: Add setPipelineProgress setter and wire into runPhases**

Modify `ConsolidationScheduler.java`:

1. Add field alongside existing volatile fields (around line 82-83):
   ```java
   private volatile PipelineProgress pipelineProgress = PipelineProgress.NOOP;
   ```
2. Add import: `import io.casehub.neocortex.cognition.progress.PipelineProgress;`
3. Add import: `import io.casehub.neocortex.cognition.progress.ProgressScope;`
4. Add setter method (alongside existing `setSessionPipeline`, `setCognitiveJournal`):
   ```java
   public void setPipelineProgress(PipelineProgress progress) {
       this.pipelineProgress = progress != null ? progress : PipelineProgress.NOOP;
   }
   ```
5. In `runPhases()` (line 331), wrap the phase loop in a progress stage. After line 337 (`long tickStartNanos = ...`), before the phase loop (line 341):
   ```java
   var progressRoot = this.pipelineProgress;
   ```
   Then wrap the existing for-loop body (lines 341-375) in:
   ```java
   try (var consolidationScope = progressRoot.beginStage("consolidation",
           "Consolidation tick " + tickCount, phases.size())) {
       int phaseIndex = 0;
       for (ConsolidationPhase phase : phases) {
           try (var phaseScope = consolidationScope.beginSubStage(phase.name(), phase.name(), 0)) {
               phase.setProgressScope(phaseScope);
               phase.setSessionPipeline(pipeline);
               phase.setCognitiveJournal(journal);
               // ... existing phase execution code (timing, MutationContext, run, journal, logging) ...
           }
           phaseIndex++;
           consolidationScope.item(phaseIndex, phaseIndex, 0, phase.name());
       }
   }
   ```
   Keep the existing try/catch/finally for each phase's `run()` inside the `phaseScope` try-with-resources.
6. In the CDI constructor (line 86-121), add `Instance<PipelineProgress>` parameter and resolve it:
   ```java
   if (pipelineProgressInstance.isResolvable()) {
       this.pipelineProgress = pipelineProgressInstance.get();
   }
   ```

- [ ] **Step 4: Run test to verify it passes**

Run: `mvn test -pl mindmap-intelligence -Dtest=ConsolidationSchedulerTest#runPhasesInjectsProgressScopeIntoPhases`
Expected: PASS

- [ ] **Step 5: Run all mindmap-intelligence tests**

Run: `mvn test -pl mindmap-intelligence`
Expected: all tests PASS

- [ ] **Step 6: Commit**

```
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConsolidationScheduler.java \
       mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConsolidationSchedulerTest.java
git commit -m "feat(progress): wire PipelineProgress into ConsolidationScheduler

Scheduler creates per-phase ProgressScope and injects via setProgressScope.
CDI-aware: resolves PipelineProgress from CDI if available.

Refs #1376"
```

### Task 4: KnowledgeEnrichmentPhase exemplar with discovery/resolution sub-stages

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/KnowledgeEnrichmentPhase.java`
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/KnowledgeEnrichmentPhaseTest.java`

**Interfaces:**
- Consumes: `ProgressScope` from Task 1, `setProgressScope` from Task 1
- Produces: `KnowledgeEnrichmentPhase` overrides `setProgressScope` and reports discovery/resolution sub-stages

- [ ] **Step 1: Write failing test for progress reporting in KnowledgeEnrichmentPhase**

Add to `KnowledgeEnrichmentPhaseTest.java`:

```java
@Test
void reportsProgressDuringEnrichment() {
    // Set up a phase with gaps that will be detected
    // (use existing test setup patterns from the file)
    var events = new ArrayList<String>();
    ProgressScope scope = new ProgressScope() {
        @Override public void item(int current, int succeeded, int failed, String detail) {
            events.add("item:" + current);
        }
        @Override public ProgressScope beginSubStage(String name, String desc, int total) {
            events.add("sub:" + name + ":" + total);
            return this;
        }
        @Override public void close() {
            events.add("close");
        }
    };
    phase.setProgressScope(scope);
    phase.setSessionPipeline(mockPipeline);
    phase.run(TENANT, List.of());

    assertThat(events).anyMatch(e -> e.startsWith("sub:discover:"));
}
```

Adapt this to the existing test setup in `KnowledgeEnrichmentPhaseTest.java` — use whatever fixtures already create detectable gaps.

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl mindmap-intelligence -Dtest=KnowledgeEnrichmentPhaseTest#reportsProgressDuringEnrichment -Dsurefire.failIfNoSpecifiedTests=false`
Expected: FAIL — `setProgressScope` is the default no-op, no events recorded

- [ ] **Step 3: Add progress reporting to KnowledgeEnrichmentPhase**

Modify `KnowledgeEnrichmentPhase.java`:

1. Add field (after `sessionPipeline` field, line 36):
   ```java
   private volatile ProgressScope progressScope;
   ```
2. Add import: `import io.casehub.neocortex.cognition.progress.ProgressScope;`
3. Override setter:
   ```java
   @Override
   public void setProgressScope(ProgressScope scope) {
       this.progressScope = scope;
   }
   ```
4. In `run()` method (line 64), after the early returns, wrap the gap detection and enrichment in sub-stages:
   ```java
   var scope = progressScope != null ? progressScope : ProgressScope.NOOP;

   List<InformationGapScore> gaps;
   try (var discover = scope.beginSubStage("discover", "Scanning for knowledge gaps", 0)) {
       List<InformationGapScore> allGaps = gapDetector.detectGaps(tenantId, Set.of());
       gaps = allGaps.stream()
               .filter(g -> g.gapIntensity() >= gapIntensityThreshold)
               .limit(maxPerPass)
               .toList();
       discover.item(1, gaps.size(), 0, "found " + gaps.size() + " gaps above threshold " + gapIntensityThreshold);
   }

   if (gaps.isEmpty()) {
       LOG.info("Knowledge enrichment skipped — no gaps above threshold " + gapIntensityThreshold);
       return;
   }

   LOG.info("Knowledge enrichment: " + gaps.size() + " gaps to fill");

   Map<String, List<InformationGapScore>> byType = gaps.stream()
           .collect(Collectors.groupingBy(InformationGapScore::subgraphType));

   int processed = 0;
   int succeeded = 0;
   int failed = 0;
   try (var resolve = scope.beginSubStage("resolve", "Filling gaps", gaps.size())) {
       for (var entry : byType.entrySet()) {
           String type = entry.getKey();
           List<InformationGapScore> typeGaps = entry.getValue();
           try {
               enrichTypeGroup(type, typeGaps, tenantId);
               succeeded += typeGaps.size();
           } catch (Exception e) {
               failed += typeGaps.size();
               LOG.log(Level.WARNING, "Knowledge enrichment failed for type " + type + " (non-fatal)", e);
           }
           processed += typeGaps.size();
           resolve.item(processed, succeeded, failed,
                   type + " (" + typeGaps.size() + " gaps)");
       }
   }
   ```

- [ ] **Step 4: Run test to verify it passes**

Run: `mvn test -pl mindmap-intelligence -Dtest=KnowledgeEnrichmentPhaseTest#reportsProgressDuringEnrichment`
Expected: PASS

- [ ] **Step 5: Write test verifying no-progress still works (no scope injected)**

Add to `KnowledgeEnrichmentPhaseTest`:

```java
@Test
void worksWithoutProgressScope() {
    // Don't call setProgressScope — verify run() still works
    phase.setSessionPipeline(mockPipeline);
    phase.run(TENANT, List.of());
    // should complete without NPE
}
```

- [ ] **Step 6: Run all mindmap-intelligence tests**

Run: `mvn test -pl mindmap-intelligence`
Expected: all tests PASS

- [ ] **Step 7: Run full build**

Run: `mvn clean install`
Expected: BUILD SUCCESS

- [ ] **Step 8: Commit**

```
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/KnowledgeEnrichmentPhase.java \
       mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/KnowledgeEnrichmentPhaseTest.java
git commit -m "feat(progress): KnowledgeEnrichmentPhase discovery/resolution sub-stages

Exemplar phase demonstrating fine-grained progress reporting via
ProgressScope.beginSubStage for the discover→resolve pattern.

Refs #1376"
```

## References

- `docs/specs/issue-1376-pipeline-progress/2026-12-12-pipeline-progress-design.md` — design spec
- `cognition-api/src/main/java/io/casehub/neocortex/cognition/journal/CognitiveJournal.java` — existing NOOP pattern
- `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConsolidationPhase.java` — setter injection pattern
- `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConsolidationScheduler.java:331-383` — runPhases loop
- `generation-pipeline/src/main/java/io/casehub/neocortex/generation/GenerationPipeline.java:68-91,153-158` — passage and gestation loops
- `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/KnowledgeEnrichmentPhase.java` — discovery/resolution exemplar
- GitHub #1376 — focal issue
- GitHub #1377 — follow-up: port/adapter convention documentation
