# Consolidate Per-Tick CAPS Settlements Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #1062 — Consolidate per-tick CAPS settlements (regulation, coping, situational detection)
**Issue group:** #1062 (single issue)

**Goal:** Eliminate redundant CAPS network settlements within a single cognitive tick — settle once, consume everywhere, cache the engine state.

**Architecture:** `EmotionRegulationTickParticipant.settleSituation()` already settles the CAPS network once per fresh appraisal. `CopingMicroLoop.resolveCapsAttractor()` currently re-settles with the same inputs. We remove the coping loop's settlement by passing pre-settled attractors through, add a per-agent state cache to `SqliteCapsEngine`, and wire up the existing-but-unused `CapsSettled` journal entry.

**Tech Stack:** Java 21, Quarkus 3.32.2, SQLite (via HikariCP), JUnit 5, AssertJ, Mockito

## Global Constraints

- Java 21 source (Java 26 JVM)
- Build: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn clean install`
- Use `mvn` not `./mvnw`
- All commits reference #1062

---

## Batch 1: Coping Consumes Attractors

### Task 1: Change CopingMicroLoop to accept List\<CapsAttractor\> instead of Map\<String, Double\>

**Files:**
- Modify: `cognition/src/main/java/io/casehub/neocortex/cognition/coping/CopingMicroLoop.java`
- Modify: `cognition/src/test/java/io/casehub/neocortex/cognition/coping/CopingMicroLoopTest.java`

**Interfaces:**
- Consumes: `CapsAttractor` (from caps-api — `category()`, `nodeId()`, `strength()`)
- Produces: `CopingMicroLoop.execute(...)` with `List<CapsAttractor> settledAttractors` as final parameter (replaces `Map<String, Double> capsInputActivations`)

- [ ] **Step 1: Write a failing test for attractor-based coping resolution**

The existing test `copingAcceptanceAttractorPinsAcceptanceStrategy` mocks `CapsEngine.loadState` + `settle`. Rewrite it to pass attractors directly instead. This confirms the new API works.

```java
@Test
void copingAcceptanceAttractorFromSettledResult() {
    var generation = mock(CopingGenerationPhase.class);
    // No CapsEngine needed — attractors arrive pre-settled
    var loop = new CopingMicroLoop(new CopingStrategyPredictor(), generation,
            SUSTAINING_APPRAISAL, CopingConfig.defaults(),
            RegulationCascadeConfig.defaults());

    var attractors = List.of(
            new CapsAttractor("coping", "coping_acceptance", 0.9, false, 0));

    loop.execute(context("blocked and frustrated"),
            result(List.of(emotion(EmotionType.ANGER, 0.7)), HIGH_CTRL_DIMS),
            PLANFUL, null, null, "tenant-1", attractors);

    verify(generation).generate(any(), any(), eq(CopingStrategy.ACCEPTANCE), eq(PLANFUL));
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=CopingMicroLoopTest#copingAcceptanceAttractorFromSettledResult -Dsurefire.failIfNoSpecifiedTests=false`
Expected: Compilation failure — `CopingMicroLoop` constructor and `execute` don't accept the new signature yet.

- [ ] **Step 3: Modify CopingMicroLoop — replace capsInputActivations with settledAttractors**

Changes to `CopingMicroLoop.java`:

1. **Remove `CapsEngine` field and import.** Remove the `capsEngine` field (line 30). Remove the import for `CapsEngine` (line 4).

2. **Update constructors.** The 6-arg constructor (line 46-59) currently takes `@Nullable CapsEngine capsEngine` and `@Nullable RegulationCascadeConfig cascadeConfig`. Replace `CapsEngine` with just `RegulationCascadeConfig`:

```java
public CopingMicroLoop(CopingStrategyPredictor predictor,
                       CopingGenerationPhase generationPhase,
                       AppraisalStrategy appraisalStrategy,
                       CopingConfig config,
                       @Nullable RegulationCascadeConfig cascadeConfig) {
    this.predictor         = predictor;
    this.generationPhase   = generationPhase;
    this.appraisalStrategy = appraisalStrategy;
    this.config            = config;
    this.cascadeConfig     = cascadeConfig;
}
```

The 3-arg and 4-arg convenience constructors remain as-is (they pass `null` for cascadeConfig).

3. **Change `execute()` parameter** (line 80-86). Replace `Map<String, Double> capsInputActivations` with `List<CapsAttractor> settledAttractors`:

```java
public @Nullable CopingState execute(AppraisalContext appraisalContext,
                                     AppraisalResult appraisalResult,
                                     @Nullable CopingDefaults copingDefaults,
                                     @Nullable DispositionAxes axes,
                                     @Nullable CognitiveLoadLevel cognitiveLoad,
                                     @Nullable String tenantId,
                                     List<CapsAttractor> settledAttractors)
```

4. **Update the call site in `execute()`** (line 92-96). Replace:

```java
if (capsEngine != null && cascadeConfig != null && tenantId != null) {
    capsPinnedStrategy = resolveCapsAttractor(tenantId, appraisalContext.agentId(), capsInputActivations);
}
```

with:

```java
if (cascadeConfig != null && !settledAttractors.isEmpty()) {
    capsPinnedStrategy = resolveCapsAttractor(settledAttractors);
}
```

5. **Simplify `resolveCapsAttractor()`** (lines 144-170). Replace entire method:

```java
private @Nullable CopingStrategy resolveCapsAttractor(List<CapsAttractor> attractors) {
    var copingAttractors = attractors.stream()
                                     .filter(a -> COPING_ATTRACTOR_CATEGORY.equals(a.category()))
                                     .sorted(java.util.Comparator.comparingDouble(CapsAttractor::strength).reversed())
                                     .toList();
    if (copingAttractors.isEmpty()) {return null;}
    var top = copingAttractors.get(0);
    if (top.strength() < cascadeConfig.regulationConfidenceThreshold()) {return null;}
    boolean dominant = copingAttractors.size() < 2
                       || (top.strength() - copingAttractors.get(1).strength())
                          >= cascadeConfig.regulationDominanceMargin();
    if (!dominant) {return null;}
    try {
        var strategy = "coping_acceptance".equals(top.nodeId())
                       ? CopingStrategy.ACCEPTANCE : CopingStrategy.valueOf(top.nodeId().toUpperCase());
        LOG.fine(() -> String.format("CAPS coping attractor: → %s (strength=%.3f)",
                                     strategy, top.strength()));
        return strategy;
    } catch (IllegalArgumentException e) {
        return null;
    }
}
```

6. **Update convenience overloads** (lines 61-78). The 5-arg and 6-arg overloads pass `Map.of()` — change to `List.of()`:

```java
public @Nullable CopingState execute(AppraisalContext appraisalContext,
                                     AppraisalResult appraisalResult,
                                     @Nullable CopingDefaults copingDefaults,
                                     @Nullable DispositionAxes axes,
                                     @Nullable CognitiveLoadLevel cognitiveLoad) {
    return execute(appraisalContext, appraisalResult, copingDefaults, axes, cognitiveLoad,
                   null, List.of());
}

public @Nullable CopingState execute(AppraisalContext appraisalContext,
                                     AppraisalResult appraisalResult,
                                     @Nullable CopingDefaults copingDefaults,
                                     @Nullable DispositionAxes axes,
                                     @Nullable CognitiveLoadLevel cognitiveLoad,
                                     @Nullable String tenantId) {
    return execute(appraisalContext, appraisalResult, copingDefaults, axes, cognitiveLoad,
                   tenantId, List.of());
}
```

- [ ] **Step 4: Update existing CopingMicroLoopTest for new API**

The existing test `copingAcceptanceAttractorPinsAcceptanceStrategy` uses the old API with mocked `CapsEngine`. Update it to use the new attractor-based API (same as the new test from step 1). Remove the `CapsEngine` mock setup.

Also update the constructor call in the test: the constructor that takes `CapsEngine` no longer exists. Tests that don't use CAPS just use the 3-arg or 4-arg constructor. Tests that do use CAPS attractors use the new 5-arg constructor with `RegulationCascadeConfig`.

Check all tests in the file for constructor calls or `execute()` calls that pass `Map.of()` as the last parameter — change to `List.of()`.

- [ ] **Step 5: Run all CopingMicroLoop tests**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=CopingMicroLoopTest`
Expected: All tests PASS.

- [ ] **Step 6: Update tickCopingPath in EmotionRegulationTickParticipant**

In `EmotionRegulationTickParticipant.java`, modify `tickCopingPath()` (line 521):

1. **Delete** the `assembleSocialContextInputs` call at line 564:
```java
// DELETE THIS LINE:
Map<String, Double> capsInputActivations = assembleSocialContextInputs(context);
```

2. **Read attractors from the already-settled result.** Before the `copingMicroLoop.execute` call, read from the `settledSituations` map:
```java
var settled = settledSituations.get(context.agentId() + ":" + context.tenantId());
List<CapsAttractor> attractors = settled != null ? settled.attractors() : List.of();
```

3. **Pass attractors to execute:**
```java
var copingState = copingMicroLoop.execute(
        appraisalContext.get(), appraisal, copingDefaults, axes, loadLevel,
        context.tenantId(), attractors);
```

4. **Update the `CopingMicroLoop` construction** in `EmotionRegulationTickParticipant`'s constructor or builder. Find where `copingMicroLoop` is created — it currently passes `capsEngine` and `cascadeConfig`. Change to pass only `cascadeConfig` (no `capsEngine`).

- [ ] **Step 7: Compile and run regulation tests**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=EmotionRegulationTickParticipantTest`
Expected: PASS. If tests mock `CapsEngine` calls for coping paths, those mocks become unnecessary — remove them.

- [ ] **Step 8: Commit**

```bash
git add cognition/src/main/java/io/casehub/neocortex/cognition/coping/CopingMicroLoop.java \
        cognition/src/test/java/io/casehub/neocortex/cognition/coping/CopingMicroLoopTest.java \
        cognition/src/main/java/io/casehub/neocortex/cognition/regulation/EmotionRegulationTickParticipant.java
git commit -m "$(cat <<'EOF'
feat(cognition): coping consumes pre-settled attractors

CopingMicroLoop.execute() now takes List<CapsAttractor> instead of
Map<String, Double> capsInputActivations. resolveCapsAttractor becomes
a pure filter over passed-in attractors — no loadState, no settle.

tickCopingPath reads from the existing SettledSituation instead of
re-assembling social context inputs.

Refs #1062

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

## Batch 2: Engine Cache + Journaling

### Task 2: Add AgentCapsState cache to SqliteCapsEngine

**Files:**
- Modify: `caps-engine/src/main/java/io/casehub/neocortex/caps/engine/SqliteCapsEngine.java`
- Create: `caps-engine/src/test/java/io/casehub/neocortex/caps/engine/SqliteCapsEngineCacheTest.java`

**Interfaces:**
- Consumes: `CapsEngine` SPI (unchanged)
- Produces: Same `CapsEngine` SPI with internal caching (no API change)

- [ ] **Step 1: Write failing test — second loadState returns cached state without SQLite read**

```java
@Test
void loadStateCachesResult() {
    var engine = createEngine();
    var state = engine.initializeAgent("t1", "a1", NEUTRAL_DISPOSITION);

    var first  = engine.loadState("t1", "a1");
    var second = engine.loadState("t1", "a1");

    assertThat(first).isNotNull();
    assertThat(second).isSameAs(first);
}
```

This test asserts identity (`isSameAs`) — if the cache is working, the second call returns the exact same object reference.

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl caps-engine -Dtest=SqliteCapsEngineCacheTest#loadStateCachesResult -Dsurefire.failIfNoSpecifiedTests=false`
Expected: FAIL — `isSameAs` fails because each `loadState` constructs a new `AgentCapsState`.

- [ ] **Step 3: Add cache to SqliteCapsEngine**

Add a field:
```java
private final Map<String, AgentCapsState> stateCache = new ConcurrentHashMap<>();
```

Modify `loadState` (line 49-59):
```java
@Override
public AgentCapsState loadState(String tenantId, String agentId) {
    var cached = stateCache.get(cacheKey(tenantId, agentId));
    if (cached != null) {return cached;}
    try (Connection conn = dataSource.getConnection()) {
        long generation = loadGeneration(conn, tenantId, agentId);
        if (generation < 0) return null;
        Map<String, ConnectionWeight> weights = loadWeights(conn, tenantId, agentId);
        Map<String, NodeState> nodeStates = loadNodeStates(conn, tenantId, agentId);
        var state = new AgentCapsState(agentId, tenantId, generation, weights, nodeStates);
        stateCache.put(cacheKey(tenantId, agentId), state);
        return state;
    } catch (SQLException e) {
        throw new RuntimeException("Failed to load CAPS state", e);
    }
}

private static String cacheKey(String tenantId, String agentId) {
    return tenantId + "/" + agentId;
}
```

Modify `write()` — after successful commit (line 132), update cache:
```java
conn.commit();
var updated = new AgentCapsState(state.agentId(), state.tenantId(), next,
                                  state.weights(), state.nodeStates());
stateCache.put(cacheKey(state.tenantId(), state.agentId()), updated);
return next;
```

Modify `reset()` (line 98-104) — update cache after write:
```java
private AgentCapsState reset(AgentCapsState initial) {
    return withAgentLock(initial.tenantId(), initial.agentId(), () -> {
        long generation = write(initial, true);
        var state = new AgentCapsState(initial.agentId(), initial.tenantId(), generation,
                                       initial.weights(), initial.nodeStates());
        stateCache.put(cacheKey(initial.tenantId(), initial.agentId()), state);
        return state;
    });
}
```

Modify `updateAndSave` (line 88-96) — read from cache, update cache after write:
```java
@Override
public AgentCapsState updateAndSave(String tenantId, String agentId,
                                    UnaryOperator<AgentCapsState> update) {
    return withAgentLock(tenantId, agentId, () -> {
        AgentCapsState current = loadState(tenantId, agentId);
        if (current == null) {return null;}
        write(update.apply(current), false);
        // Re-read from DB to get the final generation
        stateCache.remove(cacheKey(tenantId, agentId));
        return loadState(tenantId, agentId);
    });
}
```

- [ ] **Step 4: Write additional cache tests**

```java
@Test
void saveStateInvalidatesCache() {
    var engine = createEngine();
    engine.initializeAgent("t1", "a1", NEUTRAL_DISPOSITION);
    var before = engine.loadState("t1", "a1");
    assertThat(before).isNotNull();

    var updated = engine.updateWeights(before,
            new WeightUpdateContext(before.weights(), Map.of()));
    engine.saveState(updated);
    var after = engine.loadState("t1", "a1");

    assertThat(after).isNotSameAs(before);
    assertThat(after.generation()).isGreaterThan(before.generation());
}

@Test
void updateAndSaveRefreshesCache() {
    var engine = createEngine();
    engine.initializeAgent("t1", "a1", NEUTRAL_DISPOSITION);
    var before = engine.loadState("t1", "a1");

    engine.updateAndSave("t1", "a1", s ->
            engine.updateWeights(s, new WeightUpdateContext(s.weights(), Map.of())));
    var after = engine.loadState("t1", "a1");

    assertThat(after).isNotNull();
    assertThat(after.generation()).isGreaterThan(before.generation());
}

@Test
void differentAgentsDontShareCache() {
    var engine = createEngine();
    engine.initializeAgent("t1", "a1", NEUTRAL_DISPOSITION);
    engine.initializeAgent("t1", "a2", NEUTRAL_DISPOSITION);

    var s1 = engine.loadState("t1", "a1");
    var s2 = engine.loadState("t1", "a2");

    assertThat(s1.agentId()).isEqualTo("a1");
    assertThat(s2.agentId()).isEqualTo("a2");
}
```

- [ ] **Step 5: Run all cache tests and existing contract tests**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl caps-engine`
Expected: All tests PASS, including `CapsEngineContractTest` (which exercises loadState/saveState/updateAndSave — the cache must be transparent).

- [ ] **Step 6: Commit**

```bash
git add caps-engine/src/main/java/io/casehub/neocortex/caps/engine/SqliteCapsEngine.java \
        caps-engine/src/test/java/io/casehub/neocortex/caps/engine/SqliteCapsEngineCacheTest.java
git commit -m "$(cat <<'EOF'
feat(caps-engine): add AgentCapsState cache to SqliteCapsEngine

Per-agent ConcurrentHashMap cache eliminates redundant SQLite reads
within a tick. Populated on loadState miss, updated on write success,
invalidated before updateAndSave re-read.

Refs #1062

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
EOF
)"
```

### Task 3: Add convergence metadata to SettledSituation and journal CapsSettled

**Files:**
- Modify: `cognition/src/main/java/io/casehub/neocortex/cognition/regulation/EmotionRegulationTickParticipant.java`
- Modify: `cognition/src/main/java/io/casehub/neocortex/cognition/core/CognitionCore.java`
- Modify: `cognition/src/test/java/io/casehub/neocortex/cognition/core/CognitionCoreTest.java` (or appropriate integration test)

**Interfaces:**
- Consumes: `SettlingResult.iterations()`, `SettlingResult.convergence()`, `SettlingResult.saturationRatio()` (from caps-api)
- Produces: `CognitiveEntry.CapsSettled` journal entries

- [ ] **Step 1: Write a failing test for CapsSettled journaling**

Add to `CognitionCoreJournalTest.java`. Follow the existing pattern: `CognitiveJournal journal = entries::add`, wire via `core.configureCognitiveJournal(journal)`, tick, filter entries.

The CapsSettled journal entry requires a tick with appraisal + regulation enabled and a CAPS engine wired in. The test needs to construct a `CognitionCore` with a `CapsEngine` (use `InMemoryCapsEngine` from caps-testing) and an `EmotionRegulationTickParticipant` wired via `CognitivePipelineBuilder`. Look at existing tests that exercise appraisal (e.g. `CognitionCoreCognitiveLifecycleTest`) for the builder setup pattern.

```java
@Test
void tick_records_capsSettled_entry() {
    // Build core with CAPS: use CognitivePipelineBuilder with InMemoryCapsEngine,
    // config with appraisal + regulation enabled, trigger tick with observation text.
    // The builder wires EmotionRegulationTickParticipant which calls settleSituation().
    
    // ... (use CognitivePipelineBuilder pattern from existing lifecycle tests)
    
    core.configureCognitiveJournal(journal);
    core.tick("a1", "t1", null, (a, t) -> Set.of(), "something happened");
    
    var capsEntries = entries.stream()
            .filter(e -> e instanceof CognitiveEntry.CapsSettled)
            .map(e -> (CognitiveEntry.CapsSettled) e)
            .toList();
    assertThat(capsEntries).hasSize(1);
    assertThat(capsEntries.get(0).inputActivations()).isNotEmpty();
    assertThat(capsEntries.get(0).settling()).isNotNull();
    assertThat(capsEntries.get(0).settling().convergenceType()).isNotNull();
}
```

The implementer must look at `CognitivePipelineBuilder` and existing tests that exercise the full appraisal→regulation path to get the exact builder setup. The test should use `InMemoryCapsEngine` with a disposition-initialized agent.

- [ ] **Step 2: Run test to verify it fails**

Expected: FAIL — no `CapsSettled` entries in journal (zero references currently).

- [ ] **Step 3: Extend SettledSituation with convergence metadata**

In `EmotionRegulationTickParticipant.java`, update the `SettledSituation` record (line 173-175):

```java
public record SettledSituation(AppraisalResult appraisal, AgentCapsState state,
                               Map<String, Double> inputs,
                               Map<String, Double> activations, Map<String, Double> rest,
                               List<CapsAttractor> attractors,
                               int iterations, String convergenceType,
                               double saturationRatio) {}
```

Update `settleSituation()` (line 177-192) to populate the new fields from `SettlingResult`:

```java
private @Nullable SettledSituation settleSituation(CognitionTickContext context, AppraisalResult appraisal) {
    var key = context.agentId() + ":" + context.tenantId();
    settledSituations.remove(key);
    if (capsEngine == null) {return null;}
    var state = capsEngine.loadState(context.tenantId(), context.agentId());
    if (state == null) {return null;}
    var inputs = assembleSocialContextInputs(context);
    var settled = capsEngine.settle(state, inputs);
    var rest = capsEngine.settle(state, Map.of()).activations();
    var result = new SettledSituation(appraisal, state, inputs,
                                      settled.activations() == null ? Map.of() : settled.activations(),
                                      rest == null ? Map.of() : rest,
                                      settled.attractors() == null ? List.of() : settled.attractors(),
                                      settled.iterations(),
                                      settled.convergence() != null ? settled.convergence().name() : "UNKNOWN",
                                      settled.saturationRatio());
    settledSituations.put(key, result);
    return result;
}
```

- [ ] **Step 4: Add CapsSettled journal call in CognitionCore**

In `CognitionCore.java`, after the `RegulationDecided` journal entry (around line 520), add:

```java
if (regulationParticipant != null) {
    regulationParticipant.settledSituation(agentId, tenantId).ifPresent(settled ->
            cognitiveJournal.record(new io.casehub.neocortex.cognition.journal.CognitiveEntry.CapsSettled(
                    tenantId, agentId, tickEventRef, clock.instant(),
                    settled.inputs(),
                    new io.casehub.neocortex.cognition.journal.CapsSettlingResult(
                            settled.activations(), settled.iterations(),
                            settled.convergenceType(), settled.saturationRatio()))));
}
```

- [ ] **Step 5: Run the journaling test**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=<TestClass>#capsSettledIsJournaledOnFreshAppraisal`
Expected: PASS.

- [ ] **Step 6: Run the full cognition test suite**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition`
Expected: All tests PASS. The new `SettledSituation` fields are additive — existing code that reads `activations()`, `rest()`, `attractors()` is unaffected.

- [ ] **Step 7: Run longitudinal tests to verify no behavioral drift**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition-longitudinal`
Expected: All enabled tests PASS. These exercise the full tick pipeline and would detect any change in settlement behavior.

- [ ] **Step 8: Commit**

```bash
git add cognition/src/main/java/io/casehub/neocortex/cognition/regulation/EmotionRegulationTickParticipant.java \
        cognition/src/main/java/io/casehub/neocortex/cognition/core/CognitionCore.java \
        cognition/src/test/java/io/casehub/neocortex/cognition/core/
git commit -m "$(cat <<'EOF'
feat(cognition): journal CapsSettled on each per-tick settlement

SettledSituation now carries convergence metadata (iterations,
convergenceType, saturationRatio) from SettlingResult. CognitionCore
journals CapsSettled alongside AppraisalRecorded and RegulationDecided.

Wires up the existing-but-unused CognitiveEntry.CapsSettled and
CapsSettlingResult types.

Refs #1062

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

## References

- [2026-11-30-consolidate-per-tick-caps-design.md] — design spec this plan implements
- `EmotionRegulationTickParticipant.java:177-192` — settleSituation method
- `EmotionRegulationTickParticipant.java:521-568` — tickCopingPath with duplicate assembly
- `CopingMicroLoop.java:33-59` — constructors
- `CopingMicroLoop.java:61-96` — execute overloads and CAPS call
- `CopingMicroLoop.java:144-170` — resolveCapsAttractor with redundant settle
- `SqliteCapsEngine.java:49-59` — loadState without cache
- `SqliteCapsEngine.java:88-96` — updateAndSave with extra loadState
- `CognitionCore.java:510-520` — existing journal pattern
- `CognitiveEntry.java:72-74` — unused CapsSettled record
- `CapsSettlingResult.java:5-6` — unused result record
- GitHub #1062 — focal issue
- GitHub #712 — design review that found this
