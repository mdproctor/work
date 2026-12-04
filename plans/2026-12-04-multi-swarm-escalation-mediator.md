# Multi-Swarm Escalation and Mediator Correctness — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #588 — Fix multi-swarm escalation, conflict routing and mediator correctness
**Issue group:** #588

**Goal:** Fix four bugs in `MultiSwarmTopology` and its conflict mediators where escalation uses unbounded global state, conflict notifications reach the wrong swarm, the heuristic mediator awards the wrong party, and the LLM mediator lacks validation and graceful fallback.

**Architecture:** All four findings are independent bug fixes in the `io.casehub.agency.orchestration.multiswarm` package. Each changes a single class (or two for C17). No new types needed; no API changes — only behavioural corrections.

**Tech Stack:** Java 17, JUnit 5, Mockito, AssertJ

## Global Constraints

- No CDI container in tests — plain JUnit 5 with Mockito
- `agency-core` must be installed before running `agency` tests: `mvn install -pl agency-core -DskipTests`
- All test classes in `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/`
- All production classes in `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/`

---

## Batch 1: Escalation gate and conflict routing (C6 + C8)

### Task 1: C6 — Cap escalation input to per-swarm pending count

The bug: `processL1Progress` at line 311 computes `conflictLevel` from `pendingNotifications.size()` — the global queue across all swarms. Each `Progress` event adds more notifications, which raises the level for subsequent events in a self-reinforcing loop. The fix: count only notifications targeting the specific swarm being evaluated.

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmTopology.java:306-312`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmTopologyTest.java`

**Interfaces:**
- Consumes: `CrossSwarmNotification.targetSwarmId()`, `pendingNotifications` queue
- Produces: No new interfaces — behavioural fix only

- [ ] **Step 1: Write failing test — escalation uses per-swarm count, not global**

Add to `MultiSwarmTopologyTest`:

```java
@Test
void escalation_level_reflects_per_swarm_state_not_global() throws InterruptedException {
    var swarmA = UUID.randomUUID();
    var swarmB = UUID.randomUUID();
    var swarmC = UUID.randomUUID();

    // Use an escalation gate that only escalates when conflictLevel >= 1.0
    // With global counting, 2 notifications / 3 swarms = 0.67 (below threshold)
    // but that's the wrong signal — the per-swarm count matters
    var topology = MultiSwarmTopology.builder()
            .registry(registry)
            .weightedScoring(0.0, 0.0) // accept everything for relevance
            .consistencyChecker(new DomainConsistencyChecker())
            .build();

    registry.register(new SwarmDescriptor(swarmA, caseId, TopologyType.CENTRALISED,
            Set.of("analysis"), Set.of("a1"), null));
    registry.register(new SwarmDescriptor(swarmB, caseId, TopologyType.CENTRALISED,
            Set.of("analysis"), Set.of("b1"), null));
    registry.register(new SwarmDescriptor(swarmC, caseId, TopologyType.CENTRALISED,
            Set.of("other"), Set.of("c1"), null));

    // Generate notifications targeted at swarmB only (via findings from A)
    topology.signalBus().publish(new MultiSwarmSignal.Finding(swarmA,
            Set.of("analysis"), System.currentTimeMillis(),
            "domain", "node-1:healthy", 0.9, Map.of()));
    Thread.sleep(200);

    // Now publish progress from swarmC — the escalation level it sees
    // should reflect only notifications targeting each evaluated swarm,
    // not the total global count
    topology.signalBus().publish(new MultiSwarmSignal.Progress(swarmC,
            Set.of("other"), System.currentTimeMillis(),
            new SwarmProgress(0.5, 0.5, 0.5, Instant.now())));
    Thread.sleep(200);

    // Drain and verify: notifications generated for swarmC's progress
    // should use per-swarm counts, not global
    var notifications = topology.drainNotifications();

    // The key assertion: if global count were used, all swarms would see
    // the same inflated conflictLevel. With per-swarm counting, each
    // swarm sees only its own pending notification count.
    // We verify this indirectly: swarmC (with "other" capabilities)
    // should not trigger escalation due to unrelated notifications
    // between swarmA and swarmB.
    long escalationsTargetingC = notifications.stream()
            .filter(n -> n.type() == NotificationType.DEPENDENCY)
            .filter(n -> n.targetSwarmId().equals(swarmC))
            .count();
    // swarmC has no pending conflict notifications from before,
    // so its per-swarm conflict level should be 0.0
    assertThat(escalationsTargetingC).isZero();
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn --batch-mode test -pl agency-core -Dtest=MultiSwarmTopologyTest#escalation_level_reflects_per_swarm_state_not_global`
Expected: FAIL — global count inflates conflictLevel for unrelated swarms

- [ ] **Step 3: Fix `processL1Progress` to count per-swarm notifications**

In `MultiSwarmTopology.java`, replace lines 311-312:

```java
// Before (buggy — global count):
double conflictLevel = pendingNotifications.isEmpty() ? 0.0 :
                       (double) pendingNotifications.size() / Math.max(relevanceScorers.size(), 1);

// After (correct — per-swarm count):
long perSwarmCount = pendingNotifications.stream()
        .filter(n -> n.targetSwarmId().equals(swarmId))
        .count();
double conflictLevel = perSwarmCount == 0 ? 0.0 :
                       (double) perSwarmCount / Math.max(relevanceScorers.size(), 1);
```

- [ ] **Step 4: Run test to verify it passes**

Run: `mvn --batch-mode test -pl agency-core -Dtest=MultiSwarmTopologyTest#escalation_level_reflects_per_swarm_state_not_global`
Expected: PASS

- [ ] **Step 5: Run full test suite**

Run: `mvn --batch-mode test -pl agency-core -Dtest=MultiSwarmTopologyTest`
Expected: All tests pass

- [ ] **Step 6: Commit**

```
git add agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmTopology.java
git add agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmTopologyTest.java
git commit -m "fix(#588): cap escalation input to per-swarm pending count (C6)"
```

### Task 2: C8 — Route conflict notifications to belief-owning swarm

The bug: in `processL2Finding` (line 265-292), when a new finding contradicts an existing belief, the CONFLICT notification is sent to `targetSwarmId` — whichever swarm the relevance scorer iteration happened to reach. It should go to the swarm that owns the contracted (evicted) belief, since that swarm's conclusion was displaced. Additionally, low-confidence findings can evict high-confidence beliefs because `processL1Finding` doesn't compare confidence before routing to `processL2Finding`.

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmTopology.java:265-292`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmTopologyTest.java`

**Interfaces:**
- Consumes: `SwarmConclusion.swarmId()`, contracted beliefs list
- Produces: No new interfaces — behavioural fix only

- [ ] **Step 1: Write failing test — conflict notification targets belief-owning swarm**

Add to `MultiSwarmTopologyTest`:

```java
@Test
void conflict_notification_targets_swarm_that_owns_contracted_belief() throws InterruptedException {
    var swarmA = UUID.randomUUID();
    var swarmB = UUID.randomUUID();
    var swarmC = UUID.randomUUID();

    var topology = MultiSwarmTopology.builder()
            .registry(registry)
            .weightedScoring(0.0, 0.0)
            .consistencyChecker(new DomainConsistencyChecker())
            .build();

    registry.register(new SwarmDescriptor(swarmA, caseId, TopologyType.CENTRALISED,
            Set.of("analysis"), Set.of("a1"), null));
    registry.register(new SwarmDescriptor(swarmB, caseId, TopologyType.CENTRALISED,
            Set.of("analysis"), Set.of("b1"), null));
    registry.register(new SwarmDescriptor(swarmC, caseId, TopologyType.CENTRALISED,
            Set.of("analysis"), Set.of("c1"), null));

    // SwarmA publishes a finding — creates a belief keyed to swarmA
    topology.signalBus().publish(new MultiSwarmSignal.Finding(swarmA,
            Set.of("analysis"), System.currentTimeMillis(),
            "domain", "node-7:healthy", 0.9, Map.of()));
    Thread.sleep(200);

    // SwarmB publishes a contradicting finding — should contract swarmA's belief
    topology.signalBus().publish(new MultiSwarmSignal.Finding(swarmB,
            Set.of("analysis"), System.currentTimeMillis(),
            "domain", "node-7:degraded", 0.95, Map.of()));
    Thread.sleep(200);

    var notifications = topology.drainNotifications();
    var conflictNotifications = notifications.stream()
            .filter(n -> n.type() == NotificationType.CONFLICT)
            .toList();

    // The conflict notification should target swarmA (the belief owner),
    // not an arbitrary swarm from the relevance iteration
    assertThat(conflictNotifications).isNotEmpty();
    assertThat(conflictNotifications).allMatch(n ->
            n.targetSwarmId().equals(swarmA),
            "conflict notification should target the swarm whose belief was contracted");
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn --batch-mode test -pl agency-core -Dtest=MultiSwarmTopologyTest#conflict_notification_targets_swarm_that_owns_contracted_belief`
Expected: FAIL — target is set to whichever swarm the scorer iteration reached

- [ ] **Step 3: Fix `processL2Finding` to route conflicts to belief-owning swarms**

In `MultiSwarmTopology.java`, modify `processL2Finding` to send the CONFLICT notification to each contracted belief's owning swarm instead of the passed-in `targetSwarmId`:

```java
private void processL2Finding(MultiSwarmSignal.Finding finding, UUID targetSwarmId) {
    var conclusion = new SwarmConclusion(
            finding.sourceSwarmId(), finding.domain(), finding.conclusion(), finding.confidence());
    var beliefKey = finding.sourceSwarmId() + ":" + finding.domain();
    var newBelief = Belief.of(beliefKey, conclusion, (int) (finding.confidence() * 100));

    BeliefSet<SwarmConclusion> before, after;
    List<Belief<SwarmConclusion>> contracted;
    do {
        before = beliefSet.get();
        after = before.revise(newBelief, consistencyChecker);
        var revised = after;
        contracted = before.all().stream()
                .filter(b -> !revised.contains(b.key()))
                .toList();
    } while (!beliefSet.compareAndSet(before, after));

    if (!contracted.isEmpty()) {
        for (var evicted : contracted) {
            UUID beliefOwner = evicted.value().swarmId();
            var notification = new CrossSwarmNotification(
                    finding.sourceSwarmId(), beliefOwner,
                    NotificationType.CONFLICT, finding, finding.confidence());
            pendingNotifications.add(notification);

            if (conflictMediator != null) {
                pendingConflicts.add(buildConflictContext(notification, List.of(evicted)));
            }
        }
    }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `mvn --batch-mode test -pl agency-core -Dtest=MultiSwarmTopologyTest#conflict_notification_targets_swarm_that_owns_contracted_belief`
Expected: PASS

- [ ] **Step 5: Run full test suite**

Run: `mvn --batch-mode test -pl agency-core -Dtest=MultiSwarmTopologyTest`
Expected: All tests pass

- [ ] **Step 6: Commit**

```
git add agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmTopology.java
git add agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmTopologyTest.java
git commit -m "fix(#588): route conflict notifications to belief-owning swarm (C8)"
```

---

## Batch 2: Mediator correctness (C16 + C17)

### Task 3: C16 — Fix heuristic mediator to award first claimer

The bug: `resolveResourceHeuristic` (line 35-43) labels itself `"first_claimer_wins"` but sends the contention notification to the target (second party). The source swarm (first claimer in the `CrossSwarmNotification`) should keep the resource, so the notification telling a swarm to yield should go to the target — but the notification currently uses `sourceSwarmId` as the notification's source, meaning the source swarm receives the "you lose" notification. The `loserNotification` has `sourceSwarmId` as `notification.sourceSwarmId()` — this means the source swarm (first claimer) receives the notification that it lost, which is backwards.

Actually, re-reading the code more carefully: the `CrossSwarmNotification` constructor is `(sourceSwarmId, targetSwarmId, ...)` — the loserNotification is constructed as `(notification.sourceSwarmId(), notification.targetSwarmId(), ...)`. Since `processResourceClaim` creates the original notification with the new claimer as source and the existing claimer as target, the source is the **latest** claimer, not the first. The heuristic says "first claimer wins" but the loser notification goes to the target (existing/first claimer) — meaning the first claimer is told they lost. The fix: swap source and target in the loser notification so the latest claimer (source) is told they lost.

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/HeuristicConflictMediator.java:35-43`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/HeuristicConflictMediatorTest.java`

**Interfaces:**
- Consumes: `CrossSwarmNotification.sourceSwarmId()`, `.targetSwarmId()`
- Produces: No new interfaces — behavioural fix only

- [ ] **Step 1: Write failing test — loser notification targets latest claimer**

Add to `HeuristicConflictMediatorTest.ResourceContentionType`:

```java
@Test
void loser_notification_targets_latest_claimer_not_first() {
    // source = latest claimer (swarmA), target = existing claimer (swarmB)
    var claim = new MultiSwarmSignal.ResourceClaim(swarmA, Set.of("analysis"),
            System.currentTimeMillis(), Set.of("agent-1"), Set.of("analysis"));
    var result = mediator.mediate(contextFor(NotificationType.RESOURCE_CONTENTION, claim));

    var applied = (MediationResult.FallbackApplied) result;
    assertThat(applied.notifications()).hasSize(1);

    var loserNotification = applied.notifications().get(0);
    // The loser (latest claimer = source = swarmA) should be the TARGET
    // of the notification, because they are being told to yield
    assertThat(loserNotification.targetSwarmId()).isEqualTo(swarmA);
    // The winner (first claimer = target = swarmB) should be the SOURCE
    assertThat(loserNotification.sourceSwarmId()).isEqualTo(swarmB);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn --batch-mode test -pl agency-core -Dtest=HeuristicConflictMediatorTest#loser_notification_targets_latest_claimer_not_first`
Expected: FAIL — loser notification currently targets the first claimer

- [ ] **Step 3: Fix `resolveResourceHeuristic` to swap source and target**

In `HeuristicConflictMediator.java`, replace `resolveResourceHeuristic`:

```java
private MediationResult resolveResourceHeuristic(ConflictContext context) {
    var notification = context.notification();
    // source = latest claimer, target = first claimer (existing)
    // First claimer wins → latest claimer (source) must yield
    var loserNotification = new CrossSwarmNotification(
            notification.targetSwarmId(), notification.sourceSwarmId(),
            NotificationType.RESOURCE_CONTENTION, notification.trigger(), notification.confidence());
    return new MediationResult.FallbackApplied(
            "first_claimer_wins",
            "First claimer retains contested agents — latest claimer must yield",
            List.of(loserNotification));
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `mvn --batch-mode test -pl agency-core -Dtest=HeuristicConflictMediatorTest`
Expected: All tests pass (update the existing `first_claimer_wins` test if its assertions check the notification direction)

- [ ] **Step 5: Commit**

```
git add agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/HeuristicConflictMediator.java
git add agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/HeuristicConflictMediatorTest.java
git commit -m "fix(#588): heuristic mediator awards first claimer, not latest (C16)"
```

### Task 4: C17 — LLM mediator validation and graceful fallback + budget logging

The bug has three parts:
1. `parseResolution` (line 140) uses `node.path("confidence").asDouble(0.5)` — out-of-range values (negative, >1.0) are not validated
2. `toMediationResult` (lines 128-133) throws `MediationException` on `ParseError` and `AgentError` instead of falling back gracefully
3. `BudgetGatedConflictMediator.mediate` (line 38) catches exceptions and falls back silently — no logging

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/LlmConflictMediator.java:122-150`
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/BudgetGatedConflictMediator.java:36-39`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/LlmConflictMediatorTest.java`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/BudgetGatedConflictMediatorTest.java`

**Interfaces:**
- Consumes: `InvocationResult` sealed hierarchy
- Produces: `MediationResult.FallbackApplied` instead of throwing on errors

- [ ] **Step 1: Write failing tests for LLM mediator**

Add to `LlmConflictMediatorTest`:

```java
@Test
void clamps_out_of_range_confidence_to_valid_range() {
    var mediator = new LlmConflictMediator(returning("""
            {"resolution": "resolved", "updatedConclusion": "node-7:healthy",
             "confidence": 1.5, "justification": "test"}
            """));

    var result = mediator.mediate(conflictContext());

    assertThat(result).isInstanceOf(MediationResult.Resolved.class);
    var resolved = (MediationResult.Resolved) result;
    assertThat(resolved.updatedBelief().value().confidence()).isLessThanOrEqualTo(1.0);
}

@Test
void clamps_negative_confidence_to_zero() {
    var mediator = new LlmConflictMediator(returning("""
            {"resolution": "resolved", "updatedConclusion": "node-7:healthy",
             "confidence": -0.3, "justification": "test"}
            """));

    var result = mediator.mediate(conflictContext());

    assertThat(result).isInstanceOf(MediationResult.Resolved.class);
    var resolved = (MediationResult.Resolved) result;
    assertThat(resolved.updatedBelief().value().confidence()).isGreaterThanOrEqualTo(0.0);
}

@Test
void returns_fallback_on_agent_error_instead_of_throwing() {
    var mediator = new LlmConflictMediator(failing());

    var result = mediator.mediate(conflictContext());

    assertThat(result).isInstanceOf(MediationResult.FallbackApplied.class);
    var applied = (MediationResult.FallbackApplied) result;
    assertThat(applied.fallbackAction()).isEqualTo("llm_unavailable");
}

@Test
void returns_fallback_on_unparseable_response_instead_of_throwing() {
    var mediator = new LlmConflictMediator(returning("I cannot help with that"));

    var result = mediator.mediate(conflictContext());

    assertThat(result).isInstanceOf(MediationResult.FallbackApplied.class);
    var applied = (MediationResult.FallbackApplied) result;
    assertThat(applied.fallbackAction()).isEqualTo("llm_unavailable");
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn --batch-mode test -pl agency-core -Dtest=LlmConflictMediatorTest`
Expected: FAIL — throws MediationException, doesn't clamp confidence

- [ ] **Step 3: Fix LlmConflictMediator — clamp confidence and return fallback on errors**

In `LlmConflictMediator.java`:

Replace `toMediationResult`:

```java
private static MediationResult toMediationResult(InvocationResult<JsonNode> result,
                                                  ConflictContext context) {
    if (result instanceof InvocationResult.Success<JsonNode> success) {
        return parseResolution(success.value(), context);
    }
    if (result instanceof InvocationResult.ParseError<JsonNode> parseError) {
        return new MediationResult.FallbackApplied(
                "llm_unavailable",
                "LLM response parse error: " + parseError.parseError(),
                List.of());
    }
    if (result instanceof InvocationResult.AgentError<JsonNode> agentError) {
        return new MediationResult.FallbackApplied(
                "llm_unavailable",
                "LLM invocation error: " + agentError.reason(),
                List.of());
    }
    return new MediationResult.FallbackApplied(
            "llm_unavailable",
            "Unknown invocation result type",
            List.of());
}
```

In `parseResolution`, clamp the confidence value:

```java
var confidence = Math.max(0.0, Math.min(1.0, node.path("confidence").asDouble(0.5)));
```

- [ ] **Step 4: Run LLM mediator tests to verify they pass**

Run: `mvn --batch-mode test -pl agency-core -Dtest=LlmConflictMediatorTest`
Expected: The two new tests pass. The two existing tests (`throws_mediation_exception_on_agent_error` and `throws_mediation_exception_on_unparseable_response`) will now fail because the behaviour changed from throwing to returning `FallbackApplied`. Delete both — the new `returns_fallback_on_agent_error_instead_of_throwing` and `returns_fallback_on_unparseable_response_instead_of_throwing` tests cover the same scenarios with the correct expectation.

- [ ] **Step 5: Add logging to BudgetGatedConflictMediator fallback**

In `BudgetGatedConflictMediator.java`, add a logger and log the exception in the catch block:

```java
import java.util.logging.Level;
import java.util.logging.Logger;

public class BudgetGatedConflictMediator implements ConflictMediator {

    private static final Logger LOG = Logger.getLogger(BudgetGatedConflictMediator.class.getName());

    // ... existing fields ...

    @Override
    public MediationResult mediate(ConflictContext context) {
        var view = this.budgetView;
        if (view == null) {
            return fallback.mediate(context);
        }
        var grant = view.tryAcquire();
        if (grant instanceof BudgetGrant.Denied) {
            return fallback.mediate(context);
        }
        try {
            return primary.mediate(context);
        } catch (Exception e) {
            LOG.log(Level.WARNING, "Primary mediator failed, falling back to heuristic", e);
            return fallback.mediate(context);
        }
    }
}
```

- [ ] **Step 6: Write test to verify logging on fallback**

Add to `BudgetGatedConflictMediatorTest`:

```java
@Test
void logs_warning_on_primary_exception() {
    var logHandler = new java.util.logging.Handler() {
        final java.util.List<java.util.logging.LogRecord> records = new java.util.ArrayList<>();
        @Override public void publish(java.util.logging.LogRecord record) { records.add(record); }
        @Override public void flush() {}
        @Override public void close() {}
    };
    var logger = java.util.logging.Logger.getLogger(BudgetGatedConflictMediator.class.getName());
    logger.addHandler(logHandler);
    try {
        ConflictMediator throwingPrimary = ctx -> { throw new MediationException("LLM failed"); };
        var gated = new BudgetGatedConflictMediator(throwingPrimary, fallback);
        var pool = new AutonomyBudgetPool(
                new AutonomyBudgetPolicy(100, 100_000L, 0.5, 10, 10_000L), "test");
        gated.bindPool(pool);

        gated.mediate(context);

        assertThat(logHandler.records).anyMatch(r ->
                r.getLevel() == java.util.logging.Level.WARNING &&
                r.getMessage().contains("Primary mediator failed"));
    } finally {
        logger.removeHandler(logHandler);
    }
}
```

- [ ] **Step 7: Run all mediator tests**

Run: `mvn --batch-mode test -pl agency-core -Dtest=LlmConflictMediatorTest,BudgetGatedConflictMediatorTest,HeuristicConflictMediatorTest`
Expected: All tests pass

- [ ] **Step 8: Run full module build**

Run: `mvn --batch-mode test -pl agency-core`
Expected: BUILD SUCCESS

- [ ] **Step 9: Commit**

```
git add agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/LlmConflictMediator.java
git add agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/BudgetGatedConflictMediator.java
git add agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/LlmConflictMediatorTest.java
git add agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/BudgetGatedConflictMediatorTest.java
git commit -m "fix(#588): validate LLM confidence, graceful fallback, budget logging (C17)"
```

---

## References

- [GitHub #588](https://github.com/casehubio/agency/issues/588) — focal issue
- [GitHub #571](https://github.com/casehubio/agency/issues/571) — parent audit issue
- `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmTopology.java` — C6 (line 311), C8 (lines 265-292)
- `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/HeuristicConflictMediator.java` — C16 (lines 35-43)
- `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/LlmConflictMediator.java` — C17 (lines 128-140)
- `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/BudgetGatedConflictMediator.java` — C17 (line 38)
