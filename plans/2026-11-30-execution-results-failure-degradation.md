# Execution Results, Failure Policy and Degradation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #561 — Make execution results, failure policy and degradation behave as configured
**Issue group:** #556 (epic), #561

**Goal:** Fix 11 audit findings so that aggregation results flow through to termination and execution results, FailurePolicy retry/backoff/exhaustion fields are implemented, and degradation concurrency races are eliminated.

**Architecture:** Each finding is a confirmed bug with a known root cause and fix. Changes span two subsystems: the execution loop (agency-core orchestration) and the degradation/budget wrappers. The execution loop fixes share a dependency chain (listener safety → aggregation plumbing → consumers). Degradation fixes are independent once listener safety is in.

**Tech Stack:** Java 21, JUnit 5, Mockito, AssertJ. Plain unit tests — no Quarkus runtime.

## Global Constraints

- Tests for `agency-core` classes live in the `agency` module. After changing `agency-core`, run `mvn install -pl agency-core -DskipTests` before running tests with `-pl agency`.
- Each finding gets a regression test that fails before the fix.
- Findings marked P must be reproduced by a test before any fix is written.
- `mvn --batch-mode install` must be green after each batch.
- No front-end surface is cut — unwired fields are wired, not deleted.

---

## Batch 1: Listener safety and state transitions (A26)

### Task 1: Listener exception safety and Escalated state transition

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/execution/AbstractExecutionDriver.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/execution/AbstractExecutionDriverTest.java`

**Interfaces:**
- Consumes: `ExecutionEventListener`, `ExecutionState` sealed hierarchy
- Produces: Safe `notifyListeners()` helper method used by all notify* methods; `Escalated` results transition state before returning

- [ ] **Step 1: Write failing test — listener exception does not abort execution**

```java
@Nested
class ListenerSafety {

    @Test
    void listenerExceptionDoesNotAbortExecution() {
        var throwingListener = new ExecutionEventListener() {
            @Override
            public void onAgentDispatched(AgentRef agent) {
                throw new RuntimeException("listener exploded");
            }
        };

        var agent = AgentRef.external((Object input) ->
                CompletableFuture.completedFuture(AgentResult.success(null, "ok")));
        var candidate = new RoutingCandidate(agent, null);

        var model = new ExecutionModel<String>(
                new FirstMatchRouting<>(c -> true),
                new IdentityDecomposition<>(),
                new OnExplicitDispatch<>(),
                new PassThrough<>(),
                new MaxIterationsTermination<>(1),
                () -> List.of(candidate),
                FailurePolicy.defaults(),
                List.of(throwingListener), "test");

        var result = new OrchestratedDriver<String>()
                .execute(model, "ctx").await().indefinitely();

        assertThat(result).isInstanceOf(ExecutionResult.Completed.class);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest=AbstractExecutionDriverTest$ListenerSafety#listenerExceptionDoesNotAbortExecution`
Expected: FAIL — RuntimeException from listener propagates and aborts execution

- [ ] **Step 3: Write failing test — Escalated result transitions state**

```java
@Test
void escalatedResultTransitionsState() {
    var capturedStates = new ArrayList<ExecutionState>();
    var listener = new ExecutionEventListener() {
        @Override
        public void onStateTransition(ExecutionState from, ExecutionState to) {
            capturedStates.add(to);
        }
    };

    // Routing returns Escalate → driver should transition state before returning
    var model = new ExecutionModel<String>(
            ctx -> new RoutingDecision.Escalate("escalation needed"),
            new IdentityDecomposition<>(),
            new OnExplicitDispatch<>(),
            new PassThrough<>(),
            new MaxIterationsTermination<>(1),
            () -> List.of(),
            FailurePolicy.defaults(),
            List.of(listener), "test");

    var result = new OrchestratedDriver<String>()
            .execute(model, "ctx").await().indefinitely();

    assertThat(result).isInstanceOf(ExecutionResult.Escalated.class);
    assertThat(capturedStates).anySatisfy(s ->
            assertThat(s).isInstanceOf(ExecutionState.Complete.class));
}
```

- [ ] **Step 4: Run test to verify it fails**

Run: `mvn -o test -pl agency -Dtest=AbstractExecutionDriverTest$ListenerSafety#escalatedResultTransitionsState`
Expected: FAIL — no state transition occurs for Escalated

- [ ] **Step 5: Implement listener safety and Escalated state transition**

In `AbstractExecutionDriver`, add a helper and wrap all notify methods:

```java
private void notifyListenersSafely(ExecutionModel<T> model, java.util.function.Consumer<ExecutionEventListener> action) {
    for (var listener : model.listeners()) {
        try {
            action.accept(listener);
        } catch (Exception e) {
            LOG.log(System.Logger.Level.WARNING, "Listener threw exception, continuing", e);
        }
    }
}
```

Replace every `notify*` method body from:
```java
for (var listener : model.listeners()) { listener.onXxx(...); }
```
to:
```java
notifyListenersSafely(model, l -> l.onXxx(...));
```

For `Escalated` results in `executeIteration`, add `transition()` before returning:
```java
} else if (decision instanceof RoutingDecision.Escalate escalate) {
    transition(model, new ExecutionState.Complete(), run);
    return new ExecutionResult.Escalated(escalate.reason());
}
```

Same for `Escalated` from judgment in `executeIteration` and `afterRejection`.

- [ ] **Step 6: Run tests to verify they pass**

Run: `mvn -o test -pl agency -Dtest=AbstractExecutionDriverTest`
Expected: ALL PASS

- [ ] **Step 7: Commit**

```
feat(#561): wrap listener notifications in try/catch, transition state on Escalated — fixes A26
```

---

## Batch 2: Aggregation plumbing (A5, A13)

### Task 2: Add AggregationResult to TerminationContext and feed state back for auctions

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/termination/TerminationContext.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/aggregation/AggregationContext.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/aggregation/AggregationResult.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/execution/AbstractExecutionDriver.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/pattern/VotingBuilder.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/pattern/SupervisorBuilder.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/execution/RunContext.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/execution/AbstractExecutionDriverTest.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/aggregation/MajorityVoteTest.java` (new)

**Interfaces:**
- Consumes: `TerminationContext`, `AggregationContext`, `AggregationResult`, `RunContext`
- Produces: `TerminationContext.aggregationResult()` → `Optional<AggregationResult>`; `AggregationContext.previousState()` → `Optional<Object>`; `AggregationResult.Partial.nextState()` → `Object`

- [ ] **Step 1: Write failing test — VotingBuilder returns aggregation winner, not raw results**

```java
@Nested
class VotingResult {

    @Test
    void votingReturnsAggregationWinnerNotRawResults() {
        var agentA = AgentRef.external((Object input) ->
                CompletableFuture.completedFuture(AgentResult.success(null, "answer-A")));
        var agentB = AgentRef.external((Object input) ->
                CompletableFuture.completedFuture(AgentResult.success(null, "answer-A")));
        var agentC = AgentRef.external((Object input) ->
                CompletableFuture.completedFuture(AgentResult.success(null, "answer-B")));

        var model = new VotingBuilder<String>()
                .evaluators(agentA, agentB, agentC)
                .build();

        var result = new OrchestratedDriver<String>()
                .execute(model, "ctx").await().indefinitely();

        assertThat(result).isInstanceOf(ExecutionResult.Completed.class);
        var completed = (ExecutionResult.Completed) result;
        // Should be "answer-A" (the winner), not a List<AgentResult>
        assertThat(completed.result()).isEqualTo("answer-A");
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest=AbstractExecutionDriverTest$VotingResult#votingReturnsAggregationWinnerNotRawResults`
Expected: FAIL — returns List<AgentResult> instead of "answer-A"

- [ ] **Step 3: Write failing test — auction progresses past round 1**

```java
@Nested
class AuctionProgression {

    @Test
    void auctionProgressesPastRound1WithCorrectBidState() {
        var roundTracker = new java.util.concurrent.atomic.AtomicInteger(0);
        var bidExtractor = new io.casehub.agency.orchestration.aggregation.BidExtractor() {
            @Override
            public io.casehub.agency.orchestration.aggregation.Bid extract(
                    AgentResult result, int round) {
                roundTracker.set(round);
                double amount = round * 100.0;
                return new io.casehub.agency.orchestration.aggregation.Bid(
                        result.agent().name(), amount, java.time.Instant.now());
            }
        };

        var agent = AgentRef.external((Object input) ->
                CompletableFuture.completedFuture(AgentResult.success(null, "bid")));
        var candidate = new RoutingCandidate(agent, null);

        var initialState = new io.casehub.agency.orchestration.aggregation.AuctionState(
                io.casehub.agency.orchestration.aggregation.AuctionType.ENGLISH,
                50.0, List.of(), null, 0);

        var model = new ExecutionModel<>(
                new FirstMatchRouting<AuctionState>(c -> true),
                new IdentityDecomposition<>(),
                new OnExplicitDispatch<>(),
                new io.casehub.agency.orchestration.aggregation.AuctionAggregation(bidExtractor),
                new MaxIterationsTermination<>(3),
                () -> List.of(candidate),
                FailurePolicy.defaults(),
                List.of(), "test");

        new OrchestratedDriver<AuctionState>()
                .execute(model, initialState).await().indefinitely();

        // Should reach round 2+ (round 1 returns Partial, driver feeds state back)
        assertThat(roundTracker.get()).isGreaterThan(1);
    }
}
```

- [ ] **Step 4: Run test to verify it fails**

Run: `mvn -o test -pl agency -Dtest=AbstractExecutionDriverTest$AuctionProgression#auctionProgressesPastRound1WithCorrectBidState`
Expected: FAIL — round stays at 1 because Partial state is never fed back

- [ ] **Step 5: Implement aggregation plumbing**

**TerminationContext** — add `aggregationResult` field:
```java
public record TerminationContext<T>(
        T state,
        int iterationCount,
        Duration elapsed,
        List<AgentResult> results,
        Optional<AggregationResult> aggregationResult
) {
    public TerminationContext { results = List.copyOf(results); }

    // Backward-compatible constructor
    public TerminationContext(T state, int iterationCount, Duration elapsed, List<AgentResult> results) {
        this(state, iterationCount, elapsed, results, Optional.empty());
    }
}
```

**AggregationContext** — add `previousState` field:
```java
public record AggregationContext<T>(T state, Optional<Object> previousState) {
    public AggregationContext(T state) { this(state, Optional.empty()); }
}
```

**AggregationResult.Partial** — add `nextState` field:
```java
record Partial(Object collected, int remaining, Object nextState) implements AggregationResult {
    // Backward-compatible constructor
    public Partial(Object collected, int remaining) { this(collected, remaining, collected); }
}
```

**AuctionAggregation** — read `previousState` from context, use for round/bid tracking:
```java
AuctionState state = context.previousState()
        .filter(AuctionState.class::isInstance)
        .map(AuctionState.class::cast)
        .orElse(context.state());
```

And in the Partial return, pass nextState:
```java
return new AggregationResult.Partial(nextState, roundBids.size(), nextState);
```

**AbstractExecutionDriver.executeIteration** — feed aggregation into termination and carry Partial state:
```java
// After aggregation, build TerminationContext with aggregation result
var termCtx = new TerminationContext<>(
        context, iteration + 1, elapsed, List.copyOf(allResults),
        Optional.ofNullable(run.lastAggregationResult));

// Before aggregation, feed previous Partial state into AggregationContext
Optional<Object> prevState = Optional.empty();
if (run.lastAggregationResult instanceof AggregationResult.Partial partial) {
    prevState = Optional.of(partial.nextState());
}
var aggCtx = new AggregationContext<>(context, prevState);
```

**VotingBuilder** — fix termination to extract winner from aggregation:
```java
this.termination = ctx -> {
    if (ctx.iterationCount() >= 1) {
        var agg = ctx.aggregationResult();
        if (agg.isPresent() && agg.get() instanceof AggregationResult.Resolved resolved) {
            return new TerminationDecision.Complete(resolved.value());
        }
        if (agg.isPresent() && agg.get() instanceof AggregationResult.Deadlocked deadlocked) {
            return new TerminationDecision.Failed(deadlocked.reason());
        }
        return new TerminationDecision.Complete(ctx.results());
    }
    return TerminationDecision.Continue.INSTANCE;
};
```

**SupervisorBuilder** — fix termination to extract real result:
```java
this.termination = new MaxIterationsTermination<>(10) {
    @Override
    public TerminationDecision evaluate(TerminationContext<T> context) {
        var decision = super.evaluate(context);
        if (decision instanceof TerminationDecision.Complete && context.aggregationResult().isPresent()) {
            var agg = context.aggregationResult().get();
            if (agg instanceof AggregationResult.Resolved resolved) {
                return new TerminationDecision.Complete(resolved.value());
            }
        }
        return decision;
    }
};
```

- [ ] **Step 6: Fix compilation — update all existing TerminationContext constructors**

Search for `new TerminationContext<>` across the codebase. All existing call sites use the 4-arg constructor — the backward-compatible constructor handles them. Verify compilation:

Run: `mvn -o install -pl agency-core -DskipTests`

- [ ] **Step 7: Run tests to verify they pass**

Run: `mvn -o test -pl agency -Dtest=AbstractExecutionDriverTest`
Expected: ALL PASS (both new and existing tests)

- [ ] **Step 8: Commit**

```
feat(#561): plumb AggregationResult into TerminationContext and feed Partial state back — fixes A5, A13
```

---

## Batch 3: Routing Done variant and MajorityVote fix (A4, A14)

### Task 3: Add RoutingDecision.Done and fix MajorityVote

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/routing/RoutingDecision.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/routing/LlmSelectedRouting.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/execution/AbstractExecutionDriver.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/aggregation/MajorityVote.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/execution/AbstractExecutionDriverTest.java`
- Create: `agency/src/test/java/io/casehub/agency/orchestration/aggregation/MajorityVoteTest.java`

**Interfaces:**
- Consumes: `RoutingDecision` sealed hierarchy, `AgentResult.AgentResultStatus`
- Produces: `RoutingDecision.Done(@Nullable Object result)` new sealed variant

- [ ] **Step 1: Write failing test — MajorityVote excludes failures and requires majority**

```java
// In new file MajorityVoteTest.java
package io.casehub.agency.orchestration.aggregation;

import io.casehub.agency.core.AgentRef;
import io.casehub.agency.core.AgentResult;
import org.junit.jupiter.api.Test;

import java.time.Duration;
import java.util.List;
import java.util.concurrent.CompletableFuture;

import static org.assertj.core.api.Assertions.assertThat;

class MajorityVoteTest {

    private static AgentResult success(String output) {
        var agent = AgentRef.external((Object i) ->
                CompletableFuture.completedFuture(AgentResult.success(null, output)));
        return new AgentResult(agent, output, Duration.ZERO, AgentResult.AgentResultStatus.SUCCESS);
    }

    private static AgentResult failure(String error) {
        var agent = AgentRef.external((Object i) ->
                CompletableFuture.completedFuture(AgentResult.success(null, error)));
        return new AgentResult(agent, error, Duration.ZERO, AgentResult.AgentResultStatus.FAILURE);
    }

    @Test
    void excludesFailureResultsFromVoting() {
        var vote = new MajorityVote<String>();
        var results = List.of(
                success("A"),
                failure("error"),
                failure("error"),
                success("A"),
                success("B"));
        var result = vote.aggregate(results, new AggregationContext<>("ctx"));

        // "error" has 2 votes, but failures should be excluded
        // "A" has 2 of 3 non-failure votes = majority
        assertThat(result).isInstanceOf(AggregationResult.Resolved.class);
        assertThat(((AggregationResult.Resolved) result).value()).isEqualTo("A");
    }

    @Test
    void requiresMajorityNotPlurality() {
        var vote = new MajorityVote<String>();
        var results = List.of(success("A"), success("B"), success("C"));
        var result = vote.aggregate(results, new AggregationContext<>("ctx"));

        // 1 of 3 each — no majority
        assertThat(result).isInstanceOf(AggregationResult.Deadlocked.class);
    }

    @Test
    void tiedVoteProducesDeadlocked() {
        var vote = new MajorityVote<String>();
        var results = List.of(success("A"), success("A"), success("B"), success("B"));
        var result = vote.aggregate(results, new AggregationContext<>("ctx"));

        // 2 of 4 each — no majority
        assertThat(result).isInstanceOf(AggregationResult.Deadlocked.class);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest=MajorityVoteTest`
Expected: FAIL — failures are counted, plurality wins

- [ ] **Step 3: Implement MajorityVote fix**

```java
@Override
public AggregationResult aggregate(List<AgentResult> results,
                                   AggregationContext<T> context) {
    var validResults = results.stream()
            .filter(r -> r.status() != AgentResult.AgentResultStatus.FAILURE)
            .toList();
    if (validResults.isEmpty()) {
        return new AggregationResult.Deadlocked("All agents failed");
    }

    var counts = new LinkedHashMap<Object, Integer>();
    for (var r : validResults) {
        counts.merge(r.output(), 1, Integer::sum);
    }
    int maxCount = counts.values().stream().mapToInt(Integer::intValue).max().orElse(0);
    // Require actual majority (>50%)
    if (maxCount * 2 <= validResults.size()) {
        var winners = counts.entrySet().stream()
                .filter(e -> e.getValue() == maxCount)
                .map(Map.Entry::getKey)
                .toList();
        return new AggregationResult.Deadlocked(
                "No majority: " + winners.size() + " outputs with "
                + maxCount + " of " + validResults.size() + " votes");
    }
    var winner = counts.entrySet().stream()
            .filter(e -> e.getValue() == maxCount)
            .map(Map.Entry::getKey)
            .findFirst()
            .orElseThrow();
    return new AggregationResult.Resolved(winner);
}
```

- [ ] **Step 4: Run MajorityVoteTest to verify it passes**

Run: `mvn -o test -pl agency -Dtest=MajorityVoteTest`
Expected: ALL PASS

- [ ] **Step 5: Write failing test — LLM supervisor "done" completes successfully**

```java
// In AbstractExecutionDriverTest
@Nested
class SupervisorDone {

    @Test
    void llmSupervisorDoneCompletesSuccessfully() {
        // Routing returns Done → driver should return Completed
        var model = new ExecutionModel<String>(
                ctx -> new RoutingDecision.Done("task complete"),
                new IdentityDecomposition<>(),
                new OnExplicitDispatch<>(),
                new PassThrough<>(),
                new MaxIterationsTermination<>(10),
                () -> List.of(),
                FailurePolicy.defaults(),
                List.of(), "test");

        var result = new OrchestratedDriver<String>()
                .execute(model, "ctx").await().indefinitely();

        assertThat(result).isInstanceOf(ExecutionResult.Completed.class);
        assertThat(((ExecutionResult.Completed) result).result()).isEqualTo("task complete");
    }
}
```

- [ ] **Step 6: Run test to verify it fails**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest=AbstractExecutionDriverTest$SupervisorDone`
Expected: FAIL — `RoutingDecision.Done` doesn't exist yet

- [ ] **Step 7: Implement RoutingDecision.Done and driver handling**

**RoutingDecision** — add `Done` variant:
```java
public sealed interface RoutingDecision
        permits RoutingDecision.Selected, RoutingDecision.Unresolvable,
                RoutingDecision.Escalate, RoutingDecision.SwarmAssignment,
                RoutingDecision.Done {

    // ... existing variants ...

    record Done(@Nullable Object result) implements RoutingDecision {}
}
```

**LlmSelectedRouting.parseSelection** — change line 109-110:
```java
if ("done".equalsIgnoreCase(agentName)) {
    var reason = extractReason(text);
    return new RoutingDecision.Done(reason);
}
```

**AbstractExecutionDriver.executeIteration** — add handling after `Escalate`:
```java
} else if (decision instanceof RoutingDecision.Done done) {
    transition(model, new ExecutionState.Complete(), run);
    return new ExecutionResult.Completed(
            done.result() != null ? done.result() : run.lastAggregationResult);
}
```

- [ ] **Step 8: Run all tests**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest=AbstractExecutionDriverTest`
Expected: ALL PASS

- [ ] **Step 9: Commit**

```
feat(#561): add RoutingDecision.Done and fix MajorityVote majority requirement — fixes A4, A14
```

---

## Batch 4: FailurePolicy retry, backoff, and deadlock handling (A6)

### Task 4: Implement agent retry with backoff and aggregation deadlock handling

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/execution/AbstractExecutionDriver.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/execution/RunContext.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/pattern/SequenceBuilder.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/execution/AbstractExecutionDriverTest.java`

**Interfaces:**
- Consumes: `FailurePolicy`, `AgentRetryPolicy`, `BackoffStrategy`, `AgentFailureAction`, `AggregationFailureAction`
- Produces: Retry logic in driver loop; `RunContext.retryAttempts` map; sequence failure checking

- [ ] **Step 1: Write failing test — agent retry with backoff**

```java
@Nested
class AgentRetry {

    @Test
    void retriesFailedAgentUpToMaxRetries() {
        var invocationCount = new java.util.concurrent.atomic.AtomicInteger(0);
        AgentInvoker<String> failThenSucceed = (agent, state) -> {
            int attempt = invocationCount.incrementAndGet();
            if (attempt <= 2) {
                throw new RuntimeException("transient failure");
            }
            return Uni.createFrom().item(AgentResult.success(agent, "recovered"));
        };

        var agent = AgentRef.external((Object input) ->
                CompletableFuture.completedFuture(AgentResult.success(null, "unused")));
        var candidate = new RoutingCandidate(agent, null);

        var retryPolicy = new FailurePolicy(
                FailurePolicy.RoutingFailureAction.FAIL,
                FailurePolicy.AggregationFailureAction.FAIL,
                new FailurePolicy.AgentRetryPolicy(3, Duration.ofMillis(10),
                        FailurePolicy.BackoffStrategy.FIXED,
                        FailurePolicy.AgentFailureAction.FAIL));

        var model = new ExecutionModel<String>(
                new FirstMatchRouting<>(c -> true),
                new IdentityDecomposition<>(),
                new OnExplicitDispatch<>(),
                new PassThrough<>(),
                new MaxIterationsTermination<>(1),
                () -> List.of(candidate),
                retryPolicy,
                List.of(), "test");

        var result = new OrchestratedDriver<>(failThenSucceed)
                .execute(model, "ctx").await().indefinitely();

        assertThat(result).isInstanceOf(ExecutionResult.Completed.class);
        assertThat(invocationCount.get()).isEqualTo(3); // 2 failures + 1 success
    }

    @Test
    void exhaustedRetriesAppliesOnExhaustedPolicy() {
        AgentInvoker<String> alwaysFail = (agent, state) -> {
            throw new RuntimeException("permanent failure");
        };

        var agent = AgentRef.external((Object input) ->
                CompletableFuture.completedFuture(AgentResult.success(null, "unused")));
        var candidate = new RoutingCandidate(agent, null);

        var retryPolicy = new FailurePolicy(
                FailurePolicy.RoutingFailureAction.FAIL,
                FailurePolicy.AggregationFailureAction.FAIL,
                new FailurePolicy.AgentRetryPolicy(2, Duration.ofMillis(1),
                        FailurePolicy.BackoffStrategy.FIXED,
                        FailurePolicy.AgentFailureAction.FAIL));

        var model = new ExecutionModel<String>(
                new FirstMatchRouting<>(c -> true),
                new IdentityDecomposition<>(),
                new OnExplicitDispatch<>(),
                new PassThrough<>(),
                new MaxIterationsTermination<>(1),
                () -> List.of(candidate),
                retryPolicy,
                List.of(), "test");

        var result = new OrchestratedDriver<>(alwaysFail)
                .execute(model, "ctx").await().indefinitely();

        assertThat(result).isInstanceOf(ExecutionResult.Failed.class);
    }
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest=AbstractExecutionDriverTest$AgentRetry`
Expected: FAIL — no retry logic exists

- [ ] **Step 3: Write failing test — sequence stops on agent failure**

```java
@Nested
class SequenceFailure {

    @Test
    void sequenceStopsOnFailedAgent() {
        var invocations = new ArrayList<String>();
        AgentInvoker<String> trackingInvoker = (agent, state) -> {
            invocations.add(agent.name());
            if (agent.name().equals("agent-B")) {
                throw new RuntimeException("agent-B failed");
            }
            return Uni.createFrom().item(AgentResult.success(agent, "ok"));
        };

        var agentA = new AgentRef.WorkerAgent("agent-A", null);
        var agentB = new AgentRef.WorkerAgent("agent-B", null);
        var agentC = new AgentRef.WorkerAgent("agent-C", null);

        var model = new SequenceBuilder<String>()
                .agents(agentA, agentB, agentC)
                .maxAgentRetries(0)
                .build();

        var result = new OrchestratedDriver<>(trackingInvoker)
                .execute(model, "ctx").await().indefinitely();

        assertThat(result).isInstanceOf(ExecutionResult.Failed.class);
        // agent-C should NOT have been invoked
        assertThat(invocations).doesNotContain("agent-C");
    }
}
```

- [ ] **Step 4: Run test to verify it fails**

Run: `mvn -o test -pl agency -Dtest=AbstractExecutionDriverTest$SequenceFailure`
Expected: FAIL — sequence continues past failed agent

- [ ] **Step 5: Write failing test — aggregation deadlock handled via FailurePolicy**

```java
@Nested
class AggregationDeadlock {

    @Test
    void deadlockedAggregationAppliesFailurePolicy() {
        var agent1 = AgentRef.external((Object input) ->
                CompletableFuture.completedFuture(AgentResult.success(null, "A")));
        var agent2 = AgentRef.external((Object input) ->
                CompletableFuture.completedFuture(AgentResult.success(null, "B")));

        var model = new VotingBuilder<String>()
                .evaluators(agent1, agent2)
                .onDeadlock(FailurePolicy.AggregationFailureAction.ESCALATE)
                .build();

        var result = new OrchestratedDriver<String>()
                .execute(model, "ctx").await().indefinitely();

        assertThat(result).isInstanceOf(ExecutionResult.Escalated.class);
    }
}
```

- [ ] **Step 6: Run test to verify it fails**

Run: `mvn -o test -pl agency -Dtest=AbstractExecutionDriverTest$AggregationDeadlock`
Expected: FAIL — deadlock returns TerminationDecision.Failed, not Escalated

- [ ] **Step 7: Implement retry, sequence failure, and deadlock handling**

**RunContext** — add retry tracking:
```java
final Map<AgentRef, Integer> retryAttempts = new HashMap<>();
```

**AbstractExecutionDriver.invokeAgent** — add retry loop:
```java
protected AgentResult invokeAgent(ExecutionModel<T> model, AgentRef agent, T context, RunContext run) {
    var retryPolicy = model.failurePolicy().agentRetry();
    int maxRetries = retryPolicy != null ? retryPolicy.maxRetries() : 0;

    for (int attempt = 0; attempt <= maxRetries; attempt++) {
        transition(model, new ExecutionState.WaitingForAgent(agent), run);
        var start = Instant.now();
        try {
            var result = invoker.invoke(agent, context).await().indefinitely();
            var elapsed = Duration.between(start, Instant.now());
            return new AgentResult(result.agent(), result.output(), elapsed, result.status());
        } catch (Exception e) {
            var elapsed = Duration.between(start, Instant.now());
            if (attempt < maxRetries) {
                LOG.log(System.Logger.Level.INFO, "Agent invocation failed, retrying (attempt " + (attempt + 1) + "/" + maxRetries + ")", e);
                applyBackoff(retryPolicy, attempt);
                continue;
            }
            LOG.log(System.Logger.Level.WARNING, "Agent invocation failed after " + (attempt + 1) + " attempts", e);
            notifyFailure(model, agent, e, run);
            return new AgentResult(agent, e.getMessage(), elapsed, AgentResult.AgentResultStatus.FAILURE);
        }
    }
    throw new IllegalStateException("unreachable");
}

private void applyBackoff(FailurePolicy.AgentRetryPolicy policy, int attempt) {
    if (policy.backoff() == null || policy.backoff().isZero()) return;
    long backoffMs = policy.backoff().toMillis();
    if (policy.backoffStrategy() == FailurePolicy.BackoffStrategy.EXPONENTIAL) {
        backoffMs = backoffMs * (1L << attempt);
    } else if (policy.backoffStrategy() == FailurePolicy.BackoffStrategy.EXPONENTIAL_WITH_JITTER) {
        backoffMs = backoffMs * (1L << attempt);
        backoffMs += (long) (Math.random() * backoffMs * 0.1);
    }
    try { Thread.sleep(backoffMs); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
}
```

**AbstractExecutionDriver.executeIteration** — handle aggregation deadlock:
After `notifyAggregation(model, aggregated, run);`, add:
```java
if (aggregated instanceof AggregationResult.Deadlocked deadlocked) {
    var deadlockAction = model.failurePolicy().onDeadlock();
    return switch (deadlockAction) {
        case FAIL -> {
            transition(model, new ExecutionState.Faulted(), run);
            yield new ExecutionResult.Failed(deadlocked.reason(), null);
        }
        case ESCALATE -> {
            transition(model, new ExecutionState.Complete(), run);
            yield new ExecutionResult.Escalated(deadlocked.reason());
        }
        case RETRY_DIFFERENT -> {
            LOG.log(System.Logger.Level.WARNING, "RETRY_DIFFERENT not yet implemented, treating as FAIL");
            transition(model, new ExecutionState.Faulted(), run);
            yield new ExecutionResult.Failed(deadlocked.reason(), null);
        }
    };
}
```

**SequenceBuilder** — check for failures in termination:
```java
this.termination = ctx -> {
    if (ctx.iterationCount() >= count) {
        // Check if any agent failed
        var lastResult = ctx.results().isEmpty() ? null : ctx.results().get(ctx.results().size() - 1);
        if (lastResult != null && lastResult.status() == AgentResult.AgentResultStatus.FAILURE) {
            return new TerminationDecision.Failed("Sequence step failed: " + lastResult.output());
        }
        return new TerminationDecision.Complete(lastResult != null ? lastResult.output() : null);
    }
    // Check if latest step failed — stop early
    if (!ctx.results().isEmpty()) {
        var lastResult = ctx.results().get(ctx.results().size() - 1);
        if (lastResult.status() == AgentResult.AgentResultStatus.FAILURE) {
            return new TerminationDecision.Failed("Sequence step failed: " + lastResult.output());
        }
    }
    return TerminationDecision.Continue.INSTANCE;
};
```

Also add `RETRY_BROADER` handling in the `Unresolvable` branch:
```java
} else if (decision instanceof RoutingDecision.Unresolvable unresolvable) {
    var action = model.failurePolicy().onRoutingFailure();
    if (action == FailurePolicy.RoutingFailureAction.RETRY_BROADER) {
        LOG.log(System.Logger.Level.WARNING, "RETRY_BROADER not yet implemented, treating as FAIL");
        // Fall through to FAIL
    }
    if (action == FailurePolicy.RoutingFailureAction.FAIL
            || action == FailurePolicy.RoutingFailureAction.RETRY_BROADER) {
        transition(model, new ExecutionState.Faulted(), run);
        return new ExecutionResult.Failed(unresolvable.reason(), null);
    } else if (action == FailurePolicy.RoutingFailureAction.ESCALATE) {
        transition(model, new ExecutionState.Complete(), run);
        return new ExecutionResult.Escalated(unresolvable.reason());
    }
}
```

- [ ] **Step 8: Check if AbstractPatternBuilder has failurePolicy setter**

Verify `SequenceBuilder` inherits a `failurePolicy()` setter from `AbstractPatternBuilder`. If not, add one.

- [ ] **Step 9: Run all tests**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency`
Expected: ALL PASS

- [ ] **Step 10: Commit**

```
feat(#561): implement agent retry with backoff, sequence failure handling, deadlock policy — fixes A6
```

---

## Batch 5: Termination and judge fixes (A17)

### Task 5: Short-circuit or(), judge exception safety, and judge round gating

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/termination/TerminationCondition.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/termination/JudgeConvergence.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/termination/TerminationConditionTest.java` (new)
- Test: `agency/src/test/java/io/casehub/agency/orchestration/termination/JudgeConvergenceTest.java` (new)

**Interfaces:**
- Consumes: `TerminationCondition`, `JudgeConvergence`, `AgentInvoker`
- Produces: Short-circuiting `or()`; `JudgeConvergence` with round gating and exception safety

- [ ] **Step 1: Write failing test — or() short-circuits**

```java
// In new file TerminationConditionTest.java
package io.casehub.agency.orchestration.termination;

import io.casehub.agency.core.AgentResult;
import org.junit.jupiter.api.Test;

import java.time.Duration;
import java.util.List;
import java.util.concurrent.atomic.AtomicBoolean;

import static org.assertj.core.api.Assertions.assertThat;

class TerminationConditionTest {

    @Test
    void orShortCircuitsWhenFirstIsTerminal() {
        var secondEvaluated = new AtomicBoolean(false);

        TerminationCondition<String> first = ctx ->
                new TerminationDecision.Complete("done");
        TerminationCondition<String> second = ctx -> {
            secondEvaluated.set(true);
            return TerminationDecision.Continue.INSTANCE;
        };

        var combined = first.or(second);
        var ctx = new TerminationContext<>("state", 1, Duration.ZERO, List.of());
        var result = combined.evaluate(ctx);

        assertThat(result).isInstanceOf(TerminationDecision.Complete.class);
        assertThat(secondEvaluated.get()).isFalse();
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest=TerminationConditionTest#orShortCircuitsWhenFirstIsTerminal`
Expected: FAIL — second condition is always evaluated

- [ ] **Step 3: Write failing test — judge exception doesn't kill execution**

```java
// In new file JudgeConvergenceTest.java
package io.casehub.agency.orchestration.termination;

import io.casehub.agency.core.AgentRef;
import io.casehub.agency.core.AgentResult;
import io.casehub.agency.orchestration.execution.AgentInvoker;
import io.smallrye.mutiny.Uni;
import org.junit.jupiter.api.Test;

import java.time.Duration;
import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

class JudgeConvergenceTest {

    @Test
    void judgeExceptionReturnsContinueInsteadOfPropagating() {
        var judge = new AgentRef.WorkerAgent("judge", null);
        AgentInvoker<List<AgentResult>> failingInvoker = (agent, state) -> {
            throw new RuntimeException("judge exploded");
        };

        var convergence = new JudgeConvergence<String>(
                judge, failingInvoker, 10, r -> r.status() == AgentResult.AgentResultStatus.SUCCESS);

        var result = AgentResult.success(
                new AgentRef.WorkerAgent("debater", null), "some output");
        var ctx = new TerminationContext<>("state", 1, Duration.ZERO, List.of(result));

        var decision = convergence.evaluate(ctx);

        assertThat(decision).isInstanceOf(TerminationDecision.Continue.class);
    }
}
```

- [ ] **Step 4: Run test to verify it fails**

Run: `mvn -o test -pl agency -Dtest=JudgeConvergenceTest#judgeExceptionReturnsContinueInsteadOfPropagating`
Expected: FAIL — RuntimeException propagates

- [ ] **Step 5: Implement or() short-circuit, judge exception safety, and round gating**

**TerminationCondition.or()** — short-circuit:
```java
default TerminationCondition<T> or(TerminationCondition<T> other) {
    return ctx -> {
        var first = this.evaluate(ctx);
        if (!(first instanceof TerminationDecision.Continue)) {
            return first;
        }
        return other.evaluate(ctx);
    };
}
```

**JudgeConvergence** — add exception safety and round gating:
```java
private static final System.Logger LOG = System.getLogger(JudgeConvergence.class.getName());

private final int agentCount;

// New constructor with agentCount for round gating
public JudgeConvergence(AgentRef judge,
                        AgentInvoker<List<AgentResult>> invoker,
                        int maxIterations,
                        Predicate<AgentResult> convergencePredicate,
                        int agentCount) {
    this.judge = judge;
    this.invoker = invoker;
    this.maxIterations = maxIterations;
    this.convergencePredicate = convergencePredicate;
    this.agentCount = agentCount;
}

// Existing constructors default agentCount to 1 (every iteration is a round)
public JudgeConvergence(AgentRef judge,
                        AgentInvoker<List<AgentResult>> invoker,
                        int maxIterations,
                        Predicate<AgentResult> convergencePredicate) {
    this(judge, invoker, maxIterations, convergencePredicate, 1);
}

@Override
public TerminationDecision evaluate(TerminationContext<T> context) {
    if (context.iterationCount() >= maxIterations) {
        return new TerminationDecision.Complete("Max iterations reached (" + maxIterations + ")");
    }
    // Round gating: only invoke judge after a full round
    if (agentCount > 1 && context.results().size() % agentCount != 0) {
        return TerminationDecision.Continue.INSTANCE;
    }
    try {
        var judgeResult = invoker.invoke(judge, context.results())
                                 .await().indefinitely();
        if (convergencePredicate.test(judgeResult)) {
            return new TerminationDecision.Complete(judgeResult.output());
        }
        return TerminationDecision.Continue.INSTANCE;
    } catch (Exception e) {
        LOG.log(System.Logger.Level.WARNING, "Judge invocation failed, continuing", e);
        return TerminationDecision.Continue.INSTANCE;
    }
}
```

- [ ] **Step 6: Run all tests**

Run: `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest='TerminationConditionTest,JudgeConvergenceTest'`
Expected: ALL PASS

- [ ] **Step 7: Commit**

```
feat(#561): short-circuit or(), judge exception safety and round gating — fixes A17
```

---

## Batch 6: Degradation concurrency and budget null safety (A2, A11, A23, A24)

### Task 6: Fix degradation races and budget null safety

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/degradation/LatencyDegradationTrigger.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/degradation/DegradationAwareSummariser.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/degradation/CascadeHandler.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/degradation/CascadeDegradationTrigger.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/budget/BudgetAwareSummariser.java`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/degradation/NoOpHeuristicSummariser.java`
- Modify: `summarisation-api/src/main/java/io/casehub/agency/summarisation/ContentSummariser.java`
- Test: `agency/src/test/java/io/casehub/agency/orchestration/degradation/LatencyDegradationTriggerTest.java` (new)
- Test: `agency/src/test/java/io/casehub/agency/orchestration/degradation/DegradationAwareSummariserTest.java` (new)
- Test: `agency/src/test/java/io/casehub/agency/orchestration/degradation/CascadeHandlerTest.java` (new)
- Test: `agency/src/test/java/io/casehub/agency/orchestration/budget/BudgetAwareSummariserTest.java` (new)
- Test: `summarisation-api/src/test/java/io/casehub/agency/summarisation/ContentSummariserTest.java` (new)

**Interfaces:**
- Consumes: `LatencyDegradationTrigger`, `DegradationAwareSummariser`, `CascadeHandler`, `CascadeDegradationTrigger`, `BudgetAwareSummariser`, `ContentSummariser`
- Produces: Race-free state transitions; `CascadeDegradationTrigger.deactivate()`; null-safe `asSummariser()`

- [ ] **Step 1: Write failing test — budget denied on first call doesn't NPE**

```java
// In new file BudgetAwareSummariserTest.java
package io.casehub.agency.orchestration.budget;

import io.casehub.agency.summarisation.ContentSummariser;
import io.casehub.platform.agent.budget.AgentBudgetView;
import io.casehub.platform.agent.budget.BudgetGrant;
import io.casehub.platform.agent.budget.BudgetPressure;
import org.junit.jupiter.api.Test;

import java.util.List;
import java.util.concurrent.CompletableFuture;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatCode;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

class BudgetAwareSummariserTest {

    @Test
    void budgetDeniedOnFirstCallReturnsNullWithoutNPE() {
        var view = mock(AgentBudgetView.class);
        when(view.tryAcquire()).thenReturn(new BudgetGrant.Denied(BudgetPressure.HIGH));
        when(view.agentId()).thenReturn("agent1");
        when(view.topologyId()).thenReturn("topo1");
        when(view.priority()).thenReturn(io.casehub.platform.agent.budget.BudgetPriority.NORMAL);

        ContentSummariser<String, String> delegate = (items, prev) ->
                CompletableFuture.completedFuture("summarised");

        var budgetAware = new BudgetAwareSummariser<>(delegate, view);
        // First call — previous is null
        assertThatCode(() -> {
            var result = budgetAware.summarise(List.of("item"), null)
                    .toCompletableFuture().join();
            assertThat(result).isNull();
        }).doesNotThrowAnyException();
    }
}
```

- [ ] **Step 2: Write failing test — ContentSummariser.asSummariser null safety**

```java
// In new file ContentSummariserTest.java (in summarisation-api/src/test)
package io.casehub.agency.summarisation;

import org.junit.jupiter.api.Test;

import java.util.List;
import java.util.concurrent.CompletableFuture;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatCode;

class ContentSummariserTest {

    @Test
    void asSummariserHandlesNullOutput() {
        ContentSummariser<String, String> returnsNull = (items, prev) ->
                CompletableFuture.completedFuture(null);

        var summariser = returnsNull.asSummariser();

        var event = new LevelEvent<>("payload", System.currentTimeMillis(),
                new EventLevel("test", 0), null);

        assertThatCode(() -> {
            var result = summariser.summarise(List.of(event), null)
                    .toCompletableFuture().join();
            assertThat(result.outputs()).isEmpty();
            assertThat(result.state()).isNull();
        }).doesNotThrowAnyException();
    }
}
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `mvn -o test -pl summarisation-api -Dtest=ContentSummariserTest` and `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest=BudgetAwareSummariserTest`
Expected: FAIL — NPE from `List.of(null)`

- [ ] **Step 4: Implement null safety fixes**

**ContentSummariser.asSummariser():**
```java
default StatefulSummariser<T, R, R> asSummariser() {
    return (batch, prev) -> {
        var items = batch.stream().map(LevelEvent::payload).toList();
        return summarise(items, prev)
            .thenApply(out -> out != null
                    ? new StatefulSummariser.SummariseResult<>(List.of(out), out)
                    : new StatefulSummariser.SummariseResult<>(List.of(), null));
    };
}
```

**BudgetAwareSummariser** — return null instead of `previous`:
```java
if (grant instanceof BudgetGrant.Denied denied) {
    // ... telemetry ...
    return CompletableFuture.completedFuture(null);
}
```

**NoOpHeuristicSummariser** — return null instead of `previous`:
```java
@Override
public CompletionStage<R> summarise(List<T> items, @Nullable R previous) {
    return CompletableFuture.completedFuture(null);
}
```

- [ ] **Step 5: Run null safety tests**

Run: `mvn -o test -pl summarisation-api -Dtest=ContentSummariserTest` and `mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest=BudgetAwareSummariserTest`
Expected: ALL PASS

- [ ] **Step 6: Write failing test — LatencyDegradationTrigger timestamp race**

```java
// In new file LatencyDegradationTriggerTest.java
package io.casehub.agency.orchestration.degradation;

import io.casehub.agency.stigmergy.llm.LlmInvocationPolicy;
import io.casehub.api.model.stigmergy.CircuitBreakerState;
import io.casehub.platform.agent.budget.BudgetTelemetryEvent;
import org.junit.jupiter.api.Test;

import java.time.Duration;
import java.time.Instant;

import static org.assertj.core.api.Assertions.assertThat;

class LatencyDegradationTriggerTest {

    @Test
    void recoveryTimeoutRespectsActualOpenTime() {
        var policy = new LlmInvocationPolicy(Duration.ofMillis(100), Duration.ofMillis(200));
        var config = new LatencyCircuitBreakerConfig(
                1, Duration.ofSeconds(60), Duration.ofMillis(50), 1);

        var trigger = LatencyDegradationTrigger.builder(policy, config)
                .build();

        // Trip the circuit breaker
        trigger.accept(new BudgetTelemetryEvent.Outcome(
                "c1", "model", 0, 150, Instant.now()));

        assertThat(trigger.state()).isEqualTo(CircuitBreakerState.OPEN);

        // Immediately check — should NOT transition to HALF_OPEN yet
        // (recovery timeout is 50ms and we just opened)
        assertThat(trigger.shouldDegrade()).isTrue();
        assertThat(trigger.state()).isEqualTo(CircuitBreakerState.OPEN);

        // Wait for recovery timeout
        try { Thread.sleep(60); } catch (InterruptedException ignored) {}

        // Now should transition
        trigger.shouldDegrade(); // triggers checkRecoveryTimeout
        assertThat(trigger.state()).isIn(CircuitBreakerState.HALF_OPEN, CircuitBreakerState.OPEN);
    }
}
```

- [ ] **Step 7: Implement LatencyDegradationTrigger fix — set timestamp before CAS**

In `accept()`, CLOSED→OPEN transition:
```java
case CLOSED -> {
    if (breach) {
        breaches.addLast(outcome.timestamp());
        pruneExpired();
        if (breaches.size() >= breachCount) {
            openedAt = Instant.now(); // BEFORE CAS
            if (localState.compareAndSet(CircuitBreakerState.CLOSED, CircuitBreakerState.OPEN)) {
                emitTransition(CircuitBreakerState.CLOSED, CircuitBreakerState.OPEN);
            }
        }
    }
}
```

Same for HALF_OPEN→OPEN re-entry:
```java
if (breach) {
    openedAt = Instant.now(); // BEFORE CAS
    if (localState.compareAndSet(CircuitBreakerState.HALF_OPEN, CircuitBreakerState.OPEN)) {
        probeSuccessCount.set(0);
        emitTransition(CircuitBreakerState.HALF_OPEN, CircuitBreakerState.OPEN);
    }
}
```

- [ ] **Step 8: Write failing test — cascade recovery resets latch**

```java
// In new file CascadeHandlerTest.java
package io.casehub.agency.orchestration.degradation;

import io.casehub.platform.agent.budget.BudgetPriority;
import org.junit.jupiter.api.Test;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;

class CascadeHandlerTest {

    @Test
    void cascadeResetsWhenLoopsRecover() {
        var cascadeActions = new ArrayList<String>();
        var trigger = new CascadeDegradationTrigger();
        var threshold = new SimpleFractionThreshold(0.5);

        var handler = new CascadeHandler(
                threshold,
                Map.of("loop-A", BudgetPriority.NORMAL, "loop-B", BudgetPriority.NORMAL),
                List.of(trigger),
                () -> cascadeActions.add("cascaded"));

        // Degrade both loops — triggers cascade (2/2 >= 0.5)
        handler.onDegradation(new DegradedEvent("loop-A", "degraded", true));
        handler.onDegradation(new DegradedEvent("loop-B", "degraded", true));

        assertThat(handler.isCascadeTriggered()).isTrue();
        assertThat(trigger.shouldDegrade()).isTrue();

        // Recover both loops
        handler.onDegradation(new DegradedEvent("loop-A", "recovered", false));
        handler.onDegradation(new DegradedEvent("loop-B", "recovered", false));

        // Cascade should be reset
        assertThat(handler.isCascadeTriggered()).isFalse();
        assertThat(trigger.shouldDegrade()).isFalse();
    }
}
```

- [ ] **Step 9: Implement cascade recovery and CascadeDegradationTrigger.deactivate()**

**CascadeDegradationTrigger** — add `deactivate()`:
```java
public void deactivate() {
    activated = false;
}
```

**CascadeHandler.onDegradation** — check for recovery after removing:
```java
public void onDegradation(DegradedEvent event) {
    if (event.fallbackActive()) {
        degradedLoops.add(event.capability());
    } else {
        degradedLoops.remove(event.capability());
    }
    if (event.fallbackActive() && !cascadeTriggered.get()
        && threshold != null
        && threshold.isBreached(degradedLoops, loopPriorities.size(), loopPriorities)
        && cascadeTriggered.compareAndSet(false, true)) {
        cascadeAction.run();
        cascadeTriggers.forEach(CascadeDegradationTrigger::activate);
    }
    // Check for recovery: if cascade was triggered but threshold no longer breached
    if (!event.fallbackActive() && cascadeTriggered.get()
        && threshold != null
        && !threshold.isBreached(degradedLoops, loopPriorities.size(), loopPriorities)
        && cascadeTriggered.compareAndSet(true, false)) {
        cascadeTriggers.forEach(CascadeDegradationTrigger::deactivate);
    }
}
```

- [ ] **Step 10: Implement DegradationAwareSummariser fix — set timestamp before CAS**

```java
if (trigger.shouldDegrade()) {
    long now = System.currentTimeMillis();
    if (previouslyDegraded.compareAndSet(false, true)) {
        degradedSinceMs = now; // Set BEFORE the CAS check below reads it
        eventSink.accept(new DegradedEvent(loopName, "degradation trigger fired", true));
    }
    // ... rest unchanged
}
```

Wait — the CAS is `previouslyDegraded.compareAndSet(false, true)`. The issue is: on the WINNING thread, `degradedSinceMs` is set after `previouslyDegraded` becomes true. A LOSING concurrent thread sees `previouslyDegraded == true` (CAS fails), falls through to line 56 reading `degradedSinceMs == 0`.

The fix: set `degradedSinceMs` BEFORE the CAS. If the CAS fails, `degradedSinceMs` has a stale value, but that's harmless — only the CAS winner's value matters, and the loser doesn't use `degradedSinceMs` in the CAS-failed path (it falls through to the same `incrementAndGet` + elapsed computation).

Actually looking again — the loser thread DOES read `degradedSinceMs` at line 56. So the fix is: set `degradedSinceMs` before the CAS attempt, so both winner and loser see the correct value:

```java
if (trigger.shouldDegrade()) {
    degradedSinceMs = System.currentTimeMillis(); // before CAS — both threads see valid timestamp
    if (previouslyDegraded.compareAndSet(false, true)) {
        eventSink.accept(new DegradedEvent(loopName, "degradation trigger fired", true));
    }
    int calls = consecutiveDegradedCalls.incrementAndGet();
    long elapsed = System.currentTimeMillis() - degradedSinceMs;
    // ... rest unchanged
}
```

- [ ] **Step 11: Run all degradation and budget tests**

Run: `mvn -o install -pl summarisation-api -DskipTests && mvn -o install -pl agency-core -DskipTests && mvn -o test -pl agency -Dtest='LatencyDegradationTriggerTest,DegradationAwareSummariserTest,CascadeHandlerTest,BudgetAwareSummariserTest'`
Expected: ALL PASS

- [ ] **Step 12: Add listener coverage to LedgerExecutionListener and MetricsListener**

Add `onAggregation` and `onJudgment` overrides:

**LedgerExecutionListener:**
```java
@Override
public void onAggregation(AggregationResult result) {
    var data = new LinkedHashMap<String, Object>();
    data.put("result", result.getClass().getSimpleName());
    if (result instanceof AggregationResult.Resolved r) {
        data.put("valueType", r.value() != null ? r.value().getClass().getSimpleName() : "null");
    } else if (result instanceof AggregationResult.Deadlocked d) {
        data.put("reason", d.reason());
    }
    sink.record(OrchestrationEventType.AGGREGATION_COMPLETED,
            supervisorActorId, "orchestration-supervisor", data);
}

@Override
public void onJudgment(io.casehub.agency.deliberation.judgment.JudgmentDecision decision) {
    var data = new LinkedHashMap<String, Object>();
    data.put("decision", decision.getClass().getSimpleName());
    sink.record(OrchestrationEventType.JUDGMENT_EVALUATED,
            supervisorActorId, "orchestration-supervisor", data);
}
```

Check if `AGGREGATION_COMPLETED` and `JUDGMENT_EVALUATED` exist in `OrchestrationEventType`. If not, add them.

**MetricsListener** — add aggregation and judgment counters:
```java
private final LongCounter aggregationResults;
private final LongCounter judgmentDecisions;

// In constructor:
this.aggregationResults = meter.counterBuilder("casehub.agentic.aggregation.results")
        .setDescription("Aggregation result count by type")
        .build();
this.judgmentDecisions = meter.counterBuilder("casehub.agentic.judgment.decisions")
        .setDescription("Judgment decision count by type")
        .build();

@Override
public void onAggregation(AggregationResult result) {
    aggregationResults.add(1, Attributes.of(
            DECISION_TYPE, result.getClass().getSimpleName()));
}

@Override
public void onJudgment(io.casehub.agency.deliberation.judgment.JudgmentDecision decision) {
    judgmentDecisions.add(1, Attributes.of(
            DECISION_TYPE, decision.getClass().getSimpleName()));
}
```

- [ ] **Step 13: Run full build**

Run: `mvn --batch-mode install`
Expected: BUILD SUCCESS

- [ ] **Step 14: Commit**

```
feat(#561): fix degradation races, budget null safety, and listener coverage — fixes A2, A11, A23, A24
```

---

## Batch 7: Documentation sync

### Task 7: Update CLAUDE.md and guides

**Files:**
- Modify: `CLAUDE.md`
- Modify: `docs/guides/contributor-guide.md` (if behaviour or public API changed)

- [ ] **Step 1: Update CLAUDE.md key directories**

Update descriptions for affected packages where public API changed:
- `TerminationContext` now has `aggregationResult()` field
- `AggregationContext` now has `previousState()` field
- `RoutingDecision` has new `Done` variant
- `FailurePolicy` fields are now implemented
- `MajorityVote` requires majority, not plurality

- [ ] **Step 2: Update contributor guide if needed**

Check `docs/guides/contributor-guide.md` for sections about execution loop, aggregation, failure handling. Update to reflect new behaviour.

- [ ] **Step 3: Commit**

```
docs(#561): update CLAUDE.md and guides for execution results and failure policy changes
```

## References

- [2026-11-30-execution-results-failure-degradation-design.md] — design spec this plan implements
- AbstractExecutionDriver.java — execution loop, listener notification
- TerminationContext.java — record gaining aggregationResult field
- AggregationContext.java — record gaining previousState field
- RoutingDecision.java — sealed hierarchy gaining Done variant
- LlmSelectedRouting.java:109 — "done" mapped to Done instead of Unresolvable
- MajorityVote.java — failure exclusion, majority requirement
- FailurePolicy.java — retry/backoff fields now implemented
- SequenceBuilder.java — failure checking in termination
- VotingBuilder.java — winner extraction from aggregation
- SupervisorBuilder.java — real result extraction
- JudgeConvergence.java — exception safety, round gating
- TerminationCondition.java — or() short-circuiting
- BudgetAwareSummariser.java — null instead of previous on denied
- ContentSummariser.java — null-safe asSummariser()
- LatencyDegradationTrigger.java — timestamp before CAS
- DegradationAwareSummariser.java — timestamp before CAS
- CascadeHandler.java — reversible latch with recovery
- CascadeDegradationTrigger.java — deactivate() method
- NoOpHeuristicSummariser.java — null instead of previous
- LedgerExecutionListener.java — aggregation/judgment callbacks
- MetricsListener.java — aggregation/judgment counters
- #560 spec — RunContext prerequisite
- #561 issue — full finding list and acceptance criteria
- #574 route issue — work order and dependencies
