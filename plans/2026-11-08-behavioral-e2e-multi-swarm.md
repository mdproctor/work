# Behavioral E2E Tests for Multi-Swarm Coordination — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #423 — behavioral e2e tests for multi-swarm coordination
**Issue group:** #423

**Goal:** Prove that a consumer can use the multi-swarm coordination system correctly through the public API alone — builder, register, publish, drain.

**Architecture:** Single test class `MultiSwarmBehavioralTest` with `@Nested` groups per scenario. Each group has its own `@BeforeEach` that demonstrates the full consumer setup for that scenario. Reuses `TestMultiSwarmRegistry` and `DomainConsistencyChecker`. Adds `RecordingConvergenceEvaluator` as a private static inner class.

**Tech Stack:** JUnit 5, AssertJ, `CountDownLatch` for async assertions, `Thread.sleep` only for negative assertions (matching existing agency-core test patterns)

## Global Constraints

- Public API only — no reflective access to internal fields (`relevanceScorers`, `escalationGates`, `latestProgress`)
- Observable state via: `describeTopology()`, `currentBeliefs()`, `drainNotifications()`, `signalBus().replayBuffer()`, `RecordingConvergenceEvaluator.calls()`
- Async assertions use `CountDownLatch.await(2, SECONDS)` — deterministic with 2s timeout
- Negative assertions use `Thread.sleep(500)` then assert — matches `TieredCoordinationIntegrationTest` pattern
- `entity:state` convention for contradiction detection — e.g., `"node-7:healthy"` vs `"node-7:degraded"` are contradictory (same entity, different state)

---

## Batch 1: Core behavioral tests — setup, signal lifecycle, convergence

### Task 1: Test class skeleton + consumer setup + signal lifecycle + convergence (scenarios 1-3)

**Files:**
- Create: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmBehavioralTest.java`
- Test: (this IS the test file)

**Interfaces:**
- Consumes: `MultiSwarmTopology.builder()`, `TestMultiSwarmRegistry`, `DomainConsistencyChecker`, `MultiSwarmSignal.Finding`, `MultiSwarmSignal.Progress`, `SwarmDescriptor`, `TopologyType`, `CrossSwarmConvergenceEvaluator`, `SwarmProgress`
- Produces: `RecordingConvergenceEvaluator` inner class (used by later tasks)

- [ ] **Step 1: Create the test class with outer fields and RecordingConvergenceEvaluator**

```java
package io.casehub.agency.orchestration.multiswarm;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatNullPointerException;

import io.casehub.api.model.coordination.SwarmDescriptor;
import io.casehub.api.model.coordination.TopologyType;
import io.casehub.api.model.stigmergy.SwarmProgress;
import io.casehub.api.spi.coordination.CrossSwarmConvergenceEvaluator;

import java.time.Instant;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.UUID;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;

class MultiSwarmBehavioralTest {

    static final Set<String> ANALYSIS_CAPS = Set.of("analysis", "pattern-detection");
    static final Set<String> REMEDIATION_CAPS = Set.of("remediation", "analysis");
    static final Set<String> BILLING_CAPS = Set.of("billing", "invoicing");

    TestMultiSwarmRegistry registry;
    UUID caseId;
    UUID analysisSwarmId;
    UUID remediationSwarmId;

    @BeforeEach
    void initCommon() {
        registry = new TestMultiSwarmRegistry();
        caseId = UUID.randomUUID();
        analysisSwarmId = UUID.randomUUID();
        remediationSwarmId = UUID.randomUUID();
    }

    SwarmDescriptor descriptor(UUID swarmId, Set<String> capabilities) {
        return new SwarmDescriptor(swarmId, caseId, TopologyType.CENTRALISED,
                capabilities, Set.of("agent-1"), null);
    }

    MultiSwarmSignal.Finding finding(UUID sourceSwarmId, Set<String> domainTags,
            String domain, String conclusion, double confidence) {
        return new MultiSwarmSignal.Finding(sourceSwarmId, domainTags,
                System.currentTimeMillis(), domain, conclusion, confidence, Map.of());
    }

    MultiSwarmSignal.Progress progress(UUID sourceSwarmId, Set<String> domainTags,
            double consensus, double stability) {
        return new MultiSwarmSignal.Progress(sourceSwarmId, domainTags,
                System.currentTimeMillis(),
                new SwarmProgress(consensus, stability, consensus, Instant.now()));
    }

    static class RecordingConvergenceEvaluator implements CrossSwarmConvergenceEvaluator {
        private final List<Map<UUID, SwarmProgress>> calls =
                Collections.synchronizedList(new ArrayList<>());

        @Override
        public io.casehub.api.spi.coordination.ConvergenceSignal evaluate(
                Map<UUID, SwarmProgress> progressBySwarm) {
            calls.add(Map.copyOf(progressBySwarm));
            return new io.casehub.api.spi.coordination.ConvergenceSignal(
                    io.casehub.api.model.coordination.ConvergenceState.PROGRESSING, 0.0);
        }

        List<Map<UUID, SwarmProgress>> calls() {
            return List.copyOf(calls);
        }
    }
}
```

- [ ] **Step 2: Add `@Nested` ConsumerSetupFlow with 3 tests**

Inside the `MultiSwarmBehavioralTest` class, add:

```java
@Nested
class ConsumerSetupFlow {

    MultiSwarmTopology topology;

    @BeforeEach
    void setUp() {
        topology = MultiSwarmTopology.builder()
                .registry(registry)
                .weightedScoring(0.3, 0.6)
                .consistencyChecker(new DomainConsistencyChecker())
                .build();
    }

    @AfterEach
    void tearDown() {
        topology.close();
    }

    @Test
    void builder_creates_topology_with_weighted_scoring() {
        assertThat(topology.describeTopology(caseId).topologyType())
                .isEqualTo(TopologyType.MULTI_SWARM);
    }

    @Test
    void register_swarms_enables_signal_processing() throws InterruptedException {
        registry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));
        registry.register(descriptor(remediationSwarmId, REMEDIATION_CAPS));

        var latch = new CountDownLatch(1);
        topology.signalBus().subscribe(s -> s instanceof MultiSwarmSignal.Finding,
                s -> latch.countDown());

        topology.signalBus().publish(finding(analysisSwarmId, ANALYSIS_CAPS,
                "system-health", "node-7:degraded", 0.9));

        assertThat(latch.await(2, TimeUnit.SECONDS)).isTrue();
        Thread.sleep(200);
        assertThat(topology.currentBeliefs().isEmpty()).isFalse();
    }

    @Test
    void topology_is_autocloseable() {
        registry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));
        topology.close();
    }
}
```

- [ ] **Step 3: Add `@Nested` SignalLifecycle with 4 tests**

```java
@Nested
class SignalLifecycle {

    MultiSwarmTopology topology;

    @BeforeEach
    void setUp() {
        topology = MultiSwarmTopology.builder()
                .registry(registry)
                .weightedScoring(0.3, 0.6)
                .consistencyChecker(new DomainConsistencyChecker())
                .build();
        registry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));
        registry.register(descriptor(remediationSwarmId, REMEDIATION_CAPS));
    }

    @AfterEach
    void tearDown() {
        topology.close();
    }

    @Test
    void finding_from_overlapping_swarm_reaches_beliefs() throws InterruptedException {
        topology.signalBus().publish(finding(analysisSwarmId, ANALYSIS_CAPS,
                "system-health", "node-7:degraded", 0.9));

        Thread.sleep(500);

        assertThat(topology.currentBeliefs().all().stream()
                .anyMatch(b -> b.value().domain().equals("system-health"))).isTrue();
    }

    @Test
    void contradictory_findings_produce_conflict_notification() throws InterruptedException {
        topology.signalBus().publish(finding(analysisSwarmId, ANALYSIS_CAPS,
                "system-health", "node-7:healthy", 0.9));
        Thread.sleep(300);

        topology.signalBus().publish(finding(remediationSwarmId, REMEDIATION_CAPS,
                "system-health", "node-7:degraded", 0.8));
        Thread.sleep(300);

        var notifications = topology.drainNotifications();
        assertThat(notifications).anyMatch(n ->
                n.type() == NotificationType.CONFLICT);
    }

    @Test
    void irrelevant_finding_does_not_reach_beliefs() throws InterruptedException {
        var billingSwarmId = UUID.randomUUID();
        registry.register(descriptor(billingSwarmId, BILLING_CAPS));

        topology.signalBus().publish(finding(billingSwarmId, BILLING_CAPS,
                "invoice-status", "overdue", 0.9));

        Thread.sleep(500);

        assertThat(topology.currentBeliefs().all().stream()
                .noneMatch(b -> b.value().domain().equals("invoice-status"))).isTrue();
    }

    @Test
    void self_signals_not_scored_against_source() throws InterruptedException {
        var soloRegistry = new TestMultiSwarmRegistry();
        var soloSwarmId = UUID.randomUUID();
        var soloTopology = MultiSwarmTopology.builder()
                .registry(soloRegistry)
                .weightedScoring(0.3, 0.6)
                .consistencyChecker(new DomainConsistencyChecker())
                .build();
        soloRegistry.register(descriptor(soloSwarmId, ANALYSIS_CAPS));

        soloTopology.signalBus().publish(finding(soloSwarmId, ANALYSIS_CAPS,
                "system-health", "node-7:degraded", 0.9));
        Thread.sleep(500);

        assertThat(soloTopology.currentBeliefs().isEmpty()).isTrue();
        soloTopology.close();
    }
}
```

- [ ] **Step 4: Add `@Nested` ConvergenceLifecycle with 3 tests**

```java
@Nested
class ConvergenceLifecycle {

    RecordingConvergenceEvaluator evaluator;
    MultiSwarmTopology topology;
    UUID thirdSwarmId;

    @BeforeEach
    void setUp() {
        evaluator = new RecordingConvergenceEvaluator();
        thirdSwarmId = UUID.randomUUID();
        topology = MultiSwarmTopology.builder()
                .registry(registry)
                .weightedScoring(0.3, 0.6)
                .consistencyChecker(new DomainConsistencyChecker())
                .convergenceEvaluator(evaluator)
                .build();
        registry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));
        registry.register(descriptor(remediationSwarmId, REMEDIATION_CAPS));
        registry.register(descriptor(thirdSwarmId, Set.of("monitoring", "analysis")));
    }

    @AfterEach
    void tearDown() {
        topology.close();
    }

    @Test
    void convergence_evaluator_receives_progress_from_all_swarms()
            throws InterruptedException {
        topology.signalBus().publish(progress(analysisSwarmId, ANALYSIS_CAPS, 0.3, 0.3));
        topology.signalBus().publish(progress(remediationSwarmId, REMEDIATION_CAPS, 0.5, 0.5));
        topology.signalBus().publish(progress(thirdSwarmId,
                Set.of("monitoring", "analysis"), 0.7, 0.7));

        Thread.sleep(500);

        assertThat(evaluator.calls()).anySatisfy(progressMap ->
                assertThat(progressMap).containsKeys(
                        analysisSwarmId, remediationSwarmId, thirdSwarmId));
    }

    @Test
    void convergence_evaluator_not_called_with_single_swarm()
            throws InterruptedException {
        var soloRegistry = new TestMultiSwarmRegistry();
        var soloEvaluator = new RecordingConvergenceEvaluator();
        var soloTopology = MultiSwarmTopology.builder()
                .registry(soloRegistry)
                .weightedScoring(0.3, 0.6)
                .consistencyChecker(new DomainConsistencyChecker())
                .convergenceEvaluator(soloEvaluator)
                .build();
        var soloSwarmId = UUID.randomUUID();
        soloRegistry.register(descriptor(soloSwarmId, ANALYSIS_CAPS));

        soloTopology.signalBus().publish(progress(soloSwarmId, ANALYSIS_CAPS, 0.5, 0.5));
        Thread.sleep(500);

        assertThat(soloEvaluator.calls()).isEmpty();
        soloTopology.close();
    }

    @Test
    void progress_signals_trigger_escalation_checks() throws InterruptedException {
        topology.signalBus().publish(finding(analysisSwarmId, ANALYSIS_CAPS,
                "system-health", "node-7:degraded", 0.9));
        Thread.sleep(200);

        topology.signalBus().publish(progress(remediationSwarmId, REMEDIATION_CAPS, 0.5, 0.5));
        topology.signalBus().publish(progress(analysisSwarmId, ANALYSIS_CAPS, 0.3, 0.3));
        Thread.sleep(500);

        var notifications = topology.drainNotifications();
        assertThat(notifications).isNotEmpty();
    }
}
```

- [ ] **Step 5: Run all tests to verify they pass**

Run: `mvn --batch-mode test -pl agency-core -Dtest=MultiSwarmBehavioralTest`
Expected: All 10 tests pass (3 + 4 + 3)

- [ ] **Step 6: Commit**

```bash
git add agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmBehavioralTest.java
git commit -m "test(#423): behavioral e2e tests — setup, signal lifecycle, convergence

Consumer-facing behavioral tests for multi-swarm coordination.
Exercises the public API only (builder, register, publish, drain).
Scenarios: consumer setup flow, signal lifecycle with L1→L2 and
contradiction detection, convergence evaluator lifecycle.

Refs casehubio/agency#423"
```

---

## Batch 2: Edge cases and alternatives — membership, strategy, errors

### Task 2: Dynamic swarm membership + strategy switching (scenarios 4-5)

**Files:**
- Modify: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmBehavioralTest.java`

**Interfaces:**
- Consumes: All types from Task 1 + `builder.bjtScoring()`
- Produces: Nothing new (tests only)

- [ ] **Step 1: Add `@Nested` DynamicSwarmMembership with 4 tests**

```java
@Nested
class DynamicSwarmMembership {

    MultiSwarmTopology topology;

    @BeforeEach
    void setUp() {
        topology = MultiSwarmTopology.builder()
                .registry(registry)
                .weightedScoring(0.3, 0.6)
                .consistencyChecker(new DomainConsistencyChecker())
                .build();
        registry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));
        registry.register(descriptor(remediationSwarmId, REMEDIATION_CAPS));
    }

    @AfterEach
    void tearDown() {
        topology.close();
    }

    @Test
    void deregistration_cleans_beliefs_for_that_swarm() throws InterruptedException {
        topology.signalBus().publish(finding(analysisSwarmId, ANALYSIS_CAPS,
                "system-health", "node-7:degraded", 0.9));
        Thread.sleep(500);
        assertThat(topology.currentBeliefs().isEmpty()).isFalse();

        registry.deregister(analysisSwarmId);

        assertThat(topology.currentBeliefs().all().stream()
                .noneMatch(b -> b.value().swarmId().equals(analysisSwarmId))).isTrue();
    }

    @Test
    void deregistered_swarm_signals_ignored() throws InterruptedException {
        registry.deregister(analysisSwarmId);

        topology.signalBus().publish(finding(analysisSwarmId, ANALYSIS_CAPS,
                "system-health", "node-7:degraded", 0.9));
        Thread.sleep(500);

        assertThat(topology.currentBeliefs().isEmpty()).isTrue();
    }

    @Test
    void re_registration_restores_scoring() throws InterruptedException {
        registry.deregister(analysisSwarmId);
        assertThat(topology.hasScorer(analysisSwarmId)).isFalse();

        registry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));
        assertThat(topology.hasScorer(analysisSwarmId)).isTrue();

        topology.signalBus().publish(finding(remediationSwarmId, REMEDIATION_CAPS,
                "system-health", "node-7:degraded", 0.9));
        Thread.sleep(500);

        assertThat(topology.currentBeliefs().isEmpty()).isFalse();
    }

    @Test
    void deregistration_during_active_processing() throws InterruptedException {
        topology.signalBus().publish(finding(analysisSwarmId, ANALYSIS_CAPS,
                "system-health", "node-7:degraded", 0.9));
        registry.deregister(remediationSwarmId);

        Thread.sleep(300);

        topology.signalBus().publish(finding(analysisSwarmId, ANALYSIS_CAPS,
                "network-status", "link-3:down", 0.8));
        Thread.sleep(300);

        assertThat(topology.signalBus().replayBuffer()).hasSizeGreaterThanOrEqualTo(2);
    }
}
```

- [ ] **Step 2: Add `@Nested` StrategySwitching with 4 tests**

```java
@Nested
class StrategySwitching {

    @Test
    void weighted_scoring_produces_beliefs() throws InterruptedException {
        var topology = MultiSwarmTopology.builder()
                .registry(registry)
                .weightedScoring(0.3, 0.6)
                .consistencyChecker(new DomainConsistencyChecker())
                .build();
        registry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));
        registry.register(descriptor(remediationSwarmId, REMEDIATION_CAPS));

        topology.signalBus().publish(finding(analysisSwarmId, ANALYSIS_CAPS,
                "system-health", "node-7:degraded", 0.9));
        Thread.sleep(500);

        assertThat(topology.currentBeliefs().isEmpty()).isFalse();
        topology.close();
    }

    @Test
    void bjt_scoring_produces_beliefs() throws InterruptedException {
        var bjtRegistry = new TestMultiSwarmRegistry();
        var topology = MultiSwarmTopology.builder()
                .registry(bjtRegistry)
                .bjtScoring(0.3, 0.6)
                .consistencyChecker(new DomainConsistencyChecker())
                .build();
        bjtRegistry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));
        bjtRegistry.register(descriptor(remediationSwarmId, REMEDIATION_CAPS));

        topology.signalBus().publish(finding(analysisSwarmId, ANALYSIS_CAPS,
                "system-health", "node-7:degraded", 0.9));
        Thread.sleep(500);

        assertThat(topology.currentBeliefs().isEmpty()).isFalse();
        topology.close();
    }

    @Test
    void both_strategies_agree_on_clear_signals() throws InterruptedException {
        var weightedRegistry = new TestMultiSwarmRegistry();
        var weightedTopology = MultiSwarmTopology.builder()
                .registry(weightedRegistry)
                .weightedScoring(0.3, 0.6)
                .consistencyChecker(new DomainConsistencyChecker())
                .build();
        weightedRegistry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));
        weightedRegistry.register(descriptor(remediationSwarmId, REMEDIATION_CAPS));

        var bjtRegistry = new TestMultiSwarmRegistry();
        var bjtTopology = MultiSwarmTopology.builder()
                .registry(bjtRegistry)
                .bjtScoring(0.3, 0.6)
                .consistencyChecker(new DomainConsistencyChecker())
                .build();
        bjtRegistry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));
        bjtRegistry.register(descriptor(remediationSwarmId, REMEDIATION_CAPS));

        var signal = finding(analysisSwarmId, ANALYSIS_CAPS,
                "system-health", "node-7:degraded", 0.95);
        weightedTopology.signalBus().publish(signal);
        bjtTopology.signalBus().publish(signal);
        Thread.sleep(500);

        assertThat(weightedTopology.currentBeliefs().isEmpty()).isFalse();
        assertThat(bjtTopology.currentBeliefs().isEmpty()).isFalse();

        weightedTopology.close();
        bjtTopology.close();
    }

    @Test
    void default_scoring_works_without_explicit_strategy() throws InterruptedException {
        var defaultRegistry = new TestMultiSwarmRegistry();
        var topology = MultiSwarmTopology.builder()
                .registry(defaultRegistry)
                .consistencyChecker(new DomainConsistencyChecker())
                .build();
        defaultRegistry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));
        defaultRegistry.register(descriptor(remediationSwarmId, REMEDIATION_CAPS));

        topology.signalBus().publish(finding(analysisSwarmId, ANALYSIS_CAPS,
                "system-health", "node-7:degraded", 0.9));
        Thread.sleep(500);

        assertThat(topology.currentBeliefs().isEmpty()).isFalse();
        topology.close();
    }
}
```

- [ ] **Step 3: Run all tests to verify they pass**

Run: `mvn --batch-mode test -pl agency-core -Dtest=MultiSwarmBehavioralTest`
Expected: All 18 tests pass (10 from batch 1 + 4 + 4)

- [ ] **Step 4: Commit**

```bash
git add agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmBehavioralTest.java
git commit -m "test(#423): behavioral e2e tests — dynamic membership, strategy switching

Scenarios: dynamic swarm membership (deregister/re-register during
active coordination), strategy switching (weighted vs BJT via builder,
both agree on clear signals, defaults work).

Refs casehubio/agency#423"
```

### Task 3: Error paths (scenario 6)

**Files:**
- Modify: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmBehavioralTest.java`

**Interfaces:**
- Consumes: All types from Tasks 1-2
- Produces: Nothing new (tests only)

- [ ] **Step 1: Add `@Nested` ErrorPaths with 6 tests**

```java
@Nested
class ErrorPaths {

    MultiSwarmTopology topology;

    @BeforeEach
    void setUp() {
        topology = MultiSwarmTopology.builder()
                .registry(registry)
                .weightedScoring(0.3, 0.6)
                .consistencyChecker(new DomainConsistencyChecker())
                .build();
    }

    @AfterEach
    void tearDown() {
        topology.close();
    }

    @Test
    void unknown_swarm_event_silently_ignored() {
        topology.onSwarmEvent(new io.casehub.api.model.coordination.SwarmCoordinationEvent
                .ProgressUpdated(UUID.randomUUID(),
                        new SwarmProgress(0.5, 0.5, 0.5, Instant.now())));
        assertThat(topology.signalBus().replayBuffer()).isEmpty();
    }

    @Test
    void finding_from_unknown_source_does_not_crash() throws InterruptedException {
        registry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));

        topology.signalBus().publish(finding(UUID.randomUUID(),
                Set.of("unknown"), "unknown-domain", "something", 0.5));
        Thread.sleep(300);
    }

    @Test
    void builder_rejects_null_registry() {
        assertThatNullPointerException().isThrownBy(() ->
                MultiSwarmTopology.builder()
                        .weightedScoring(0.3, 0.6)
                        .consistencyChecker(new DomainConsistencyChecker())
                        .build());
    }

    @Test
    void builder_rejects_null_consistency_checker() {
        assertThatNullPointerException().isThrownBy(() ->
                MultiSwarmTopology.builder()
                        .registry(registry)
                        .weightedScoring(0.3, 0.6)
                        .build());
    }

    @Test
    void drain_notifications_is_idempotent() throws InterruptedException {
        registry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));
        registry.register(descriptor(remediationSwarmId, REMEDIATION_CAPS));

        topology.signalBus().publish(finding(analysisSwarmId, ANALYSIS_CAPS,
                "system-health", "node-7:healthy", 0.9));
        Thread.sleep(300);
        topology.signalBus().publish(finding(remediationSwarmId, REMEDIATION_CAPS,
                "system-health", "node-7:degraded", 0.8));
        Thread.sleep(300);

        var first = topology.drainNotifications();
        var second = topology.drainNotifications();

        assertThat(first).isNotEmpty();
        assertThat(second).isEmpty();
    }

    @Test
    void close_then_operations_do_not_throw() {
        registry.register(descriptor(analysisSwarmId, ANALYSIS_CAPS));
        topology.close();

        assertThat(topology.currentBeliefs()).isNotNull();
        assertThat(topology.drainNotifications()).isEmpty();
        assertThat(topology.hasScorer(analysisSwarmId)).isTrue();
    }
}
```

- [ ] **Step 2: Run the full test class to verify all 24 tests pass**

Run: `mvn --batch-mode test -pl agency-core -Dtest=MultiSwarmBehavioralTest`
Expected: All 24 tests pass (10 + 8 + 6)

- [ ] **Step 3: Commit**

```bash
git add agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmBehavioralTest.java
git commit -m "test(#423): behavioral e2e tests — error paths

Scenarios: unknown swarm signals silently ignored, builder validation,
drain notifications idempotency, post-close safety.

Refs casehubio/agency#423"
```

- [ ] **Step 4: Run the full multi-swarm test suite to verify no regressions**

Run: `mvn --batch-mode test -pl agency-core -Dtest="io.casehub.agency.orchestration.multiswarm.*"`
Expected: All existing multi-swarm tests still pass alongside the new behavioral tests.

## References

- [2026-11-08-behavioral-e2e-multi-swarm-design.md] — design spec this plan implements
- [MultiSwarmTopology.java:41-271] — production class under test
- [MultiSwarmTopologyBuilder.java:1-86] — builder API
- [CoordinationBus.java] — async signal dispatch with virtual threads
- [TieredCoordinationIntegrationTest.java] — existing integration tests (pattern reference)
- [TestMultiSwarmRegistry.java] — reused test helper
- [DomainConsistencyChecker.java] — entity:state contradiction detection
- [GitHub #423] — focal issue
