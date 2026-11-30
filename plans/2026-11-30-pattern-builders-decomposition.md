# Pattern Builders and Decomposition Strategies Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #562 — Correct pattern builders and decomposition strategies
**Issue group:** #556 (epic), #562

**Goal:** Fix 6 audit findings so that builder call order doesn't drop configuration, ConditionalBuilder supports multiple branches evaluated against state, and decomposition strategies report errors instead of silently dropping steps.

**Architecture:** Each finding is a confirmed bug with a known root cause. Changes span two subsystem groups: pattern builders (LoopBuilder, DebateBuilder, ConditionalBuilder, HtnBuilder/HtnExecutor) and decomposition strategies (LlmDecomposition, ForwardReasoningDecomposition, CapabilityDependencyDecomposition). No cross-cutting dependency — each fix is independent.

**Tech Stack:** Java 21, JUnit 5, Mockito, AssertJ. Plain unit tests — no Quarkus runtime.

## Global Constraints

- Tests for `agency-core` classes live in the `agency` module. After changing `agency-core`, run `mvn install -pl agency-core -DskipTests` before running tests with `-pl agency`.
- Each finding gets a regression test that fails before the fix.
- `mvn --batch-mode install` must be green after each batch.
- No front-end surface is cut — unwired fields are wired, not deleted.

---

## Batch 1: Builder call-order fixes (A15, A16)

### Task 1: Fix LoopBuilder and DebateBuilder call-order composition

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/pattern/LoopBuilder.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/pattern/DebateBuilder.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/pattern/LoopBuilderTest.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/pattern/DebateBuilderTest.java`

**Interfaces:**
- Consumes: `TerminationCondition`, `MaxIterationsTermination`, `JudgeConvergence`
- Produces: Composed termination at `build()` time — order-independent

- [ ] **Step 1: Write failing test — LoopBuilder exitCondition then maxIterations preserves both**

```java
@Test
void exitConditionThenMaxIterationsPreservesBoth() {
    var exitReached = new AtomicBoolean(false);
    var model = new LoopBuilder<String>()
            .exitCondition(s -> { exitReached.set(true); return s.equals("done"); })
            .maxIterations(100)
            .agents(agent)
            .build();

    // Execute with state that immediately satisfies exit condition
    // If exitCondition was dropped, it would run all 100 iterations
    var driver = new OrchestratedDriver<String>();
    var result = driver.execute(model, "done").await().indefinitely();
    assertThat(exitReached.get()).isTrue();
}
```

- [ ] **Step 2: Run test to verify it fails**

Expected: FAIL — `maxIterations(100)` replaces the termination, so `exitCondition` predicate is never evaluated.

- [ ] **Step 3: Write failing test — DebateBuilder convergence then maxRounds preserves both**

```java
@Test
void convergenceThenMaxRoundsPreservesBoth() {
    var convergenceEvaluated = new AtomicBoolean(false);
    TerminationCondition<String> convergence = ctx -> {
        convergenceEvaluated.set(true);
        return TerminationDecision.Continue.INSTANCE;
    };

    var model = new DebateBuilder<String>()
            .convergence(convergence)
            .maxRounds(2)
            .debaters(agent1, agent2)
            .build();

    var driver = new OrchestratedDriver<String>();
    driver.execute(model, "ctx").await().indefinitely();
    assertThat(convergenceEvaluated.get()).isTrue();
}
```

- [ ] **Step 4: Run test to verify it fails**

Expected: FAIL — `maxRounds(2)` replaces the termination and clears `convergenceExplicitlySet`.

- [ ] **Step 5: Implement LoopBuilder lazy composition**

Store `exitCondition` predicate as a separate field. Compose at `build()`:

```java
private Predicate<T> exitPredicate;

public LoopBuilder<T> maxIterations(int max) {
    this.maxIterations = max;
    return this;
}

public LoopBuilder<T> exitCondition(Predicate<T> predicate) {
    this.exitPredicate = predicate;
    return this;
}

@Override
public ExecutionModel<T> build() {
    if (exitPredicate != null) {
        int maxIter = this.maxIterations;
        this.termination = ctx -> {
            if (exitPredicate.test(ctx.state())) {
                return new TerminationDecision.Complete(ctx.state());
            }
            if (ctx.iterationCount() >= maxIter) {
                return new TerminationDecision.Complete("Max iterations");
            }
            return TerminationDecision.Continue.INSTANCE;
        };
    } else {
        this.termination = new MaxIterationsTermination<>(maxIterations);
    }
    return super.build();
}
```

- [ ] **Step 6: Implement DebateBuilder lazy composition**

Store `convergence` and `maxRounds` as separate fields. Compose at `build()`:

```java
private TerminationCondition<T> convergenceCondition;

public DebateBuilder<T> maxRounds(int rounds) {
    this.maxRounds = rounds;
    return this;
}

public DebateBuilder<T> convergence(TerminationCondition<T> convergence) {
    this.convergenceCondition = convergence;
    return this;
}

@Override
public ExecutionModel<T> build() {
    if (judge != null && convergenceCondition != null) {
        throw new IllegalStateException("judge() and convergence() are mutually exclusive");
    }
    if (judge != null) {
        this.termination = new JudgeConvergence<>(judge, maxRounds);
    } else if (convergenceCondition != null) {
        this.termination = convergenceCondition.and(new MaxIterationsTermination<>(maxRounds));
    } else {
        this.termination = new MaxIterationsTermination<>(maxRounds);
    }
    return super.build();
}
```

- [ ] **Step 7: Run all builder tests**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest='LoopBuilderTest,DebateBuilderTest'`
Expected: ALL PASS

- [ ] **Step 8: Commit**

```
feat(#562): fix LoopBuilder and DebateBuilder call-order composition — fixes A15
```

### Task 2: Fix ConditionalBuilder branch accumulation and predicate type

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/pattern/ConditionalBuilder.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/pattern/ConditionalBuilderTest.java`

**Interfaces:**
- Consumes: `RoutingStrategy`, `RoutingCandidate`, `AgentRef`
- Produces: `when(Predicate<T>, AgentRef)` — evaluates state, accumulates branches; `otherwise(AgentRef)` — default branch

- [ ] **Step 1: Write failing test — multiple when() branches all evaluated**

```java
@Test
void multipleWhenBranchesAllEvaluated() {
    var model = new ConditionalBuilder<String>()
            .when(s -> s.equals("route-A"), agentA)
            .when(s -> s.equals("route-B"), agentB)
            .build();

    // With state "route-B", second branch should match
    var driver = new OrchestratedDriver<String>();
    var result = driver.execute(model, "route-B").await().indefinitely();
    assertThat(result).isInstanceOf(ExecutionResult.Completed.class);
}
```

- [ ] **Step 2: Implement ConditionalBuilder with branch accumulation**

Replace the single `when()` overwrite with a branch list:

```java
private final List<Branch<T>> branches = new ArrayList<>();
private AgentRef defaultAgent;

public ConditionalBuilder<T> when(Predicate<T> predicate, AgentRef agent) {
    branches.add(new Branch<>(predicate, agent));
    return this;
}

public ConditionalBuilder<T> otherwise(AgentRef agent) {
    this.defaultAgent = agent;
    return this;
}

@Override
public ExecutionModel<T> build() {
    var allCandidates = new ArrayList<RoutingCandidate>();
    for (var branch : branches) {
        allCandidates.add(new RoutingCandidate(branch.agent, null));
    }
    if (defaultAgent != null) {
        allCandidates.add(new RoutingCandidate(defaultAgent, null));
    }
    this.candidateSupplier = () -> allCandidates;

    this.routing = ctx -> {
        for (var branch : branches) {
            if (branch.predicate.test(ctx.state())) {
                return new RoutingDecision.Selected(List.of(branch.agent));
            }
        }
        if (defaultAgent != null) {
            return new RoutingDecision.Selected(List.of(defaultAgent));
        }
        return new RoutingDecision.Unresolvable("No branch matched state");
    };
    return super.build();
}

private record Branch<T>(Predicate<T> predicate, AgentRef agent) {}
```

- [ ] **Step 3: Update existing ConditionalBuilder tests for new API**

The `when()` signature changes from `Predicate<RoutingCandidate>` to `Predicate<T>`. Update all existing tests.

- [ ] **Step 4: Run tests**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest='ConditionalBuilderTest'`

- [ ] **Step 5: Commit**

```
feat(#562): fix ConditionalBuilder branch accumulation, predicate evaluates state — fixes A16
```

---

## Batch 2: LlmDecomposition error reporting (A19)

### Task 3: Report unknown agents and max-depth violations instead of silent drops

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/decomposition/LlmDecomposition.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/decomposition/LlmDecompositionTest.java`

**Interfaces:**
- Consumes: `AgenticDecompositionContext`, `PromptVariantStore`
- Produces: Throws `IllegalArgumentException` for unknown agents; throws `IllegalStateException` for max-depth violations

- [ ] **Step 1: Write failing test — unknown agent throws instead of silently skipping**

Add a test that provides an LLM response naming a non-existent agent and verifies it throws rather than producing a truncated plan.

- [ ] **Step 2: Run to verify it fails** (currently passes silently with a shorter plan)

- [ ] **Step 3: Implement — replace null returns with throws**

In `resolveAgentEntry`: replace `return null` after the unknown agent warning with:
```java
throw new IllegalArgumentException(
        "LLM named unknown agent '" + agentName + "' for '" + taskName
        + "'. Available agents: " + ctx.agents().stream()
                .map(c -> c.ref().name()).toList());
```

In `resolveSubtaskEntry`: replace `return null` at max depth with:
```java
throw new IllegalStateException(
        "Subtask '" + subtaskName + "' at depth " + (ctx.depth() + 1)
        + " exceeds maxDepth " + maxDepth);
```

Add `instanceof` check before the cast on line 122:
```java
if (!(context instanceof AgenticDecompositionContext<T> agenticCtx)) {
    throw new IllegalArgumentException(
            "LlmDecomposition requires AgenticDecompositionContext, got: "
            + context.getClass().getSimpleName());
}
```

For the variant slot, accept it as a constructor parameter with `"control"` default.

- [ ] **Step 4: Run tests**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest='LlmDecompositionTest'`

- [ ] **Step 5: Commit**

```
feat(#562): report unknown agents and max-depth violations in LlmDecomposition — fixes A19
```

---

## Batch 3: HtnExecutor contract evaluation and ForwardReasoningDecomposition context (A20, A21)

### Task 4: Evaluate OutputContract and precondition in HtnExecutor; fix ForwardReasoningDecomposition context

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/pattern/HtnExecutor.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/pattern/HtnBuilder.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/decomposition/ForwardReasoningDecomposition.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/pattern/HtnExecutorTest.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/decomposition/ForwardReasoningDecompositionTest.java`

**Interfaces:**
- Consumes: `OutputContract`, `PrimitiveTask.precondition()`, `AgenticDecompositionContext`
- Produces: Precondition evaluation before dispatch; contract validation after each result; context propagation in ForwardReasoning

- [ ] **Step 1: Write failing test — OutputContract violation fails the HTN execution**

```java
@Test
void outputContractViolationFailsExecution() {
    var contractAgent = failAgent("step", "wrong-output");
    var task = Tasks.primitive("s1", "task with contract", contractAgent,
            null, null, OutputContract.type(Integer.class));
    // ... build model and execute — should fail because String output violates Integer contract
}
```

- [ ] **Step 2: Write failing test — precondition failure stops dispatch**

- [ ] **Step 3: Write failing test — ForwardReasoningDecomposition propagates agents from context**

- [ ] **Step 4: Implement HtnExecutor contract and precondition evaluation**

In `buildTermination`, add contract and precondition checking:
```java
// Before agent dispatch, check precondition
// After agent result, check output contract
```

The cleanest approach: add a custom invoker wrapper that checks precondition before invoking and contract after, rather than putting this logic in termination.

- [ ] **Step 5: Fix HtnBuilder to use the builder's invoker**

In `HtnBuilder.execute()`, use the invoker from the builder, not `defaultInvoker()`.

- [ ] **Step 6: Fix ForwardReasoningDecomposition context propagation**

Replace `new AgenticDecompositionContext<>(state, List.of(), 0)` with:
```java
var delegateCtx = ctx instanceof AgenticDecompositionContext<T> ac
        ? new AgenticDecompositionContext<>(state, ac.agents(), ac.depth())
        : new AgenticDecompositionContext<>(state, List.of(), 0);
```

- [ ] **Step 7: Run tests**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest='HtnExecutorTest,ForwardReasoningDecompositionTest'`

- [ ] **Step 8: Commit**

```
feat(#562): evaluate OutputContract/precondition in HtnExecutor, propagate context in ForwardReasoning — fixes A20, A21
```

---

## Batch 4: CapabilityDependencyDecomposition fixes (A22)

### Task 5: Fix self-satisfying preconditions, goal-already-met exception, and cycle handling

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/decomposition/CapabilityDependencyDecomposition.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/decomposition/CapabilityDependencyDecompositionTest.java`

**Interfaces:**
- Consumes: `DagPlan`, `NoMethodMatchedException`
- Produces: Empty plan for already-satisfied goals; self-satisfying precondition rejection; `NoMethodMatchedException` for cycles

- [ ] **Step 1: Write failing test — goals already met returns empty plan**

```java
@Test
void goalsAlreadyMetReturnsEmptyPlan() {
    var ctx = new CapabilityDependencyContext<>(
            "state", agents, Set.of("type-A"), Set.of("type-A"));
    var plan = decomposition.decompose(compound, ctx);
    assertThat(plan.nodes()).isEmpty();
}
```

- [ ] **Step 2: Run to verify it fails** (currently throws `IllegalStateException`)

- [ ] **Step 3: Write failing test — self-satisfying precondition is rejected**

- [ ] **Step 4: Write failing test — cycles throw NoMethodMatchedException**

- [ ] **Step 5: Implement fixes**

1. Replace `throw new IllegalStateException(...)` when unsatisfied is empty with `return DagPlan.sequence(List.of())`.
2. In `findProducer`, exclude actions that require the type being searched:
```java
if (action.effects.contains(type) && !action.preconditions.contains(type)) {
```
3. Wrap `DagPlan.fromNodes(dagNodes)` in try/catch:
```java
try {
    return DagPlan.fromNodes(dagNodes);
} catch (IllegalArgumentException e) {
    throw new NoMethodMatchedException(taskName);
}
```

- [ ] **Step 6: Run tests**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest='CapabilityDependencyDecompositionTest'`

- [ ] **Step 7: Commit**

```
feat(#562): fix self-satisfying preconditions, goals-already-met, and cycle handling — fixes A22
```

---

## Batch 5: Documentation sync

### Task 6: Update CLAUDE.md

- [ ] **Step 1: Update CLAUDE.md for changed APIs**

- `ConditionalBuilder.when()` now takes `Predicate<T>` not `Predicate<RoutingCandidate>`
- `LoopBuilder` and `DebateBuilder` compose conditions at `build()` time
- `LlmDecomposition` throws on unknown agents (no silent drops)
- `HtnExecutor` evaluates `OutputContract` and `precondition`

- [ ] **Step 2: Commit**

```
docs(#562): update CLAUDE.md for pattern builder and decomposition changes
```

## References

- [2026-11-30-pattern-builders-decomposition-design.md] — design spec
- LoopBuilder.java:29-47 — exitCondition/maxIterations overwrite
- DebateBuilder.java:38-48 — convergence/maxRounds overwrite
- ConditionalBuilder.java:27 — single-branch overwrite
- LlmDecomposition.java:122,262-283 — silent drops
- HtnExecutor.java:53-115 — missing contract evaluation
- ForwardReasoningDecomposition.java:63 — empty-agent context
- CapabilityDependencyDecomposition.java:56,138 — exception handling
- #561 — prerequisite (FailurePolicy, TerminationCondition fixes)
- #562 issue — full finding list and acceptance criteria
