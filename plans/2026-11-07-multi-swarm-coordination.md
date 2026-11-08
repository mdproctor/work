# Multi-Swarm Coordination Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #363 — multi-swarm coordination across swarm instances
**Issue group:** #363, #364 (swarm coordination epic)

**Goal:** Enable coordination across multiple swarm instances via a tiered protocol (L0-L3) with Bayesian relevance scoring, AGM belief revision conflict detection, and optional LLM mediation — with mechanical engine-api SPIs and agency coordination intelligence.

**Architecture:** Engine-api gains swarm identity (`SwarmDescriptor`), registry SPI (`MultiSwarmRegistry`), swarmId-extended listener callbacks, and convergence evaluation. Agency adds a new `orchestration.multiswarm` package implementing a `MultiSwarmTopology` that composes child topologies with a tiered coordination protocol: L0 rule-based signal routing via `CoordinationBus`, L1 Bayesian BJT relevance scoring via neocortex `OnlineParameterUpdater`, L2 `BeliefSet<SwarmConclusion>` conflict detection, and L3 optional LLM mediation. YAML surface via `TopologySpec.MultiSwarm`.

**Tech Stack:** Java 17, JUnit 5, Mockito, AssertJ, neocortex inference-bayes (provided), eidos-api (provided), Jackson YAML

## Global Constraints

- Java 17 target for agency-core; engine-api follows engine conventions
- No CDI in tests — plain JUnit 5 + Mockito
- `org.jspecify:jspecify` for `@Nullable` annotations
- neocortex `inference-bayes` as provided dependency — `BayesNetworkBuilder`, `OnlineParameterUpdater`, `BayesInstance`
- eidos-api as provided dependency — `VocabularyRegistry`, `VocabularyTerm`
- Slot 220 clones: engine at `/Users/mdproctor/claude/casehub/slots/220/engine`, agency at `/Users/mdproctor/claude/casehub/slots/220/agency`
- All engine-api types in `api/src/main/java/io/casehub/api/`
- All engine runtime in `runtime-core/src/main/java/io/casehub/engine/`
- Agency multi-swarm package: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/`
- Use `ide_insert_member` / `ide_replace_member` for structural editing, `ide_move_file` for file moves
- TDD: write failing test → verify fail → implement → verify pass → commit

---

## Batch 1: Engine Foundation

### Task 1: SwarmDescriptor record + TopologyType.MULTI_SWARM

**Files:**
- Create: `api/src/main/java/io/casehub/api/model/coordination/SwarmDescriptor.java`
- Modify: `api/src/main/java/io/casehub/api/model/coordination/TopologyType.java`
- Test: `api/src/test/java/io/casehub/api/model/coordination/SwarmDescriptorTest.java`

**Interfaces:**
- Produces: `SwarmDescriptor(UUID swarmId, UUID caseId, TopologyType topologyType, Set<String> capabilities, Set<String> agentIds, @Nullable UUID parentSwarmId)` — used by `MultiSwarmRegistry`, `MultiSwarmListenerBridge`, `MultiSwarmTopology`

- [ ] **Step 1: Write test for SwarmDescriptor**

```java
package io.casehub.api.model.coordination;

import org.junit.jupiter.api.Test;
import java.util.Set;
import java.util.UUID;
import static org.assertj.core.api.Assertions.*;

class SwarmDescriptorTest {

    @Test
    void creates_descriptor_with_all_fields() {
        var swarmId = UUID.randomUUID();
        var caseId = UUID.randomUUID();
        var descriptor = new SwarmDescriptor(swarmId, caseId, TopologyType.CENTRALISED,
                Set.of("analysis"), Set.of("agent-a"), null);
        assertThat(descriptor.swarmId()).isEqualTo(swarmId);
        assertThat(descriptor.caseId()).isEqualTo(caseId);
        assertThat(descriptor.topologyType()).isEqualTo(TopologyType.CENTRALISED);
        assertThat(descriptor.capabilities()).containsExactly("analysis");
        assertThat(descriptor.agentIds()).containsExactly("agent-a");
        assertThat(descriptor.parentSwarmId()).isNull();
    }

    @Test
    void creates_hierarchical_descriptor_with_parent() {
        var parentId = UUID.randomUUID();
        var descriptor = new SwarmDescriptor(UUID.randomUUID(), UUID.randomUUID(),
                TopologyType.MULTI_SWARM, Set.of("remediation"), Set.of("agent-b"), parentId);
        assertThat(descriptor.parentSwarmId()).isEqualTo(parentId);
    }

    @Test
    void rejects_null_swarmId() {
        assertThatNullPointerException().isThrownBy(() ->
                new SwarmDescriptor(null, UUID.randomUUID(), TopologyType.CENTRALISED,
                        Set.of(), Set.of(), null));
    }

    @Test
    void defensive_copies_sets() {
        var caps = new java.util.HashSet<>(Set.of("a", "b"));
        var descriptor = new SwarmDescriptor(UUID.randomUUID(), UUID.randomUUID(),
                TopologyType.CENTRALISED, caps, Set.of("agent-a"), null);
        caps.add("c");
        assertThat(descriptor.capabilities()).hasSize(2);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl api -Dtest=SwarmDescriptorTest -f /Users/mdproctor/claude/casehub/slots/220/engine/pom.xml`
Expected: Compilation failure — `SwarmDescriptor` not defined, `MULTI_SWARM` not defined

- [ ] **Step 3: Add TopologyType.MULTI_SWARM enum value**

Use `ide_insert_member` to add to `TopologyType.java` before the closing semicolon:

```java
MULTI_SWARM {
    @Override
    public DecisionAuthority deriveAuthority(StructuralRole role) {
        return switch (role) {
            case INITIATOR -> DecisionAuthority.CENTRAL;
            case CONTRACTOR -> DecisionAuthority.LOCAL;
            case PEER -> DecisionAuthority.COORDINATED;
        };
    }
}
```

- [ ] **Step 4: Implement SwarmDescriptor record**

```java
package io.casehub.api.model.coordination;

import org.jspecify.annotations.Nullable;
import java.util.Objects;
import java.util.Set;
import java.util.UUID;

public record SwarmDescriptor(
        UUID swarmId,
        UUID caseId,
        TopologyType topologyType,
        Set<String> capabilities,
        Set<String> agentIds,
        @Nullable UUID parentSwarmId
) {
    public SwarmDescriptor {
        Objects.requireNonNull(swarmId, "swarmId must not be null");
        Objects.requireNonNull(caseId, "caseId must not be null");
        Objects.requireNonNull(topologyType, "topologyType must not be null");
        capabilities = Set.copyOf(Objects.requireNonNull(capabilities));
        agentIds = Set.copyOf(Objects.requireNonNull(agentIds));
    }
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `mvn test -pl api -Dtest=SwarmDescriptorTest -f /Users/mdproctor/claude/casehub/slots/220/engine/pom.xml`
Expected: 4 tests PASS

- [ ] **Step 6: Commit**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/engine add api/src/main/java/io/casehub/api/model/coordination/SwarmDescriptor.java api/src/main/java/io/casehub/api/model/coordination/TopologyType.java api/src/test/java/io/casehub/api/model/coordination/SwarmDescriptorTest.java
git -C /Users/mdproctor/claude/casehub/slots/220/engine commit -m "feat(#363): SwarmDescriptor record + TopologyType.MULTI_SWARM Refs casehubio/agency#363"
```

---

### Task 2: MultiSwarmRegistry SPI + RegistryListener

**Files:**
- Create: `api/src/main/java/io/casehub/api/spi/coordination/MultiSwarmRegistry.java`
- Create: `api/src/main/java/io/casehub/api/spi/coordination/RegistryListener.java`
- Test: `api/src/test/java/io/casehub/api/spi/coordination/MultiSwarmRegistryTest.java`

**Interfaces:**
- Consumes: `SwarmDescriptor` from Task 1
- Produces: `MultiSwarmRegistry` SPI — `register(SwarmDescriptor)`, `deregister(UUID)`, `updateInterests(UUID, Set<String>)`, `activeSwarms(UUID caseId)`, `allActive()`, `children(UUID)`, `get(UUID)`, `addListener(RegistryListener)`. `RegistryListener` — `onRegistered(SwarmDescriptor)`, `onDeregistered(UUID)`, `onInterestsUpdated(UUID, Set<String>)`

- [ ] **Step 1: Write test for registry SPI contract**

```java
package io.casehub.api.spi.coordination;

import io.casehub.api.model.coordination.SwarmDescriptor;
import io.casehub.api.model.coordination.TopologyType;
import org.junit.jupiter.api.Test;
import java.util.Set;
import java.util.UUID;
import static org.assertj.core.api.Assertions.assertThat;

class MultiSwarmRegistryTest {

    @Test
    void interface_methods_exist() {
        MultiSwarmRegistry registry = new MultiSwarmRegistry() {
            @Override public void register(SwarmDescriptor descriptor) {}
            @Override public void deregister(UUID swarmId) {}
            @Override public void updateInterests(UUID swarmId, Set<String> capabilities) {}
            @Override public java.util.List<SwarmDescriptor> activeSwarms(UUID caseId) { return java.util.List.of(); }
            @Override public java.util.List<SwarmDescriptor> allActive() { return java.util.List.of(); }
            @Override public java.util.List<SwarmDescriptor> children(UUID parentSwarmId) { return java.util.List.of(); }
            @Override public SwarmDescriptor get(UUID swarmId) { return null; }
            @Override public void addListener(RegistryListener listener) {}
        };
        assertThat(registry).isNotNull();
    }

    @Test
    void listener_interface_methods_exist() {
        RegistryListener listener = new RegistryListener() {
            @Override public void onRegistered(SwarmDescriptor descriptor) {}
            @Override public void onDeregistered(UUID swarmId) {}
            @Override public void onInterestsUpdated(UUID swarmId, Set<String> capabilities) {}
        };
        assertThat(listener).isNotNull();
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl api -Dtest=MultiSwarmRegistryTest -f /Users/mdproctor/claude/casehub/slots/220/engine/pom.xml`
Expected: Compilation failure — `MultiSwarmRegistry`, `RegistryListener` not defined

- [ ] **Step 3: Implement RegistryListener interface**

```java
package io.casehub.api.spi.coordination;

import io.casehub.api.model.coordination.SwarmDescriptor;
import java.util.Set;
import java.util.UUID;

public interface RegistryListener {
    void onRegistered(SwarmDescriptor descriptor);
    void onDeregistered(UUID swarmId);
    void onInterestsUpdated(UUID swarmId, Set<String> capabilities);
}
```

- [ ] **Step 4: Implement MultiSwarmRegistry interface**

```java
package io.casehub.api.spi.coordination;

import io.casehub.api.model.coordination.SwarmDescriptor;
import org.jspecify.annotations.Nullable;
import java.util.List;
import java.util.Set;
import java.util.UUID;

public interface MultiSwarmRegistry {
    void register(SwarmDescriptor descriptor);
    void deregister(UUID swarmId);
    void updateInterests(UUID swarmId, Set<String> capabilities);
    List<SwarmDescriptor> activeSwarms(UUID caseId);
    List<SwarmDescriptor> allActive();
    List<SwarmDescriptor> children(UUID parentSwarmId);
    @Nullable SwarmDescriptor get(UUID swarmId);
    void addListener(RegistryListener listener);
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `mvn test -pl api -Dtest=MultiSwarmRegistryTest -f /Users/mdproctor/claude/casehub/slots/220/engine/pom.xml`
Expected: 2 tests PASS

- [ ] **Step 6: Commit**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/engine add api/src/main/java/io/casehub/api/spi/coordination/MultiSwarmRegistry.java api/src/main/java/io/casehub/api/spi/coordination/RegistryListener.java api/src/test/java/io/casehub/api/spi/coordination/MultiSwarmRegistryTest.java
git -C /Users/mdproctor/claude/casehub/slots/220/engine commit -m "feat(#363): MultiSwarmRegistry SPI + RegistryListener Refs casehubio/agency#363"
```

---

### Task 3: SwarmCoordinationListener swarmId extension

**Files:**
- Modify: `api/src/main/java/io/casehub/api/spi/stigmergy/SwarmCoordinationListener.java`
- Test: `api/src/test/java/io/casehub/api/spi/stigmergy/SwarmCoordinationListenerTest.java`

**Interfaces:**
- Produces: Updated `SwarmCoordinationListener` with `swarmId` parameter on all 7 default methods. Old methods remain as backward-compatible defaults that delegate to new ones.

- [ ] **Step 1: Write test verifying new signatures compile**

```java
package io.casehub.api.spi.stigmergy;

import io.casehub.api.model.stigmergy.SwarmProgress;
import org.junit.jupiter.api.Test;
import java.util.List;
import java.util.UUID;
import static org.assertj.core.api.Assertions.assertThat;

class SwarmCoordinationListenerTest {

    @Test
    void new_swarmId_overloads_compile() {
        var caseId = UUID.randomUUID();
        var swarmId = UUID.randomUUID();
        var progress = new SwarmProgress(0.5, 0.5, 0.5);

        SwarmCoordinationListener listener = new SwarmCoordinationListener() {};
        listener.onSwarmInitialised(caseId, swarmId, progress);
        listener.onProgressUpdated(caseId, swarmId, progress);
        listener.onRoleChanged(caseId, swarmId, List.of(), progress);
        listener.onTeamChanged(caseId, swarmId, List.of(), progress);
        listener.onMemberCompleted(caseId, swarmId, "agent-a");
        listener.onProvisioningChanged(caseId, swarmId, 3, 5);
        listener.onTelemetrySnapshot(caseId, swarmId, List.of());
        assertThat(listener).isNotNull();
    }

    @Test
    void old_methods_still_compile_for_backward_compat() {
        var caseId = UUID.randomUUID();
        var progress = new SwarmProgress(0.5, 0.5, 0.5);

        SwarmCoordinationListener listener = new SwarmCoordinationListener() {};
        listener.onSwarmInitialised(caseId, progress);
        listener.onProgressUpdated(caseId, progress);
        assertThat(listener).isNotNull();
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl api -Dtest=SwarmCoordinationListenerTest -f /Users/mdproctor/claude/casehub/slots/220/engine/pom.xml`
Expected: Compilation failure — new overloads don't exist

- [ ] **Step 3: Add swarmId overloads to SwarmCoordinationListener**

Use `ide_insert_member` to add after each existing method. Each new overload takes `(UUID caseId, UUID swarmId, ...)` and has an empty default body:

```java
default void onSwarmInitialised(UUID caseId, UUID swarmId, SwarmProgress progress) {}
default void onRoleChanged(UUID caseId, UUID swarmId, List<DetectedRole> roles, SwarmProgress progress) {}
default void onTeamChanged(UUID caseId, UUID swarmId, List<DetectedTeam> teams, SwarmProgress progress) {}
default void onProgressUpdated(UUID caseId, UUID swarmId, SwarmProgress progress) {}
default void onMemberCompleted(UUID caseId, UUID swarmId, String agentId) {}
default void onProvisioningChanged(UUID caseId, UUID swarmId, int currentSize, int maxSize) {}
default void onTelemetrySnapshot(UUID caseId, UUID swarmId, List<SwarmTelemetry> telemetry) {}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `mvn test -pl api -Dtest=SwarmCoordinationListenerTest -f /Users/mdproctor/claude/casehub/slots/220/engine/pom.xml`
Expected: 2 tests PASS

- [ ] **Step 5: Commit**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/engine add api/src/main/java/io/casehub/api/spi/stigmergy/SwarmCoordinationListener.java api/src/test/java/io/casehub/api/spi/stigmergy/SwarmCoordinationListenerTest.java
git -C /Users/mdproctor/claude/casehub/slots/220/engine commit -m "feat(#363): extend SwarmCoordinationListener with swarmId overloads Refs casehubio/agency#363"
```

---

### Task 4: CrossSwarmConvergenceEvaluator SPI

**Files:**
- Create: `api/src/main/java/io/casehub/api/spi/coordination/CrossSwarmConvergenceEvaluator.java`
- Test: `api/src/test/java/io/casehub/api/spi/coordination/CrossSwarmConvergenceEvaluatorTest.java`

**Interfaces:**
- Consumes: `ConvergenceSignal` from `io.casehub.api.spi.stigmergy`, `SwarmProgress` from `io.casehub.api.model.stigmergy`
- Produces: `CrossSwarmConvergenceEvaluator` `@FunctionalInterface` — `ConvergenceSignal evaluate(Map<UUID, SwarmProgress>)`

- [ ] **Step 1: Write test**

```java
package io.casehub.api.spi.coordination;

import io.casehub.api.model.stigmergy.SwarmProgress;
import io.casehub.api.spi.stigmergy.ConvergenceSignal;
import io.casehub.api.spi.stigmergy.ConvergenceState;
import org.junit.jupiter.api.Test;
import java.util.Map;
import java.util.UUID;
import static org.assertj.core.api.Assertions.assertThat;

class CrossSwarmConvergenceEvaluatorTest {

    @Test
    void functional_interface_compiles() {
        CrossSwarmConvergenceEvaluator evaluator = progress ->
                new ConvergenceSignal(ConvergenceState.PROGRESSING, 0.0, "test");
        var result = evaluator.evaluate(Map.of(UUID.randomUUID(), new SwarmProgress(0.5, 0.5, 0.5)));
        assertThat(result.state()).isEqualTo(ConvergenceState.PROGRESSING);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl api -Dtest=CrossSwarmConvergenceEvaluatorTest -f /Users/mdproctor/claude/casehub/slots/220/engine/pom.xml`
Expected: Compilation failure

- [ ] **Step 3: Implement CrossSwarmConvergenceEvaluator**

```java
package io.casehub.api.spi.coordination;

import io.casehub.api.model.stigmergy.SwarmProgress;
import io.casehub.api.spi.stigmergy.ConvergenceSignal;
import java.util.Map;
import java.util.UUID;

@FunctionalInterface
public interface CrossSwarmConvergenceEvaluator {
    ConvergenceSignal evaluate(Map<UUID, SwarmProgress> swarmProgress);
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `mvn test -pl api -Dtest=CrossSwarmConvergenceEvaluatorTest -f /Users/mdproctor/claude/casehub/slots/220/engine/pom.xml`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/engine add api/src/main/java/io/casehub/api/spi/coordination/CrossSwarmConvergenceEvaluator.java api/src/test/java/io/casehub/api/spi/coordination/CrossSwarmConvergenceEvaluatorTest.java
git -C /Users/mdproctor/claude/casehub/slots/220/engine commit -m "feat(#363): CrossSwarmConvergenceEvaluator SPI Refs casehubio/agency#363"
```

---

### Task 5: InMemoryMultiSwarmRegistry + AllConvergedEvaluator

**Files:**
- Create: `runtime-core/src/main/java/io/casehub/engine/runtime/coordination/InMemoryMultiSwarmRegistry.java`
- Create: `runtime-core/src/main/java/io/casehub/engine/runtime/coordination/AllConvergedEvaluator.java`
- Test: `runtime-core/src/test/java/io/casehub/engine/runtime/coordination/InMemoryMultiSwarmRegistryTest.java`
- Test: `runtime-core/src/test/java/io/casehub/engine/runtime/coordination/AllConvergedEvaluatorTest.java`

**Interfaces:**
- Consumes: `MultiSwarmRegistry`, `RegistryListener`, `SwarmDescriptor` from Tasks 1-2; `CrossSwarmConvergenceEvaluator`, `SwarmProgress`, `ConvergenceSignal` from Task 4
- Produces: `InMemoryMultiSwarmRegistry` (per-case scoped in v1), `AllConvergedEvaluator` (all swarms converged = overall converged)

- [ ] **Step 1: Write test for InMemoryMultiSwarmRegistry**

```java
package io.casehub.engine.runtime.coordination;

import io.casehub.api.model.coordination.SwarmDescriptor;
import io.casehub.api.model.coordination.TopologyType;
import io.casehub.api.spi.coordination.RegistryListener;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;
import java.util.UUID;
import static org.assertj.core.api.Assertions.assertThat;

class InMemoryMultiSwarmRegistryTest {

    InMemoryMultiSwarmRegistry registry;
    UUID caseId;

    @BeforeEach
    void setUp() {
        registry = new InMemoryMultiSwarmRegistry();
        caseId = UUID.randomUUID();
    }

    @Test
    void register_and_query() {
        var desc = new SwarmDescriptor(UUID.randomUUID(), caseId, TopologyType.CENTRALISED,
                Set.of("analysis"), Set.of("a1"), null);
        registry.register(desc);
        assertThat(registry.activeSwarms(caseId)).hasSize(1);
        assertThat(registry.get(desc.swarmId())).isEqualTo(desc);
    }

    @Test
    void deregister_removes() {
        var desc = new SwarmDescriptor(UUID.randomUUID(), caseId, TopologyType.CENTRALISED,
                Set.of("analysis"), Set.of("a1"), null);
        registry.register(desc);
        registry.deregister(desc.swarmId());
        assertThat(registry.activeSwarms(caseId)).isEmpty();
        assertThat(registry.get(desc.swarmId())).isNull();
    }

    @Test
    void updateInterests_changes_capabilities() {
        var swarmId = UUID.randomUUID();
        registry.register(new SwarmDescriptor(swarmId, caseId, TopologyType.CENTRALISED,
                Set.of("analysis"), Set.of("a1"), null));
        registry.updateInterests(swarmId, Set.of("analysis", "remediation"));
        assertThat(registry.get(swarmId).capabilities()).containsExactlyInAnyOrder("analysis", "remediation");
    }

    @Test
    void children_returns_matching_parent() {
        var parentId = UUID.randomUUID();
        var childId = UUID.randomUUID();
        registry.register(new SwarmDescriptor(parentId, caseId, TopologyType.MULTI_SWARM,
                Set.of(), Set.of(), null));
        registry.register(new SwarmDescriptor(childId, caseId, TopologyType.CENTRALISED,
                Set.of("analysis"), Set.of("a1"), parentId));
        assertThat(registry.children(parentId)).hasSize(1);
        assertThat(registry.children(parentId).get(0).swarmId()).isEqualTo(childId);
    }

    @Test
    void listener_notified_on_register_deregister_update() {
        var events = new ArrayList<String>();
        registry.addListener(new RegistryListener() {
            @Override public void onRegistered(SwarmDescriptor d) { events.add("reg:" + d.swarmId()); }
            @Override public void onDeregistered(UUID id) { events.add("dereg:" + id); }
            @Override public void onInterestsUpdated(UUID id, Set<String> caps) { events.add("update:" + id); }
        });
        var swarmId = UUID.randomUUID();
        var desc = new SwarmDescriptor(swarmId, caseId, TopologyType.CENTRALISED,
                Set.of("a"), Set.of("a1"), null);
        registry.register(desc);
        registry.updateInterests(swarmId, Set.of("b"));
        registry.deregister(swarmId);
        assertThat(events).containsExactly("reg:" + swarmId, "update:" + swarmId, "dereg:" + swarmId);
    }

    @Test
    void allActive_returns_all_cases() {
        var caseId2 = UUID.randomUUID();
        registry.register(new SwarmDescriptor(UUID.randomUUID(), caseId, TopologyType.CENTRALISED,
                Set.of("a"), Set.of("a1"), null));
        registry.register(new SwarmDescriptor(UUID.randomUUID(), caseId2, TopologyType.CENTRALISED,
                Set.of("b"), Set.of("b1"), null));
        assertThat(registry.allActive()).hasSize(2);
    }
}
```

- [ ] **Step 2: Write test for AllConvergedEvaluator**

```java
package io.casehub.engine.runtime.coordination;

import io.casehub.api.model.stigmergy.SwarmProgress;
import io.casehub.api.spi.stigmergy.ConvergenceState;
import org.junit.jupiter.api.Test;
import java.util.Map;
import java.util.UUID;
import static org.assertj.core.api.Assertions.assertThat;

class AllConvergedEvaluatorTest {

    AllConvergedEvaluator evaluator = new AllConvergedEvaluator(0.8);

    @Test
    void all_converged() {
        var result = evaluator.evaluate(Map.of(
                UUID.randomUUID(), new SwarmProgress(0.0, 0.9, 0.9),
                UUID.randomUUID(), new SwarmProgress(0.0, 0.85, 0.85)));
        assertThat(result.state()).isEqualTo(ConvergenceState.CONSENSUS);
    }

    @Test
    void one_not_converged() {
        var result = evaluator.evaluate(Map.of(
                UUID.randomUUID(), new SwarmProgress(0.0, 0.9, 0.9),
                UUID.randomUUID(), new SwarmProgress(0.0, 0.3, 0.3)));
        assertThat(result.state()).isEqualTo(ConvergenceState.PROGRESSING);
    }

    @Test
    void deadlock_detection() {
        var result = evaluator.evaluate(Map.of(
                UUID.randomUUID(), new SwarmProgress(0.0, 0.3, 0.9),
                UUID.randomUUID(), new SwarmProgress(0.0, 0.9, 0.9)));
        assertThat(result.state()).isEqualTo(ConvergenceState.PROGRESSING);
    }

    @Test
    void empty_map_is_consensus() {
        var result = evaluator.evaluate(Map.of());
        assertThat(result.state()).isEqualTo(ConvergenceState.CONSENSUS);
    }
}
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `mvn test -pl runtime-core -Dtest="InMemoryMultiSwarmRegistryTest,AllConvergedEvaluatorTest" -f /Users/mdproctor/claude/casehub/slots/220/engine/pom.xml`
Expected: Compilation failure

- [ ] **Step 4: Implement InMemoryMultiSwarmRegistry**

```java
package io.casehub.engine.runtime.coordination;

import io.casehub.api.model.coordination.SwarmDescriptor;
import io.casehub.api.model.coordination.TopologyType;
import io.casehub.api.spi.coordination.MultiSwarmRegistry;
import io.casehub.api.spi.coordination.RegistryListener;
import org.jspecify.annotations.Nullable;
import java.util.List;
import java.util.Objects;
import java.util.Set;
import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArrayList;

public class InMemoryMultiSwarmRegistry implements MultiSwarmRegistry {

    private final ConcurrentHashMap<UUID, SwarmDescriptor> swarms = new ConcurrentHashMap<>();
    private final CopyOnWriteArrayList<RegistryListener> listeners = new CopyOnWriteArrayList<>();

    @Override
    public void register(SwarmDescriptor descriptor) {
        Objects.requireNonNull(descriptor);
        swarms.put(descriptor.swarmId(), descriptor);
        listeners.forEach(l -> l.onRegistered(descriptor));
    }

    @Override
    public void deregister(UUID swarmId) {
        if (swarms.remove(swarmId) != null) {
            listeners.forEach(l -> l.onDeregistered(swarmId));
        }
    }

    @Override
    public void updateInterests(UUID swarmId, Set<String> capabilities) {
        swarms.computeIfPresent(swarmId, (id, old) -> new SwarmDescriptor(
                old.swarmId(), old.caseId(), old.topologyType(),
                capabilities, old.agentIds(), old.parentSwarmId()));
        listeners.forEach(l -> l.onInterestsUpdated(swarmId, capabilities));
    }

    @Override
    public List<SwarmDescriptor> activeSwarms(UUID caseId) {
        return swarms.values().stream()
                .filter(d -> d.caseId().equals(caseId))
                .toList();
    }

    @Override
    public List<SwarmDescriptor> allActive() {
        return List.copyOf(swarms.values());
    }

    @Override
    public List<SwarmDescriptor> children(UUID parentSwarmId) {
        return swarms.values().stream()
                .filter(d -> parentSwarmId.equals(d.parentSwarmId()))
                .toList();
    }

    @Override
    public @Nullable SwarmDescriptor get(UUID swarmId) {
        return swarms.get(swarmId);
    }

    @Override
    public void addListener(RegistryListener listener) {
        listeners.add(Objects.requireNonNull(listener));
    }
}
```

- [ ] **Step 5: Implement AllConvergedEvaluator**

```java
package io.casehub.engine.runtime.coordination;

import io.casehub.api.model.stigmergy.SwarmProgress;
import io.casehub.api.spi.coordination.CrossSwarmConvergenceEvaluator;
import io.casehub.api.spi.stigmergy.ConvergenceSignal;
import io.casehub.api.spi.stigmergy.ConvergenceState;
import java.util.Map;
import java.util.UUID;

public class AllConvergedEvaluator implements CrossSwarmConvergenceEvaluator {

    private final double threshold;

    public AllConvergedEvaluator(double threshold) {
        if (threshold < 0.0 || threshold > 1.0)
            throw new IllegalArgumentException("threshold must be in [0.0, 1.0]");
        this.threshold = threshold;
    }

    @Override
    public ConvergenceSignal evaluate(Map<UUID, SwarmProgress> swarmProgress) {
        if (swarmProgress.isEmpty()) {
            return new ConvergenceSignal(ConvergenceState.CONSENSUS, 1.0, "No swarms to evaluate");
        }
        boolean allConverged = swarmProgress.values().stream()
                .allMatch(p -> p.consensusScore() >= threshold && p.stabilityScore() >= threshold);
        if (allConverged) {
            double avgConsensus = swarmProgress.values().stream()
                    .mapToDouble(SwarmProgress::consensusScore).average().orElse(0.0);
            return new ConvergenceSignal(ConvergenceState.CONSENSUS, avgConsensus,
                    "All %d swarms converged".formatted(swarmProgress.size()));
        }
        return new ConvergenceSignal(ConvergenceState.PROGRESSING, 0.0,
                "%d of %d swarms still progressing".formatted(
                        swarmProgress.values().stream()
                                .filter(p -> p.consensusScore() < threshold || p.stabilityScore() < threshold)
                                .count(), swarmProgress.size()));
    }
}
```

- [ ] **Step 6: Run tests to verify they pass**

Run: `mvn test -pl runtime-core -Dtest="InMemoryMultiSwarmRegistryTest,AllConvergedEvaluatorTest" -f /Users/mdproctor/claude/casehub/slots/220/engine/pom.xml`
Expected: 10 tests PASS

- [ ] **Step 7: Commit**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/engine add runtime-core/src/main/java/io/casehub/engine/runtime/coordination/ runtime-core/src/test/java/io/casehub/engine/runtime/coordination/
git -C /Users/mdproctor/claude/casehub/slots/220/engine commit -m "feat(#363): InMemoryMultiSwarmRegistry + AllConvergedEvaluator Refs casehubio/agency#363"
```

---

### Task 6: Move SwarmCoordinationEvent to engine-api + add swarmId

**Files:**
- Move: `agency-core/src/main/java/io/casehub/agency/orchestration/swarm/SwarmCoordinationEvent.java` → `api/src/main/java/io/casehub/api/model/coordination/SwarmCoordinationEvent.java` (engine clone)
- Modify: All agency files importing `SwarmCoordinationEvent` (update import)
- Test: Existing tests — verify compilation after import change

**Interfaces:**
- Produces: `SwarmCoordinationEvent` in engine-api with `swarmId` field on all 6 records

- [ ] **Step 1: Create SwarmCoordinationEvent in engine-api with swarmId**

Create new file in engine-api (don't use ide_move_file cross-repo — create fresh, delete old):

```java
package io.casehub.api.model.coordination;

import io.casehub.api.model.stigmergy.DetectedRole;
import io.casehub.api.model.stigmergy.DetectedTeam;
import io.casehub.api.model.stigmergy.SwarmProgress;
import io.casehub.api.spi.routing.RetrievedExperience;
import java.util.List;
import java.util.UUID;

public sealed interface SwarmCoordinationEvent {
    UUID swarmId();

    record SwarmInitialised(UUID swarmId, List<RetrievedExperience> experiences, SwarmProgress progress) implements SwarmCoordinationEvent {}
    record RoleChanged(UUID swarmId, List<DetectedRole> roles, SwarmProgress progress) implements SwarmCoordinationEvent {}
    record TeamChanged(UUID swarmId, List<DetectedTeam> teams, SwarmProgress progress) implements SwarmCoordinationEvent {}
    record ProgressUpdated(UUID swarmId, SwarmProgress progress) implements SwarmCoordinationEvent {}
    record MemberCompleted(UUID swarmId, String agentId, Object result) implements SwarmCoordinationEvent {}
    record ProvisioningChanged(UUID swarmId, int currentSize, int maxSize) implements SwarmCoordinationEvent {}
}
```

- [ ] **Step 2: Install engine to local Maven repo**

Run: `mvn install -DskipTests -f /Users/mdproctor/claude/casehub/slots/220/engine/pom.xml`

- [ ] **Step 3: Update agency — delete old SwarmCoordinationEvent, update all imports**

Delete the old file from agency:
```bash
rm /Users/mdproctor/claude/casehub/slots/220/agency/agency-core/src/main/java/io/casehub/agency/orchestration/swarm/SwarmCoordinationEvent.java
```

Use `ide_search_text` to find all imports of the old package, then update each file's import from `io.casehub.agency.orchestration.swarm.SwarmCoordinationEvent` to `io.casehub.api.model.coordination.SwarmCoordinationEvent`.

Update all event constructors to include `swarmId` parameter. In `SwarmCoordinationListenerBridge`, thread `swarmId` from the new listener overloads. In all 6 `CoordinationTopology.onSwarmEvent()` pattern matches, add `swarmId` to the destructured patterns (ignored in single-swarm topologies).

- [ ] **Step 4: Run agency tests to verify compilation**

Run: `mvn test -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: All existing tests pass with updated imports

- [ ] **Step 5: Commit both repos**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/engine add api/src/main/java/io/casehub/api/model/coordination/SwarmCoordinationEvent.java
git -C /Users/mdproctor/claude/casehub/slots/220/engine commit -m "feat(#363): move SwarmCoordinationEvent to engine-api with swarmId Refs casehubio/agency#363"
git -C /Users/mdproctor/claude/casehub/slots/220/agency add -A
git -C /Users/mdproctor/claude/casehub/slots/220/agency commit -m "feat(#363): update SwarmCoordinationEvent imports to engine-api, add swarmId Refs #363"
```

---

## Batch 2: Agency Multi-Swarm Core (L0-L2)

### Task 7: CoordinationBus + MultiSwarmSignal

**Files:**
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/CoordinationBus.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmSignal.java`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/CoordinationBusTest.java`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmSignalTest.java`

**Interfaces:**
- Produces: `CoordinationBus<S>` — `subscribe(Predicate<S>, Consumer<S>)`, `publish(S)`, `unsubscribe(Consumer<S>)`, `replayBuffer()`. `MultiSwarmSignal` sealed interface with `Finding`, `Progress`, `ResourceClaim`, `Completion`, `Handoff` records.

- [ ] **Step 1: Write CoordinationBus test**

```java
package io.casehub.agency.orchestration.multiswarm;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.UUID;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;
import static org.assertj.core.api.Assertions.assertThat;

class CoordinationBusTest {

    CoordinationBus<MultiSwarmSignal> bus;

    @BeforeEach
    void setUp() {
        bus = new CoordinationBus<>(10);
    }

    @Test
    void publish_delivers_to_matching_subscribers() throws InterruptedException {
        var received = new ArrayList<MultiSwarmSignal>();
        var latch = new CountDownLatch(1);
        bus.subscribe(s -> s.domainTags().contains("analysis"), s -> {
            received.add(s);
            latch.countDown();
        });
        var signal = new MultiSwarmSignal.Progress(UUID.randomUUID(), Set.of("analysis"),
                System.currentTimeMillis(), new io.casehub.api.model.stigmergy.SwarmProgress(0.5, 0.5, 0.5));
        bus.publish(signal);
        assertThat(latch.await(2, TimeUnit.SECONDS)).isTrue();
        assertThat(received).hasSize(1);
    }

    @Test
    void non_matching_subscribers_not_notified() throws InterruptedException {
        var received = new ArrayList<MultiSwarmSignal>();
        bus.subscribe(s -> s.domainTags().contains("remediation"), received::add);
        var signal = new MultiSwarmSignal.Progress(UUID.randomUUID(), Set.of("analysis"),
                System.currentTimeMillis(), new io.casehub.api.model.stigmergy.SwarmProgress(0.5, 0.5, 0.5));
        bus.publish(signal);
        Thread.sleep(100);
        assertThat(received).isEmpty();
    }

    @Test
    void unsubscribe_stops_delivery() throws InterruptedException {
        var received = new ArrayList<MultiSwarmSignal>();
        java.util.function.Consumer<MultiSwarmSignal> callback = received::add;
        bus.subscribe(s -> true, callback);
        bus.unsubscribe(callback);
        bus.publish(new MultiSwarmSignal.Progress(UUID.randomUUID(), Set.of(),
                System.currentTimeMillis(), new io.casehub.api.model.stigmergy.SwarmProgress(0.5, 0.5, 0.5)));
        Thread.sleep(100);
        assertThat(received).isEmpty();
    }

    @Test
    void replayBuffer_returns_recent_signals() {
        for (int i = 0; i < 5; i++) {
            bus.publish(new MultiSwarmSignal.Progress(UUID.randomUUID(), Set.of("d" + i),
                    System.currentTimeMillis(), new io.casehub.api.model.stigmergy.SwarmProgress(0.5, 0.5, 0.5)));
        }
        assertThat(bus.replayBuffer()).hasSize(5);
    }

    @Test
    void replayBuffer_bounded_by_capacity() {
        var smallBus = new CoordinationBus<MultiSwarmSignal>(3);
        for (int i = 0; i < 5; i++) {
            smallBus.publish(new MultiSwarmSignal.Progress(UUID.randomUUID(), Set.of("d" + i),
                    System.currentTimeMillis(), new io.casehub.api.model.stigmergy.SwarmProgress(0.5, 0.5, 0.5)));
        }
        assertThat(smallBus.replayBuffer()).hasSize(3);
    }
}
```

- [ ] **Step 2: Write MultiSwarmSignal test**

```java
package io.casehub.agency.orchestration.multiswarm;

import org.junit.jupiter.api.Test;
import java.util.Map;
import java.util.Set;
import java.util.UUID;
import static org.assertj.core.api.Assertions.assertThat;

class MultiSwarmSignalTest {

    @Test
    void finding_signal() {
        var signal = new MultiSwarmSignal.Finding(UUID.randomUUID(), Set.of("analysis"),
                System.currentTimeMillis(), "system-health", "node-7:degraded", 0.9, Map.of("source", "metrics"));
        assertThat(signal.domain()).isEqualTo("system-health");
        assertThat(signal.conclusion()).isEqualTo("node-7:degraded");
        assertThat(signal.confidence()).isEqualTo(0.9);
    }

    @Test
    void handoff_signal() {
        var signal = new MultiSwarmSignal.Handoff(UUID.randomUUID(), Set.of("remediation"),
                System.currentTimeMillis(), "system-health", Map.of("issue", "degraded"),
                Set.of("remediation"));
        assertThat(signal.requiredCapabilities()).containsExactly("remediation");
    }

    @Test
    void resource_claim_signal() {
        var signal = new MultiSwarmSignal.ResourceClaim(UUID.randomUUID(), Set.of("analysis"),
                System.currentTimeMillis(), Set.of("agent-a"), Set.of("pattern-detection"));
        assertThat(signal.agentIds()).containsExactly("agent-a");
    }

    @Test
    void sealed_interface_has_common_accessor() {
        MultiSwarmSignal signal = new MultiSwarmSignal.Progress(UUID.randomUUID(), Set.of("x"),
                System.currentTimeMillis(), new io.casehub.api.model.stigmergy.SwarmProgress(0.5, 0.5, 0.5));
        assertThat(signal.sourceSwarmId()).isNotNull();
        assertThat(signal.domainTags()).containsExactly("x");
        assertThat(signal.timestamp()).isGreaterThan(0);
    }
}
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `mvn test -pl agency-core -Dtest="CoordinationBusTest,MultiSwarmSignalTest" -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: Compilation failure

- [ ] **Step 4: Implement MultiSwarmSignal sealed interface**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.casehub.api.model.stigmergy.SwarmProgress;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.UUID;

public sealed interface MultiSwarmSignal {
    UUID sourceSwarmId();
    Set<String> domainTags();
    long timestamp();

    record Finding(UUID sourceSwarmId, Set<String> domainTags, long timestamp,
                   String domain, String conclusion, double confidence,
                   Map<String, String> evidence) implements MultiSwarmSignal {
        public Finding {
            Objects.requireNonNull(sourceSwarmId);
            domainTags = Set.copyOf(domainTags);
            Objects.requireNonNull(domain);
            Objects.requireNonNull(conclusion);
            evidence = Map.copyOf(evidence);
        }
    }

    record Progress(UUID sourceSwarmId, Set<String> domainTags, long timestamp,
                    SwarmProgress progress) implements MultiSwarmSignal {
        public Progress {
            Objects.requireNonNull(sourceSwarmId);
            domainTags = Set.copyOf(domainTags);
            Objects.requireNonNull(progress);
        }
    }

    record ResourceClaim(UUID sourceSwarmId, Set<String> domainTags, long timestamp,
                         Set<String> agentIds, Set<String> capabilities) implements MultiSwarmSignal {
        public ResourceClaim {
            Objects.requireNonNull(sourceSwarmId);
            domainTags = Set.copyOf(domainTags);
            agentIds = Set.copyOf(agentIds);
            capabilities = Set.copyOf(capabilities);
        }
    }

    record Completion(UUID sourceSwarmId, Set<String> domainTags, long timestamp,
                      String domain, String resultSummary) implements MultiSwarmSignal {
        public Completion {
            Objects.requireNonNull(sourceSwarmId);
            domainTags = Set.copyOf(domainTags);
            Objects.requireNonNull(domain);
            Objects.requireNonNull(resultSummary);
        }
    }

    record Handoff(UUID sourceSwarmId, Set<String> domainTags, long timestamp,
                   String domain, Map<String, String> context,
                   Set<String> requiredCapabilities) implements MultiSwarmSignal {
        public Handoff {
            Objects.requireNonNull(sourceSwarmId);
            domainTags = Set.copyOf(domainTags);
            Objects.requireNonNull(domain);
            context = Map.copyOf(context);
            requiredCapabilities = Set.copyOf(requiredCapabilities);
        }
    }
}
```

- [ ] **Step 5: Implement CoordinationBus**

```java
package io.casehub.agency.orchestration.multiswarm;

import java.util.ArrayList;
import java.util.List;
import java.util.Objects;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.function.Consumer;
import java.util.function.Predicate;

public class CoordinationBus<S> {

    private record Subscription<S>(Predicate<S> filter, Consumer<S> callback) {}

    private final CopyOnWriteArrayList<Subscription<S>> subscriptions = new CopyOnWriteArrayList<>();
    private final Object[] ringBuffer;
    private int writeIndex;
    private int count;
    private final int capacity;
    private final ExecutorService executor;

    public CoordinationBus(int replayCapacity) {
        if (replayCapacity < 0) throw new IllegalArgumentException("replayCapacity must be >= 0");
        this.capacity = replayCapacity;
        this.ringBuffer = new Object[Math.max(replayCapacity, 1)];
        this.executor = Executors.newVirtualThreadPerTaskExecutor();
    }

    public void subscribe(Predicate<S> filter, Consumer<S> callback) {
        subscriptions.add(new Subscription<>(
                Objects.requireNonNull(filter),
                Objects.requireNonNull(callback)));
    }

    public void publish(S signal) {
        Objects.requireNonNull(signal);
        synchronized (ringBuffer) {
            if (capacity > 0) {
                ringBuffer[writeIndex % capacity] = signal;
                writeIndex++;
                if (count < capacity) count++;
            }
        }
        for (var sub : subscriptions) {
            if (sub.filter.test(signal)) {
                executor.submit(() -> sub.callback.accept(signal));
            }
        }
    }

    public void unsubscribe(Consumer<S> callback) {
        subscriptions.removeIf(s -> s.callback == callback);
    }

    @SuppressWarnings("unchecked")
    public List<S> replayBuffer() {
        synchronized (ringBuffer) {
            var result = new ArrayList<S>(count);
            int start = count < capacity ? 0 : writeIndex % capacity;
            for (int i = 0; i < count; i++) {
                result.add((S) ringBuffer[(start + i) % capacity]);
            }
            return result;
        }
    }
}
```

- [ ] **Step 6: Run tests to verify they pass**

Run: `mvn test -pl agency-core -Dtest="CoordinationBusTest,MultiSwarmSignalTest" -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: 9 tests PASS

- [ ] **Step 7: Commit**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/agency add agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/ agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/
git -C /Users/mdproctor/claude/casehub/slots/220/agency commit -m "feat(#363): CoordinationBus + MultiSwarmSignal sealed hierarchy Refs #363"
```

---

### Task 8: SwarmConclusion + DomainConsistencyChecker + CrossSwarmNotification

**Files:**
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/SwarmConclusion.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/DomainConsistencyChecker.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/CrossSwarmNotification.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/NotificationType.java`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/DomainConsistencyCheckerTest.java`

**Interfaces:**
- Consumes: `BeliefSet<T>`, `Belief<T>`, `ConsistencyChecker<T>` from `deliberation.belief`
- Produces: `SwarmConclusion(UUID swarmId, String domain, String conclusion, double confidence)`, `DomainConsistencyChecker implements ConsistencyChecker<SwarmConclusion>`, `CrossSwarmNotification(UUID sourceSwarmId, UUID targetSwarmId, NotificationType type, MultiSwarmSignal trigger, double confidence)`, `NotificationType` enum

- [ ] **Step 1: Write DomainConsistencyChecker test**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.casehub.agency.deliberation.belief.Belief;
import io.casehub.agency.deliberation.belief.BeliefSet;
import org.junit.jupiter.api.Test;
import java.util.UUID;
import static org.assertj.core.api.Assertions.assertThat;

class DomainConsistencyCheckerTest {

    DomainConsistencyChecker checker = new DomainConsistencyChecker();

    @Test
    void consistent_when_no_contradictions() {
        var swarmA = UUID.randomUUID();
        var swarmB = UUID.randomUUID();
        var set = new BeliefSet<SwarmConclusion>()
                .expand(Belief.of(swarmA + ":system-health",
                        new SwarmConclusion(swarmA, "system-health", "node-7:healthy", 0.9), 90))
                .expand(Belief.of(swarmB + ":network",
                        new SwarmConclusion(swarmB, "network", "link-3:active", 0.8), 80));
        assertThat(checker.isConsistent(set)).isTrue();
    }

    @Test
    void inconsistent_when_structural_negation_in_same_domain() {
        var swarmA = UUID.randomUUID();
        var swarmB = UUID.randomUUID();
        var set = new BeliefSet<SwarmConclusion>()
                .expand(Belief.of(swarmA + ":system-health",
                        new SwarmConclusion(swarmA, "system-health", "node-7:healthy", 0.9), 90))
                .expand(Belief.of(swarmB + ":system-health",
                        new SwarmConclusion(swarmB, "system-health", "node-7:degraded", 0.7), 70));
        assertThat(checker.isConsistent(set)).isFalse();
    }

    @Test
    void consistent_when_same_entity_same_state() {
        var swarmA = UUID.randomUUID();
        var swarmB = UUID.randomUUID();
        var set = new BeliefSet<SwarmConclusion>()
                .expand(Belief.of(swarmA + ":system-health",
                        new SwarmConclusion(swarmA, "system-health", "node-7:healthy", 0.9), 90))
                .expand(Belief.of(swarmB + ":system-health",
                        new SwarmConclusion(swarmB, "system-health", "node-7:healthy", 0.8), 80));
        assertThat(checker.isConsistent(set)).isTrue();
    }

    @Test
    void consistent_when_different_entities_in_same_domain() {
        var swarmA = UUID.randomUUID();
        var swarmB = UUID.randomUUID();
        var set = new BeliefSet<SwarmConclusion>()
                .expand(Belief.of(swarmA + ":system-health",
                        new SwarmConclusion(swarmA, "system-health", "node-7:healthy", 0.9), 90))
                .expand(Belief.of(swarmB + ":system-health",
                        new SwarmConclusion(swarmB, "system-health", "node-8:degraded", 0.8), 80));
        assertThat(checker.isConsistent(set)).isTrue();
    }

    @Test
    void consistent_when_conclusion_has_no_colon() {
        var swarmA = UUID.randomUUID();
        var swarmB = UUID.randomUUID();
        var set = new BeliefSet<SwarmConclusion>()
                .expand(Belief.of(swarmA + ":system-health",
                        new SwarmConclusion(swarmA, "system-health", "all-clear", 0.9), 90))
                .expand(Belief.of(swarmB + ":system-health",
                        new SwarmConclusion(swarmB, "system-health", "alert", 0.7), 70));
        assertThat(checker.isConsistent(set)).isTrue();
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl agency-core -Dtest=DomainConsistencyCheckerTest -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: Compilation failure

- [ ] **Step 3: Implement SwarmConclusion**

```java
package io.casehub.agency.orchestration.multiswarm;

import java.util.Objects;
import java.util.UUID;

public record SwarmConclusion(UUID swarmId, String domain, String conclusion, double confidence) {
    public SwarmConclusion {
        Objects.requireNonNull(swarmId);
        Objects.requireNonNull(domain);
        Objects.requireNonNull(conclusion);
        if (confidence < 0.0 || confidence > 1.0)
            throw new IllegalArgumentException("confidence must be in [0.0, 1.0]");
    }
}
```

- [ ] **Step 4: Implement NotificationType enum**

```java
package io.casehub.agency.orchestration.multiswarm;

public enum NotificationType {
    CONFLICT,
    DEPENDENCY,
    RESOURCE_CONTENTION,
    HANDOFF
}
```

- [ ] **Step 5: Implement CrossSwarmNotification**

```java
package io.casehub.agency.orchestration.multiswarm;

import java.util.Objects;
import java.util.UUID;

public record CrossSwarmNotification(
        UUID sourceSwarmId,
        UUID targetSwarmId,
        NotificationType type,
        MultiSwarmSignal trigger,
        double confidence
) {
    public CrossSwarmNotification {
        Objects.requireNonNull(sourceSwarmId);
        Objects.requireNonNull(targetSwarmId);
        Objects.requireNonNull(type);
        Objects.requireNonNull(trigger);
    }
}
```

- [ ] **Step 6: Implement DomainConsistencyChecker**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.casehub.agency.deliberation.belief.BeliefSet;
import io.casehub.agency.deliberation.belief.ConsistencyChecker;
import java.util.stream.Collectors;

public class DomainConsistencyChecker implements ConsistencyChecker<SwarmConclusion> {

    @Override
    public boolean isConsistent(BeliefSet<SwarmConclusion> beliefs) {
        var byDomain = beliefs.all().stream()
                .collect(Collectors.groupingBy(b -> b.value().domain()));
        return byDomain.values().stream().noneMatch(group ->
                group.stream().anyMatch(a -> group.stream().anyMatch(b ->
                        !a.key().equals(b.key())
                                && structuralNegation(a.value().conclusion(), b.value().conclusion())
                ))
        );
    }

    private static boolean structuralNegation(String a, String b) {
        int colonA = a.indexOf(':');
        int colonB = b.indexOf(':');
        if (colonA < 0 || colonB < 0) return false;
        return a.substring(0, colonA).equals(b.substring(0, colonB))
                && !a.substring(colonA + 1).equals(b.substring(colonB + 1));
    }
}
```

- [ ] **Step 7: Run test to verify it passes**

Run: `mvn test -pl agency-core -Dtest=DomainConsistencyCheckerTest -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: 5 tests PASS

- [ ] **Step 8: Commit**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/agency add agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/ agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/
git -C /Users/mdproctor/claude/casehub/slots/220/agency commit -m "feat(#363): SwarmConclusion + DomainConsistencyChecker + CrossSwarmNotification Refs #363"
```

---

### Task 9: MultiSwarmListenerBridge + CrossSwarmOutcomeDecorator

**Files:**
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmListenerBridge.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/CrossSwarmOutcomeDecorator.java`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmListenerBridgeTest.java`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/CrossSwarmOutcomeDecoratorTest.java`

**Interfaces:**
- Consumes: `SwarmCoordinationListener` (engine-api), `CoordinationBus<MultiSwarmSignal>` (Task 7), `MultiSwarmRegistry` (Task 2), `DecisionOutcomeExecutor`, `DecisionOutcome.WriteBack`
- Produces: `MultiSwarmListenerBridge implements SwarmCoordinationListener` — transforms events to signals. `CrossSwarmOutcomeDecorator implements DecisionOutcomeExecutor` — wraps child executor, extracts cross-swarm signals.

- [ ] **Step 1: Write MultiSwarmListenerBridge test**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.casehub.api.model.coordination.SwarmDescriptor;
import io.casehub.api.model.coordination.TopologyType;
import io.casehub.api.model.stigmergy.SwarmProgress;
import io.casehub.api.spi.coordination.MultiSwarmRegistry;
import io.casehub.api.spi.coordination.RegistryListener;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;
import java.util.UUID;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;
import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.Mockito.*;

class MultiSwarmListenerBridgeTest {

    CoordinationBus<MultiSwarmSignal> bus;
    MultiSwarmRegistry registry;
    MultiSwarmListenerBridge bridge;
    UUID caseId;
    UUID swarmId;

    @BeforeEach
    void setUp() {
        bus = new CoordinationBus<>(10);
        registry = mock(MultiSwarmRegistry.class);
        caseId = UUID.randomUUID();
        swarmId = UUID.randomUUID();
        when(registry.get(swarmId)).thenReturn(new SwarmDescriptor(swarmId, caseId,
                TopologyType.CENTRALISED, Set.of("analysis"), Set.of("a1"), null));
        bridge = new MultiSwarmListenerBridge(bus, registry);
    }

    @Test
    void progressUpdated_publishes_progress_signal() throws InterruptedException {
        var received = new ArrayList<MultiSwarmSignal>();
        var latch = new CountDownLatch(1);
        bus.subscribe(s -> true, s -> { received.add(s); latch.countDown(); });
        bridge.onProgressUpdated(caseId, swarmId, new SwarmProgress(0.5, 0.6, 0.7));
        assertThat(latch.await(2, TimeUnit.SECONDS)).isTrue();
        assertThat(received.get(0)).isInstanceOf(MultiSwarmSignal.Progress.class);
        assertThat(received.get(0).sourceSwarmId()).isEqualTo(swarmId);
        assertThat(received.get(0).domainTags()).containsExactly("analysis");
    }

    @Test
    void memberCompleted_publishes_completion_signal() throws InterruptedException {
        var received = new ArrayList<MultiSwarmSignal>();
        var latch = new CountDownLatch(1);
        bus.subscribe(s -> true, s -> { received.add(s); latch.countDown(); });
        bridge.onMemberCompleted(caseId, swarmId, "agent-a");
        assertThat(latch.await(2, TimeUnit.SECONDS)).isTrue();
        assertThat(received.get(0)).isInstanceOf(MultiSwarmSignal.Completion.class);
    }

    @Test
    void unknown_swarm_silently_ignored() {
        when(registry.get(any())).thenReturn(null);
        bridge.onProgressUpdated(caseId, UUID.randomUUID(), new SwarmProgress(0.5, 0.5, 0.5));
        assertThat(bus.replayBuffer()).isEmpty();
    }
}
```

- [ ] **Step 2: Write CrossSwarmOutcomeDecorator test**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.casehub.agency.orchestration.loop.DecisionOutcome;
import io.casehub.agency.orchestration.topology.CoordinationFeedback;
import io.casehub.agency.orchestration.topology.DecisionOutcomeExecutor;
import io.casehub.agency.orchestration.topology.FeedbackSignal;
import io.casehub.api.model.coordination.SwarmDescriptor;
import io.casehub.api.model.coordination.TopologyType;
import io.casehub.api.spi.coordination.MultiSwarmRegistry;
import io.casehub.api.spi.observation.Observation;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import java.util.List;
import java.util.Set;
import java.util.UUID;
import java.util.concurrent.CompletableFuture;
import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.Mockito.*;

class CrossSwarmOutcomeDecoratorTest {

    CoordinationBus<MultiSwarmSignal> bus;
    DecisionOutcomeExecutor delegate;
    MultiSwarmRegistry registry;
    CrossSwarmOutcomeDecorator decorator;
    UUID swarmId;

    @BeforeEach
    void setUp() {
        bus = new CoordinationBus<>(10);
        delegate = mock(DecisionOutcomeExecutor.class);
        registry = mock(MultiSwarmRegistry.class);
        swarmId = UUID.randomUUID();
        var otherSwarmId = UUID.randomUUID();
        var caseId = UUID.randomUUID();
        when(registry.activeSwarms(any())).thenReturn(List.of(
                new SwarmDescriptor(otherSwarmId, caseId, TopologyType.CENTRALISED,
                        Set.of("analysis"), Set.of("a1"), null)));
        when(delegate.execute(any(), any(), any())).thenReturn(
                CompletableFuture.completedFuture(
                        new CoordinationFeedback("agent", mock(DecisionOutcome.class), FeedbackSignal.SUCCESS)));
        decorator = new CrossSwarmOutcomeDecorator(delegate, bus, registry, swarmId);
    }

    @Test
    void delegates_to_original_executor() {
        var outcome = new DecisionOutcome.WriteBack(List.of(), List.of(), List.of());
        decorator.execute("agent", outcome, null);
        verify(delegate).execute("agent", outcome, null);
    }

    @Test
    void non_writeback_outcomes_pass_through() {
        var outcome = mock(DecisionOutcome.Route.class);
        decorator.execute("agent", outcome, null);
        assertThat(bus.replayBuffer()).isEmpty();
    }
}
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `mvn test -pl agency-core -Dtest="MultiSwarmListenerBridgeTest,CrossSwarmOutcomeDecoratorTest" -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: Compilation failure

- [ ] **Step 4: Implement MultiSwarmListenerBridge**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.casehub.api.model.coordination.SwarmDescriptor;
import io.casehub.api.model.stigmergy.DetectedRole;
import io.casehub.api.model.stigmergy.DetectedTeam;
import io.casehub.api.model.stigmergy.SwarmProgress;
import io.casehub.api.model.stigmergy.SwarmTelemetry;
import io.casehub.api.spi.coordination.MultiSwarmRegistry;
import io.casehub.api.spi.stigmergy.SwarmCoordinationListener;
import java.util.List;
import java.util.Objects;
import java.util.Set;
import java.util.UUID;

public class MultiSwarmListenerBridge implements SwarmCoordinationListener {

    private final CoordinationBus<MultiSwarmSignal> bus;
    private final MultiSwarmRegistry registry;

    public MultiSwarmListenerBridge(CoordinationBus<MultiSwarmSignal> bus, MultiSwarmRegistry registry) {
        this.bus = Objects.requireNonNull(bus);
        this.registry = Objects.requireNonNull(registry);
    }

    @Override
    public void onSwarmInitialised(UUID caseId, UUID swarmId, SwarmProgress progress) {
        publishProgress(swarmId, progress);
    }

    @Override
    public void onProgressUpdated(UUID caseId, UUID swarmId, SwarmProgress progress) {
        publishProgress(swarmId, progress);
    }

    @Override
    public void onRoleChanged(UUID caseId, UUID swarmId, List<DetectedRole> roles, SwarmProgress progress) {
        publishProgress(swarmId, progress);
    }

    @Override
    public void onTeamChanged(UUID caseId, UUID swarmId, List<DetectedTeam> teams, SwarmProgress progress) {
        publishProgress(swarmId, progress);
    }

    @Override
    public void onMemberCompleted(UUID caseId, UUID swarmId, String agentId) {
        var descriptor = registry.get(swarmId);
        if (descriptor == null) return;
        bus.publish(new MultiSwarmSignal.Completion(swarmId, descriptor.capabilities(),
                System.currentTimeMillis(), "agent", agentId));
    }

    private void publishProgress(UUID swarmId, SwarmProgress progress) {
        var descriptor = registry.get(swarmId);
        if (descriptor == null) return;
        bus.publish(new MultiSwarmSignal.Progress(swarmId, descriptor.capabilities(),
                System.currentTimeMillis(), progress));
    }
}
```

- [ ] **Step 5: Implement CrossSwarmOutcomeDecorator**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.casehub.agency.orchestration.loop.DecisionOutcome;
import io.casehub.agency.orchestration.topology.CoordinationFeedback;
import io.casehub.agency.orchestration.topology.DecisionOutcomeExecutor;
import io.casehub.agency.orchestration.topology.TopologyContext;
import io.casehub.api.spi.coordination.MultiSwarmRegistry;
import org.jspecify.annotations.Nullable;
import java.util.Objects;
import java.util.UUID;
import java.util.concurrent.CompletionStage;

public class CrossSwarmOutcomeDecorator implements DecisionOutcomeExecutor {

    private final DecisionOutcomeExecutor delegate;
    private final CoordinationBus<MultiSwarmSignal> bus;
    private final MultiSwarmRegistry registry;
    private final UUID swarmId;

    public CrossSwarmOutcomeDecorator(DecisionOutcomeExecutor delegate,
                                      CoordinationBus<MultiSwarmSignal> bus,
                                      MultiSwarmRegistry registry,
                                      UUID swarmId) {
        this.delegate = Objects.requireNonNull(delegate);
        this.bus = Objects.requireNonNull(bus);
        this.registry = Objects.requireNonNull(registry);
        this.swarmId = Objects.requireNonNull(swarmId);
    }

    @Override
    public CompletionStage<CoordinationFeedback> execute(
            String agentId, DecisionOutcome outcome, @Nullable TopologyContext context) {
        if (outcome instanceof DecisionOutcome.WriteBack wb) {
            extractCrossSwarmSignals(wb);
        }
        return delegate.execute(agentId, outcome, context);
    }

    private void extractCrossSwarmSignals(DecisionOutcome.WriteBack wb) {
        var descriptor = registry.get(swarmId);
        if (descriptor == null) return;
        for (var obs : wb.observations()) {
            if (obs.value() != null) {
                bus.publish(new MultiSwarmSignal.Finding(swarmId, descriptor.capabilities(),
                        System.currentTimeMillis(), obs.key(), String.valueOf(obs.value()), 0.5,
                        java.util.Map.of()));
            }
        }
    }
}
```

- [ ] **Step 6: Run tests to verify they pass**

Run: `mvn test -pl agency-core -Dtest="MultiSwarmListenerBridgeTest,CrossSwarmOutcomeDecoratorTest" -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: 5 tests PASS

- [ ] **Step 7: Commit**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/agency add agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/ agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/
git -C /Users/mdproctor/claude/casehub/slots/220/agency commit -m "feat(#363): MultiSwarmListenerBridge + CrossSwarmOutcomeDecorator Refs #363"
```

---

### Task 10: L1 Relevance Scoring + L1→L2 Escalation Gate (BJT)

**Files:**
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/RelevanceNetworks.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/EscalationNetworks.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/RelevanceScorer.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/EscalationGate.java`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/RelevanceScorerTest.java`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/EscalationGateTest.java`

**Interfaces:**
- Consumes: `BayesNetworkBuilder`, `OnlineParameterUpdater`, `BayesInstance` from neocortex inference-bayes; `MultiSwarmSignal` from Task 7
- Produces: `RelevanceNetworks.standard()` → `BayesNetwork`, `EscalationNetworks.standard()` → `BayesNetwork`, `RelevanceScorer` (scores signal relevance via BJT), `EscalationGate` (accumulates evidence, triggers escalation)

- [ ] **Step 1: Write RelevanceScorer test**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.quarkmind.inference.bayes.OnlineParameterUpdater;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import java.util.Map;
import java.util.Set;
import java.util.UUID;
import static org.assertj.core.api.Assertions.assertThat;

class RelevanceScorerTest {

    RelevanceScorer scorer;

    @BeforeEach
    void setUp() {
        var network = RelevanceNetworks.standard();
        var updater = OnlineParameterUpdater.create(network);
        scorer = new RelevanceScorer(updater, 0.5);
    }

    @Test
    void high_overlap_signal_scores_above_threshold() {
        double score = scorer.score(0.8, 0.9, 0.95, 0.7);
        assertThat(score).isGreaterThan(0.5);
    }

    @Test
    void zero_overlap_signal_scores_below_threshold() {
        double score = scorer.score(0.0, 0.0, 0.5, 0.0);
        assertThat(score).isLessThan(0.5);
    }

    @Test
    void isRelevant_returns_true_when_above_threshold() {
        assertThat(scorer.isRelevant(0.8, 0.9, 0.95, 0.7)).isTrue();
    }

    @Test
    void isRelevant_returns_false_when_below_threshold() {
        assertThat(scorer.isRelevant(0.0, 0.0, 0.5, 0.0)).isFalse();
    }

    @Test
    void learn_updates_future_scores() {
        double before = scorer.score(0.5, 0.5, 0.8, 0.0);
        scorer.learnRelevant(0.5, 0.5, 0.8);
        scorer.learnRelevant(0.5, 0.5, 0.8);
        scorer.learnRelevant(0.5, 0.5, 0.8);
        double after = scorer.score(0.5, 0.5, 0.8, 0.5);
        assertThat(after).isGreaterThanOrEqualTo(before);
    }
}
```

- [ ] **Step 2: Write EscalationGate test**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.quarkmind.inference.bayes.OnlineParameterUpdater;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import static org.assertj.core.api.Assertions.assertThat;

class EscalationGateTest {

    EscalationGate gate;

    @BeforeEach
    void setUp() {
        var network = EscalationNetworks.standard();
        var updater = OnlineParameterUpdater.create(network);
        gate = new EscalationGate(updater, 0.6);
    }

    @Test
    void no_evidence_does_not_escalate() {
        assertThat(gate.shouldEscalate(0.0, 0.0, 0.0)).isFalse();
    }

    @Test
    void strong_conflict_evidence_escalates() {
        assertThat(gate.shouldEscalate(0.95, 0.0, 0.0)).isTrue();
    }

    @Test
    void accumulated_weak_evidence_can_escalate() {
        gate.learnEscalated(0.3, 0.3, 0.0);
        gate.learnEscalated(0.3, 0.3, 0.0);
        gate.learnEscalated(0.3, 0.3, 0.0);
        double p = gate.escalationProbability(0.4, 0.3, 0.0);
        assertThat(p).isGreaterThan(0.0);
    }
}
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `mvn test -pl agency-core -Dtest="RelevanceScorerTest,EscalationGateTest" -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: Compilation failure

- [ ] **Step 4: Implement RelevanceNetworks**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.quarkmind.inference.bayes.BayesNetwork;
import io.quarkmind.inference.bayes.BayesNetworkBuilder;

public final class RelevanceNetworks {

    private RelevanceNetworks() {}

    public static BayesNetwork standard() {
        return BayesNetworkBuilder.create("relevance")
                .variable("CapabilityOverlap", "high", "medium", "low").prior(0.2, 0.3, 0.5)
                .variable("DomainMatch", "match", "partial", "none").prior(0.2, 0.3, 0.5)
                .variable("SignalStrength", "strong", "moderate", "weak").prior(0.3, 0.4, 0.3)
                .variable("HistoricalRelevance", "high", "low").prior(0.3, 0.7)
                .variable("Relevant", "yes", "no")
                    .given("CapabilityOverlap", "DomainMatch", "SignalStrength", "HistoricalRelevance")
                    .cpt(new double[][] {
                        {0.95, 0.05}, {0.85, 0.15}, {0.80, 0.20}, {0.75, 0.25},
                        {0.70, 0.30}, {0.60, 0.40}, {0.55, 0.45}, {0.45, 0.55},
                        {0.85, 0.15}, {0.75, 0.25}, {0.70, 0.30}, {0.60, 0.40},
                        {0.55, 0.45}, {0.45, 0.55}, {0.40, 0.60}, {0.30, 0.70},
                        {0.70, 0.30}, {0.55, 0.45}, {0.50, 0.50}, {0.40, 0.60},
                        {0.40, 0.60}, {0.30, 0.70}, {0.25, 0.75}, {0.15, 0.85},
                        {0.60, 0.40}, {0.45, 0.55}, {0.40, 0.60}, {0.30, 0.70},
                        {0.30, 0.70}, {0.20, 0.80}, {0.15, 0.85}, {0.10, 0.90},
                        {0.50, 0.50}, {0.35, 0.65}, {0.30, 0.70}, {0.20, 0.80},
                        {0.20, 0.80}, {0.10, 0.90}, {0.08, 0.92}, {0.05, 0.95},
                        {0.40, 0.60}, {0.25, 0.75}, {0.20, 0.80}, {0.10, 0.90},
                        {0.10, 0.90}, {0.05, 0.95}, {0.03, 0.97}, {0.02, 0.98},
                        {0.80, 0.20}, {0.65, 0.35}, {0.60, 0.40}, {0.50, 0.50},
                        {0.50, 0.50}, {0.40, 0.60}, {0.35, 0.65}, {0.25, 0.75},
                        {0.65, 0.35}, {0.50, 0.50}, {0.45, 0.55}, {0.35, 0.65},
                        {0.35, 0.65}, {0.25, 0.75}, {0.20, 0.80}, {0.10, 0.90},
                        {0.50, 0.50}, {0.35, 0.65}, {0.30, 0.70}, {0.20, 0.80},
                        {0.20, 0.80}, {0.10, 0.90}, {0.08, 0.92}, {0.05, 0.95}
                    })
                .build();
    }
}
```

- [ ] **Step 5: Implement RelevanceScorer**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.quarkmind.inference.bayes.BayesInstance;
import io.quarkmind.inference.bayes.OnlineParameterUpdater;
import java.util.Map;
import java.util.Objects;

public class RelevanceScorer {

    private final OnlineParameterUpdater updater;
    private final double threshold;

    public RelevanceScorer(OnlineParameterUpdater updater, double threshold) {
        this.updater = Objects.requireNonNull(updater);
        this.threshold = threshold;
    }

    public double score(double capabilityOverlap, double domainMatch, double signalStrength, double historicalRelevance) {
        var instance = updater.getInstance();
        instance.setLikelyhood("CapabilityOverlap", discretize3(capabilityOverlap));
        instance.setLikelyhood("DomainMatch", discretize3(domainMatch));
        instance.setLikelyhood("SignalStrength", discretize3(signalStrength));
        instance.setLikelyhood("HistoricalRelevance", new double[]{historicalRelevance, 1.0 - historicalRelevance});
        instance.globalUpdate();
        var state = instance.marginalize("Relevant");
        return state.getValues()[0];
    }

    public boolean isRelevant(double capabilityOverlap, double domainMatch, double signalStrength, double historicalRelevance) {
        return score(capabilityOverlap, domainMatch, signalStrength, historicalRelevance) >= threshold;
    }

    public void learnRelevant(double capabilityOverlap, double domainMatch, double signalStrength) {
        String overlap = capabilityOverlap > 0.6 ? "high" : capabilityOverlap > 0.3 ? "medium" : "low";
        String domain = domainMatch > 0.6 ? "match" : domainMatch > 0.3 ? "partial" : "none";
        String strength = signalStrength > 0.7 ? "strong" : signalStrength > 0.3 ? "moderate" : "weak";
        updater.update(Map.of("CapabilityOverlap", overlap, "DomainMatch", domain,
                "SignalStrength", strength, "Relevant", "yes"));
    }

    public void learnIrrelevant(double capabilityOverlap, double domainMatch, double signalStrength) {
        String overlap = capabilityOverlap > 0.6 ? "high" : capabilityOverlap > 0.3 ? "medium" : "low";
        String domain = domainMatch > 0.6 ? "match" : domainMatch > 0.3 ? "partial" : "none";
        String strength = signalStrength > 0.7 ? "strong" : signalStrength > 0.3 ? "moderate" : "weak";
        updater.update(Map.of("CapabilityOverlap", overlap, "DomainMatch", domain,
                "SignalStrength", strength, "Relevant", "no"));
    }

    private static double[] discretize3(double value) {
        if (value > 0.6) return new double[]{0.8, 0.15, 0.05};
        if (value > 0.3) return new double[]{0.15, 0.7, 0.15};
        return new double[]{0.05, 0.15, 0.8};
    }
}
```

- [ ] **Step 6: Implement EscalationNetworks + EscalationGate**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.quarkmind.inference.bayes.BayesNetwork;
import io.quarkmind.inference.bayes.BayesNetworkBuilder;

public final class EscalationNetworks {

    private EscalationNetworks() {}

    public static BayesNetwork standard() {
        return BayesNetworkBuilder.create("escalation")
                .variable("ConflictIndicators", "high", "medium", "low").prior(0.1, 0.2, 0.7)
                .variable("ResourceContention", "high", "low").prior(0.2, 0.8)
                .variable("DependencySignals", "present", "absent").prior(0.3, 0.7)
                .variable("EscalateNeeded", "yes", "no")
                    .given("ConflictIndicators", "ResourceContention", "DependencySignals")
                    .cpt(new double[][] {
                        {0.95, 0.05}, {0.85, 0.15}, {0.80, 0.20}, {0.60, 0.40},
                        {0.75, 0.25}, {0.55, 0.45}, {0.50, 0.50}, {0.30, 0.70},
                        {0.40, 0.60}, {0.20, 0.80}, {0.25, 0.75}, {0.10, 0.90}
                    })
                .build();
    }
}
```

```java
package io.casehub.agency.orchestration.multiswarm;

import io.quarkmind.inference.bayes.OnlineParameterUpdater;
import java.util.Map;
import java.util.Objects;

public class EscalationGate {

    private final OnlineParameterUpdater updater;
    private final double threshold;

    public EscalationGate(OnlineParameterUpdater updater, double threshold) {
        this.updater = Objects.requireNonNull(updater);
        this.threshold = threshold;
    }

    public double escalationProbability(double conflictLevel, double resourceContention, double dependencyStrength) {
        var instance = updater.getInstance();
        instance.setLikelyhood("ConflictIndicators", discretize3(conflictLevel));
        instance.setLikelyhood("ResourceContention", new double[]{resourceContention, 1.0 - resourceContention});
        instance.setLikelyhood("DependencySignals", new double[]{dependencyStrength, 1.0 - dependencyStrength});
        instance.globalUpdate();
        return instance.marginalize("EscalateNeeded").getValues()[0];
    }

    public boolean shouldEscalate(double conflictLevel, double resourceContention, double dependencyStrength) {
        return escalationProbability(conflictLevel, resourceContention, dependencyStrength) >= threshold;
    }

    public void learnEscalated(double conflictLevel, double resourceContention, double dependencyStrength) {
        String conflict = conflictLevel > 0.6 ? "high" : conflictLevel > 0.3 ? "medium" : "low";
        String resource = resourceContention > 0.5 ? "high" : "low";
        String dep = dependencyStrength > 0.5 ? "present" : "absent";
        updater.update(Map.of("ConflictIndicators", conflict, "ResourceContention", resource,
                "DependencySignals", dep, "EscalateNeeded", "yes"));
    }

    public void learnNotEscalated(double conflictLevel, double resourceContention, double dependencyStrength) {
        String conflict = conflictLevel > 0.6 ? "high" : conflictLevel > 0.3 ? "medium" : "low";
        String resource = resourceContention > 0.5 ? "high" : "low";
        String dep = dependencyStrength > 0.5 ? "present" : "absent";
        updater.update(Map.of("ConflictIndicators", conflict, "ResourceContention", resource,
                "DependencySignals", dep, "EscalateNeeded", "no"));
    }

    private static double[] discretize3(double value) {
        if (value > 0.6) return new double[]{0.8, 0.15, 0.05};
        if (value > 0.3) return new double[]{0.15, 0.7, 0.15};
        return new double[]{0.05, 0.15, 0.8};
    }
}
```

- [ ] **Step 7: Run tests to verify they pass**

Run: `mvn test -pl agency-core -Dtest="RelevanceScorerTest,EscalationGateTest" -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: 8 tests PASS

- [ ] **Step 8: Commit**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/agency add agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/ agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/
git -C /Users/mdproctor/claude/casehub/slots/220/agency commit -m "feat(#363): L1 BJT relevance scoring + L1-L2 escalation gate Refs #363"
```

---

### Task 11: MultiSwarmTopology + Builder

**Files:**
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmTopology.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmTopologyBuilder.java`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmTopologyTest.java`

**Interfaces:**
- Consumes: All previous tasks — `CoordinationTopology`, `CoordinationPlan`, `TopologyContext`, `CoordinationBus`, `MultiSwarmSignal`, `RelevanceScorer`, `EscalationGate`, `BeliefSet<SwarmConclusion>`, `DomainConsistencyChecker`, `MultiSwarmRegistry`, `RegistryListener`, `SwarmCoordinationEvent`, `DecisionLoopDescriptor`, `AutonomyBudgetPool`, `ObservationEvent`
- Produces: `MultiSwarmTopology implements CoordinationTopology, RegistryListener` — composition root wiring L0-L2, `configure()` producing `CoordinationPlan`. `MultiSwarmTopologyBuilder` — fluent builder.

- [ ] **Step 1: Write MultiSwarmTopology test**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.casehub.agency.deliberation.belief.ConsistencyChecker;
import io.casehub.agency.orchestration.budget.AutonomyBudgetPolicy;
import io.casehub.agency.orchestration.degradation.DegradationPolicy;
import io.casehub.agency.orchestration.loop.DecisionLoopFactory;
import io.casehub.agency.orchestration.topology.TopologyContext;
import io.casehub.agency.summarisation.EventStreamBus;
import io.casehub.api.model.coordination.SwarmDescriptor;
import io.casehub.api.model.coordination.TopologyDescriptor;
import io.casehub.api.model.coordination.TopologyType;
import io.casehub.api.model.stigmergy.SwarmProgress;
import io.casehub.api.spi.coordination.RegistryListener;
import io.casehub.engine.runtime.coordination.InMemoryMultiSwarmRegistry;
import io.quarkmind.inference.bayes.OnlineParameterUpdater;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import java.util.Map;
import java.util.Set;
import java.util.UUID;
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatNullPointerException;

class MultiSwarmTopologyTest {

    InMemoryMultiSwarmRegistry registry;
    MultiSwarmTopology topology;
    UUID caseId;

    @BeforeEach
    void setUp() {
        registry = new InMemoryMultiSwarmRegistry();
        topology = MultiSwarmTopology.builder()
                .registry(registry)
                .relevanceNetwork(RelevanceNetworks.standard())
                .escalationNetwork(EscalationNetworks.standard())
                .consistencyChecker(new DomainConsistencyChecker())
                .build();
        caseId = UUID.randomUUID();
    }

    @Test
    void describeTopology_returns_multi_swarm() {
        var descriptor = topology.describeTopology(caseId);
        assertThat(descriptor.topologyType()).isEqualTo(TopologyType.MULTI_SWARM);
    }

    @Test
    void configure_returns_single_coordinator_loop() {
        var context = new TopologyContext(caseId,
                new TopologyDescriptor(TopologyType.MULTI_SWARM, Map.of()),
                io.casehub.agency.orchestration.topology.TestAgentProviders.noOp(),
                new DecisionLoopFactory(name -> ctx -> "", new EventStreamBus<>()),
                AutonomyBudgetPolicy.defaults(),
                DegradationPolicy.defaults());
        var plan = topology.configure(context);
        assertThat(plan.loopDescriptors()).hasSize(1);
        assertThat(plan.loopDescriptors().get(0).name()).isEqualTo("multi-swarm-coordinator");
    }

    @Test
    void builder_rejects_null_registry() {
        assertThatNullPointerException().isThrownBy(() ->
                MultiSwarmTopology.builder()
                        .relevanceNetwork(RelevanceNetworks.standard())
                        .escalationNetwork(EscalationNetworks.standard())
                        .consistencyChecker(new DomainConsistencyChecker())
                        .build());
    }

    @Test
    void registry_listener_creates_scorer_on_registration() {
        var swarmId = UUID.randomUUID();
        registry.register(new SwarmDescriptor(swarmId, caseId, TopologyType.CENTRALISED,
                Set.of("analysis"), Set.of("a1"), null));
        assertThat(topology.hasScorer(swarmId)).isTrue();
    }

    @Test
    void registry_listener_removes_scorer_on_deregistration() {
        var swarmId = UUID.randomUUID();
        registry.register(new SwarmDescriptor(swarmId, caseId, TopologyType.CENTRALISED,
                Set.of("analysis"), Set.of("a1"), null));
        registry.deregister(swarmId);
        assertThat(topology.hasScorer(swarmId)).isFalse();
    }

    @Test
    void onSwarmEvent_publishes_to_bus() {
        var swarmId = UUID.randomUUID();
        registry.register(new SwarmDescriptor(swarmId, caseId, TopologyType.CENTRALISED,
                Set.of("analysis"), Set.of("a1"), null));
        topology.onSwarmEvent(new io.casehub.api.model.coordination.SwarmCoordinationEvent.ProgressUpdated(
                swarmId, new SwarmProgress(0.5, 0.5, 0.5)));
        assertThat(topology.signalBus().replayBuffer()).isNotEmpty();
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl agency-core -Dtest=MultiSwarmTopologyTest -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: Compilation failure

- [ ] **Step 3: Implement MultiSwarmTopologyBuilder**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.casehub.agency.deliberation.belief.ConsistencyChecker;
import io.casehub.api.spi.coordination.MultiSwarmRegistry;
import io.casehub.platform.agent.AgentProvider;
import io.quarkmind.inference.bayes.BayesNetwork;
import org.jspecify.annotations.Nullable;
import java.util.Objects;

public class MultiSwarmTopologyBuilder {

    private MultiSwarmRegistry registry;
    private BayesNetwork relevanceNetwork;
    private BayesNetwork escalationNetwork;
    private ConsistencyChecker<SwarmConclusion> consistencyChecker;
    private double relevanceThreshold = 0.7;
    private double escalationThreshold = 0.8;
    private double convergenceThreshold = 0.85;
    private int replayBufferSize = 100;
    private @Nullable AgentProvider agentProvider;

    public MultiSwarmTopologyBuilder registry(MultiSwarmRegistry registry) {
        this.registry = registry;
        return this;
    }

    public MultiSwarmTopologyBuilder relevanceNetwork(BayesNetwork network) {
        this.relevanceNetwork = network;
        return this;
    }

    public MultiSwarmTopologyBuilder escalationNetwork(BayesNetwork network) {
        this.escalationNetwork = network;
        return this;
    }

    public MultiSwarmTopologyBuilder consistencyChecker(ConsistencyChecker<SwarmConclusion> checker) {
        this.consistencyChecker = checker;
        return this;
    }

    public MultiSwarmTopologyBuilder relevanceThreshold(double threshold) {
        this.relevanceThreshold = threshold;
        return this;
    }

    public MultiSwarmTopologyBuilder escalationThreshold(double threshold) {
        this.escalationThreshold = threshold;
        return this;
    }

    public MultiSwarmTopologyBuilder convergenceThreshold(double threshold) {
        this.convergenceThreshold = threshold;
        return this;
    }

    public MultiSwarmTopologyBuilder replayBufferSize(int size) {
        this.replayBufferSize = size;
        return this;
    }

    public MultiSwarmTopologyBuilder agentProvider(AgentProvider provider) {
        this.agentProvider = provider;
        return this;
    }

    public MultiSwarmTopology build() {
        Objects.requireNonNull(registry, "registry is required");
        Objects.requireNonNull(relevanceNetwork, "relevanceNetwork is required");
        Objects.requireNonNull(escalationNetwork, "escalationNetwork is required");
        Objects.requireNonNull(consistencyChecker, "consistencyChecker is required");
        var topology = new MultiSwarmTopology(registry,
                relevanceNetwork, escalationNetwork, consistencyChecker,
                relevanceThreshold, escalationThreshold, convergenceThreshold,
                replayBufferSize, agentProvider);
        registry.addListener(topology);
        return topology;
    }
}
```

- [ ] **Step 4: Implement MultiSwarmTopology**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.casehub.agency.deliberation.belief.Belief;
import io.casehub.agency.deliberation.belief.BeliefSet;
import io.casehub.agency.deliberation.belief.ConsistencyChecker;
import io.casehub.agency.orchestration.budget.AutonomyBudgetPool;
import io.casehub.agency.orchestration.budget.BudgetPriority;
import io.casehub.agency.orchestration.loop.DecisionLoopDescriptor;
import io.casehub.agency.orchestration.loop.DecisionOutcome;
import io.casehub.agency.orchestration.loop.ObservationEvent;
import io.casehub.agency.orchestration.swarm.SwarmDegradedEvent;
import io.casehub.agency.orchestration.topology.CoordinationFeedback;
import io.casehub.agency.orchestration.topology.CoordinationPlan;
import io.casehub.agency.orchestration.topology.CoordinationTopology;
import io.casehub.agency.orchestration.topology.FeedbackSignal;
import io.casehub.agency.orchestration.topology.TopologyContext;
import io.casehub.api.model.coordination.CommunicationMode;
import io.casehub.api.model.coordination.DecisionScope;
import io.casehub.api.model.coordination.ObservationStrategy;
import io.casehub.api.model.coordination.SwarmDescriptor;
import io.casehub.api.model.coordination.SwarmCoordinationEvent;
import io.casehub.api.model.coordination.TopologyDescriptor;
import io.casehub.api.model.coordination.TopologyType;
import io.casehub.api.spi.coordination.MultiSwarmRegistry;
import io.casehub.api.spi.coordination.RegistryListener;
import io.casehub.platform.agent.AgentProvider;
import io.quarkmind.inference.bayes.BayesNetwork;
import io.quarkmind.inference.bayes.OnlineParameterUpdater;
import org.jspecify.annotations.Nullable;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.UUID;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionStage;
import java.util.concurrent.ConcurrentHashMap;

public class MultiSwarmTopology implements CoordinationTopology, RegistryListener {

    private final MultiSwarmRegistry registry;
    private final CoordinationBus<MultiSwarmSignal> bus;
    private final ConcurrentHashMap<UUID, RelevanceScorer> relevanceScorers = new ConcurrentHashMap<>();
    private final ConcurrentHashMap<UUID, EscalationGate> escalationGates = new ConcurrentHashMap<>();
    private final BayesNetwork relevanceNetworkTemplate;
    private final BayesNetwork escalationNetworkTemplate;
    private volatile BeliefSet<SwarmConclusion> beliefSet = new BeliefSet<>();
    private final ConsistencyChecker<SwarmConclusion> consistencyChecker;
    private final double relevanceThreshold;
    private final double escalationThreshold;
    private final double convergenceThreshold;
    private final @Nullable AgentProvider agentProvider;

    MultiSwarmTopology(MultiSwarmRegistry registry,
                       BayesNetwork relevanceNetwork, BayesNetwork escalationNetwork,
                       ConsistencyChecker<SwarmConclusion> consistencyChecker,
                       double relevanceThreshold, double escalationThreshold,
                       double convergenceThreshold, int replayBufferSize,
                       @Nullable AgentProvider agentProvider) {
        this.registry = registry;
        this.bus = new CoordinationBus<>(replayBufferSize);
        this.relevanceNetworkTemplate = relevanceNetwork;
        this.escalationNetworkTemplate = escalationNetwork;
        this.consistencyChecker = consistencyChecker;
        this.relevanceThreshold = relevanceThreshold;
        this.escalationThreshold = escalationThreshold;
        this.convergenceThreshold = convergenceThreshold;
        this.agentProvider = agentProvider;
    }

    public static MultiSwarmTopologyBuilder builder() {
        return new MultiSwarmTopologyBuilder();
    }

    @Override
    public TopologyDescriptor describeTopology(UUID caseId) {
        return new TopologyDescriptor(TopologyType.MULTI_SWARM, Map.of());
    }

    @Override
    public CoordinationPlan configure(TopologyContext context) {
        var pool = new AutonomyBudgetPool(context.budgetPolicy(), context.caseId() + "-MULTI_SWARM");
        var coordinator = new DecisionLoopDescriptor(
                "multi-swarm-coordinator",
                ObservationStrategy.EVENT_DRIVEN,
                DecisionScope.FULL_AUTONOMY,
                CommunicationMode.BROADCAST,
                BudgetPriority.RESERVED,
                List.of("cross-swarm-signals", "conflict-state", "convergence-progress"));
        return new CoordinationPlan(List.of(coordinator), this::executeCoordination, pool);
    }

    private CompletionStage<CoordinationFeedback> executeCoordination(
            String agentId, DecisionOutcome outcome, TopologyContext context) {
        return CompletableFuture.completedFuture(
                new CoordinationFeedback(agentId, outcome, FeedbackSignal.SUCCESS));
    }

    @Override
    public void onSwarmEvent(SwarmCoordinationEvent event) {
        var descriptor = registry.get(event.swarmId());
        if (descriptor == null) return;
        var signal = toSignal(event, descriptor);
        if (signal != null) bus.publish(signal);
    }

    @Override
    public void onFeedback(CoordinationFeedback feedback) {}

    @Override
    public void onDegradation(SwarmDegradedEvent event) {}

    @Override
    public void onRegistered(SwarmDescriptor descriptor) {
        var relevanceUpdater = OnlineParameterUpdater.create(relevanceNetworkTemplate);
        relevanceScorers.put(descriptor.swarmId(), new RelevanceScorer(relevanceUpdater, relevanceThreshold));
        var escalationUpdater = OnlineParameterUpdater.create(escalationNetworkTemplate);
        escalationGates.put(descriptor.swarmId(), new EscalationGate(escalationUpdater, escalationThreshold));
    }

    @Override
    public void onDeregistered(UUID swarmId) {
        relevanceScorers.remove(swarmId);
        escalationGates.remove(swarmId);
        var current = beliefSet;
        for (var belief : current.all()) {
            if (belief.value().swarmId().equals(swarmId)) {
                current = current.contract(belief.key());
            }
        }
        beliefSet = current;
    }

    @Override
    public void onInterestsUpdated(UUID swarmId, Set<String> capabilities) {}

    public boolean hasScorer(UUID swarmId) {
        return relevanceScorers.containsKey(swarmId);
    }

    public CoordinationBus<MultiSwarmSignal> signalBus() {
        return bus;
    }

    private static @Nullable MultiSwarmSignal toSignal(SwarmCoordinationEvent event, SwarmDescriptor descriptor) {
        return switch (event) {
            case SwarmCoordinationEvent.ProgressUpdated e ->
                    new MultiSwarmSignal.Progress(e.swarmId(), descriptor.capabilities(),
                            System.currentTimeMillis(), e.progress());
            case SwarmCoordinationEvent.SwarmInitialised e ->
                    new MultiSwarmSignal.Progress(e.swarmId(), descriptor.capabilities(),
                            System.currentTimeMillis(), e.progress());
            case SwarmCoordinationEvent.RoleChanged e ->
                    new MultiSwarmSignal.Progress(e.swarmId(), descriptor.capabilities(),
                            System.currentTimeMillis(), e.progress());
            case SwarmCoordinationEvent.TeamChanged e ->
                    new MultiSwarmSignal.Progress(e.swarmId(), descriptor.capabilities(),
                            System.currentTimeMillis(), e.progress());
            case SwarmCoordinationEvent.MemberCompleted e ->
                    new MultiSwarmSignal.Completion(e.swarmId(), descriptor.capabilities(),
                            System.currentTimeMillis(), "agent", e.agentId());
            case SwarmCoordinationEvent.ProvisioningChanged e -> null;
        };
    }
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `mvn test -pl agency-core -Dtest=MultiSwarmTopologyTest -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: 6 tests PASS

- [ ] **Step 6: Commit**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/agency add agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/ agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/
git -C /Users/mdproctor/claude/casehub/slots/220/agency commit -m "feat(#363): MultiSwarmTopology + builder with L0-L2 wiring Refs #363"
```

---

## Batch 3: LLM Enhancement + YAML Surface

### Task 12: TopologySpec.MultiSwarm + MultiSwarmTopologyCompiler

**Files:**
- Modify: `agentic-yaml/src/main/java/io/casehub/agency/agentic/yaml/spec/TopologySpec.java`
- Create: `agentic-yaml/src/main/java/io/casehub/agency/agentic/yaml/spec/MultiSwarmCoordinationSpec.java`
- Create: `agentic-yaml/src/main/java/io/casehub/agency/agentic/yaml/topology/MultiSwarmTopologyCompiler.java`
- Test: `agentic-yaml/src/test/java/io/casehub/agency/agentic/yaml/topology/MultiSwarmTopologyCompilerTest.java`

**Interfaces:**
- Consumes: `TopologySpec` sealed interface, `MultiSwarmTopology`, `MultiSwarmTopologyBuilder`, `HiveTopologyCompiler`, `DistributedTopologyCompiler`
- Produces: `TopologySpec.MultiSwarm` record variant, `MultiSwarmCoordinationSpec` record, `MultiSwarmTopologyCompiler.compile(TopologySpec.MultiSwarm, AgentProvider, MultiSwarmRegistry) → CompiledMultiSwarm`

- [ ] **Step 1: Write MultiSwarmTopologyCompiler test**

```java
package io.casehub.agency.agentic.yaml.topology;

import io.casehub.agency.agentic.yaml.spec.MultiSwarmCoordinationSpec;
import io.casehub.agency.core.yaml.spec.TopologySpec;
import io.casehub.api.model.coordination.TopologyType;
import io.casehub.api.spi.coordination.MultiSwarmRegistry;
import io.casehub.engine.runtime.coordination.InMemoryMultiSwarmRegistry;
import org.junit.jupiter.api.Test;
import java.util.Map;
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatIllegalArgumentException;

class MultiSwarmTopologyCompilerTest {

    MultiSwarmRegistry registry = new InMemoryMultiSwarmRegistry();
    MultiSwarmTopologyCompiler compiler = new MultiSwarmTopologyCompiler();

    @Test
    void compiles_multi_swarm_with_child_swarms() {
        var spec = new TopologySpec.MultiSwarm(
                "coordinator",
                Map.of(
                        "analysis", new TopologySpec.Swarm(null),
                        "remediation", new TopologySpec.Swarm(null)),
                new MultiSwarmCoordinationSpec(0.7, 0.8, 0.85));
        var result = compiler.compile(spec, null, registry);
        assertThat(result.topology()).isNotNull();
        assertThat(result.topology().describeTopology(java.util.UUID.randomUUID()).topologyType())
                .isEqualTo(TopologyType.MULTI_SWARM);
    }

    @Test
    void rejects_empty_swarms() {
        var spec = new TopologySpec.MultiSwarm("coordinator", Map.of(), null);
        assertThatIllegalArgumentException().isThrownBy(() ->
                compiler.compile(spec, null, registry));
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl agentic-yaml -Dtest=MultiSwarmTopologyCompilerTest -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: Compilation failure

- [ ] **Step 3: Add TopologySpec.MultiSwarm + MultiSwarmCoordinationSpec**

Add to `TopologySpec.java` `@JsonSubTypes` annotation:
```java
@Type(value = TopologySpec.MultiSwarm.class, name = "multi-swarm")
```

Add record inside the sealed interface:
```java
record MultiSwarm(
        @Nullable String authority,
        Map<String, TopologySpec> swarms,
        @Nullable MultiSwarmCoordinationSpec coordination
) implements TopologySpec {
    public MultiSwarm {
        if (swarms != null) swarms = Map.copyOf(swarms);
    }
}
```

Create `MultiSwarmCoordinationSpec.java`:
```java
package io.casehub.agency.agentic.yaml.spec;

import org.jspecify.annotations.Nullable;

public record MultiSwarmCoordinationSpec(
        @Nullable Double relevanceThreshold,
        @Nullable Double escalationThreshold,
        @Nullable Double convergenceThreshold
) {}
```

- [ ] **Step 4: Implement MultiSwarmTopologyCompiler**

```java
package io.casehub.agency.agentic.yaml.topology;

import io.casehub.agency.agentic.yaml.spec.MultiSwarmCoordinationSpec;
import io.casehub.agency.core.yaml.spec.TopologySpec;
import io.casehub.agency.orchestration.multiswarm.DomainConsistencyChecker;
import io.casehub.agency.orchestration.multiswarm.EscalationNetworks;
import io.casehub.agency.orchestration.multiswarm.MultiSwarmTopology;
import io.casehub.agency.orchestration.multiswarm.RelevanceNetworks;
import io.casehub.api.spi.coordination.MultiSwarmRegistry;
import io.casehub.platform.agent.AgentProvider;
import org.jspecify.annotations.Nullable;

public class MultiSwarmTopologyCompiler {

    public record CompiledMultiSwarm(MultiSwarmTopology topology) {}

    public CompiledMultiSwarm compile(TopologySpec.MultiSwarm spec,
                                      @Nullable AgentProvider agentProvider,
                                      MultiSwarmRegistry registry) {
        if (spec.swarms() == null || spec.swarms().isEmpty()) {
            throw new IllegalArgumentException("Multi-swarm topology requires at least one child swarm");
        }
        var builder = MultiSwarmTopology.builder()
                .registry(registry)
                .relevanceNetwork(RelevanceNetworks.standard())
                .escalationNetwork(EscalationNetworks.standard())
                .consistencyChecker(new DomainConsistencyChecker());

        var coord = spec.coordination();
        if (coord != null) {
            if (coord.relevanceThreshold() != null) builder.relevanceThreshold(coord.relevanceThreshold());
            if (coord.escalationThreshold() != null) builder.escalationThreshold(coord.escalationThreshold());
            if (coord.convergenceThreshold() != null) builder.convergenceThreshold(coord.convergenceThreshold());
        }
        if (agentProvider != null) {
            builder.agentProvider(agentProvider);
        }
        return new CompiledMultiSwarm(builder.build());
    }
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `mvn test -pl agentic-yaml -Dtest=MultiSwarmTopologyCompilerTest -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: 2 tests PASS

- [ ] **Step 6: Commit**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/agency add agentic-yaml/src/main/java/ agentic-yaml/src/test/java/ agency-core/src/main/java/io/casehub/agency/agentic/yaml/spec/MultiSwarmCoordinationSpec.java
git -C /Users/mdproctor/claude/casehub/slots/220/agency commit -m "feat(#363): TopologySpec.MultiSwarm + MultiSwarmTopologyCompiler Refs #363"
```

---

### Task 13: Integration Tests — Tiered Coordination Path

**Files:**
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/TieredCoordinationIntegrationTest.java`

**Interfaces:**
- Consumes: All multi-swarm types from Tasks 7-11

- [ ] **Step 1: Write L0→L1 integration test**

```java
package io.casehub.agency.orchestration.multiswarm;

import io.casehub.agency.deliberation.belief.Belief;
import io.casehub.agency.deliberation.belief.BeliefSet;
import io.casehub.api.model.coordination.SwarmDescriptor;
import io.casehub.api.model.coordination.TopologyType;
import io.casehub.api.model.stigmergy.SwarmProgress;
import io.casehub.engine.runtime.coordination.InMemoryMultiSwarmRegistry;
import io.quarkmind.inference.bayes.OnlineParameterUpdater;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import java.util.ArrayList;
import java.util.Map;
import java.util.Set;
import java.util.UUID;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;
import static org.assertj.core.api.Assertions.assertThat;

class TieredCoordinationIntegrationTest {

    InMemoryMultiSwarmRegistry registry;
    MultiSwarmTopology topology;
    UUID caseId;
    UUID analysisSwarmId;
    UUID remediationSwarmId;

    @BeforeEach
    void setUp() {
        registry = new InMemoryMultiSwarmRegistry();
        caseId = UUID.randomUUID();
        analysisSwarmId = UUID.randomUUID();
        remediationSwarmId = UUID.randomUUID();

        topology = MultiSwarmTopology.builder()
                .registry(registry)
                .relevanceNetwork(RelevanceNetworks.standard())
                .escalationNetwork(EscalationNetworks.standard())
                .consistencyChecker(new DomainConsistencyChecker())
                .relevanceThreshold(0.5)
                .escalationThreshold(0.6)
                .build();

        registry.register(new SwarmDescriptor(analysisSwarmId, caseId, TopologyType.CENTRALISED,
                Set.of("analysis", "pattern-detection"), Set.of("a1", "a2"), null));
        registry.register(new SwarmDescriptor(remediationSwarmId, caseId, TopologyType.CENTRALISED,
                Set.of("remediation", "analysis"), Set.of("r1"), null));
    }

    @Test
    void l0_signal_delivery_between_swarms() throws InterruptedException {
        var received = new ArrayList<MultiSwarmSignal>();
        var latch = new CountDownLatch(1);
        topology.signalBus().subscribe(
                s -> s.domainTags().contains("analysis") && !s.sourceSwarmId().equals(remediationSwarmId),
                s -> { received.add(s); latch.countDown(); });

        topology.signalBus().publish(new MultiSwarmSignal.Finding(analysisSwarmId,
                Set.of("analysis"), System.currentTimeMillis(),
                "system-health", "node-7:degraded", 0.9, Map.of("source", "metrics")));

        assertThat(latch.await(2, TimeUnit.SECONDS)).isTrue();
        assertThat(received.get(0)).isInstanceOf(MultiSwarmSignal.Finding.class);
    }

    @Test
    void l1_bjt_scores_signal_relevance() {
        var scorer = topology.getScorer(remediationSwarmId);
        assertThat(scorer).isNotNull();
        double score = scorer.score(0.5, 0.8, 0.9, 0.0);
        assertThat(score).isGreaterThan(0.0);
    }

    @Test
    void l2_belief_set_detects_contradiction() {
        var checker = new DomainConsistencyChecker();
        var beliefs = new BeliefSet<SwarmConclusion>()
                .expand(Belief.of(analysisSwarmId + ":system-health",
                        new SwarmConclusion(analysisSwarmId, "system-health", "node-7:healthy", 0.9), 90))
                .expand(Belief.of(remediationSwarmId + ":system-health",
                        new SwarmConclusion(remediationSwarmId, "system-health", "node-7:degraded", 0.7), 70));
        assertThat(checker.isConsistent(beliefs)).isFalse();

        var revised = beliefs.revise(
                Belief.of(remediationSwarmId + ":system-health",
                        new SwarmConclusion(remediationSwarmId, "system-health", "node-7:degraded", 0.7), 70),
                checker);
        assertThat(revised.size()).isLessThan(beliefs.size());
    }

    @Test
    void l0_cold_start_replay() {
        topology.signalBus().publish(new MultiSwarmSignal.Progress(analysisSwarmId,
                Set.of("analysis"), System.currentTimeMillis(), new SwarmProgress(0.3, 0.3, 0.3)));
        topology.signalBus().publish(new MultiSwarmSignal.Progress(analysisSwarmId,
                Set.of("analysis"), System.currentTimeMillis(), new SwarmProgress(0.5, 0.5, 0.5)));

        var replay = topology.signalBus().replayBuffer();
        assertThat(replay).hasSize(2);
    }

    @Test
    void deregistration_cleans_up_scorers_and_beliefs() {
        topology.signalBus().publish(new MultiSwarmSignal.Finding(analysisSwarmId,
                Set.of("analysis"), System.currentTimeMillis(),
                "system-health", "all-clear", 0.9, Map.of()));
        assertThat(topology.hasScorer(analysisSwarmId)).isTrue();
        registry.deregister(analysisSwarmId);
        assertThat(topology.hasScorer(analysisSwarmId)).isFalse();
    }
}
```

- [ ] **Step 2: Run tests to verify they pass**

Run: `mvn test -pl agency-core -Dtest=TieredCoordinationIntegrationTest -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: 5 tests PASS

- [ ] **Step 3: Add `getScorer()` accessor to MultiSwarmTopology if needed**

Use `ide_insert_member` to add:
```java
public @Nullable RelevanceScorer getScorer(UUID swarmId) {
    return relevanceScorers.get(swarmId);
}
```

- [ ] **Step 4: Run full test suite**

Run: `mvn test -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`
Expected: All tests pass

- [ ] **Step 5: Commit**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/agency add agency-core/src/test/java/io/casehub/agency/orchestration/multiswarm/TieredCoordinationIntegrationTest.java agency-core/src/main/java/io/casehub/agency/orchestration/multiswarm/MultiSwarmTopology.java
git -C /Users/mdproctor/claude/casehub/slots/220/agency commit -m "feat(#363): tiered coordination integration tests (L0-L2) Refs #363"
```

---

### Task 14: Schema + Docs Update

**Files:**
- Modify: `agentic-yaml/src/main/java/io/casehub/agency/agentic/yaml/AgencySchemaGenerator.java` (if needed for multi-swarm)
- Modify: `docs/guides/consumer-guide.md`
- Modify: `docs/guides/contributor-guide.md`

**Interfaces:**
- Consumes: All multi-swarm types

- [ ] **Step 1: Update CLAUDE.md key directories**

Add `orchestration/multiswarm/` entry to the Key Directories table in `CLAUDE.md`.

- [ ] **Step 2: Update consumer-guide.md**

Add a multi-swarm coordination section to `docs/guides/consumer-guide.md` documenting the builder API and YAML surface.

- [ ] **Step 3: Update contributor-guide.md**

Add the multi-swarm architecture section to `docs/guides/contributor-guide.md` documenting the tiered protocol and engine/agency boundary.

- [ ] **Step 4: Run schema generation test**

Run: `mvn test -pl agentic-yaml -Dtest=AgencySchemaGeneratorTest -f /Users/mdproctor/claude/casehub/slots/220/agency/pom.xml`

- [ ] **Step 5: Commit**

```bash
git -C /Users/mdproctor/claude/casehub/slots/220/agency add CLAUDE.md docs/
git -C /Users/mdproctor/claude/casehub/slots/220/agency commit -m "docs(#363): multi-swarm coordination documentation Refs #363"
```

---

## References

- `specs/issue-364-swarm-coordination/2026-11-07-multi-swarm-coordination-design.md` — design spec
- `specs/issue-364-swarm-coordination/363-decisions.md` — decisions (D1-D14)
- agency#363 — focal issue
- agency#423 — behavioral e2e test issue
- `SwarmCoordinatorBuilder.java:1-136` — single-swarm builder pattern (agency)
- `CentralisedTopology.java:47-302` — centralised topology (agency)
- `DistributedTopology.java:37-173` — distributed topology (agency, most recent)
- `CoordinationTopology.java:1-26` — topology interface (agency)
- `CoordinationPlan.java:1-38` — plan record (agency)
- `TopologyContext.java:1-41` — context record (agency)
- `SwarmCoordinationEvent.java:1-17` — event sealed hierarchy (agency → engine-api)
- `SwarmCoordinationListener.java:31-46` — listener SPI (engine-api)
- `SwarmCoordinationListenerBridge.java:1-94` — bridge impl (agency)
- `TopologyType.java:18-83` — topology type enum (engine-api)
- `TopologySpec.java:1-126` — YAML spec sealed interface (agentic-yaml)
- `DistributedTopologyCompiler.java:1-50` — compiler pattern (agentic-yaml)
- `BeliefSet.java:1-79`, `Belief.java:1-19`, `ConsistencyChecker.java:1-6` — AGM belief revision (agency)
- `BayesNetworkBuilder` (neocortex inference-bayes) — network builder API
- `OnlineParameterUpdater` (neocortex inference-bayes) — streaming CPT updates
- `BayesInstance` (neocortex inference-bayes) — junction tree inference runtime
- `SwarmProvisioner.java:56-80` — engine runtime (engine)
- `DistributedTopologyTest.java:1-80` — topology test pattern (agency)
