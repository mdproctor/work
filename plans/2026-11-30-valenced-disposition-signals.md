# Valenced Disposition Signals Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #1102 — feat: valenced relationship and goal-outcome signals for disposition evolution
**Issue group:** #1102

**Goal:** Make the JPAF disposition-evolution pipeline receive real
valenced signals from two sources: interaction appraisals (already wired
but RelationshipPressureSource is dead code) and goal outcomes (new).

**Architecture:** Three changes: (1) delete the dead
`RelationshipPressureSource` and its observer in
`DispositionSignalRecorder`, since `InteractionAppraised` is the sole
interaction signal source; (2) add a `GoalOutcomeDetected`
consolidation artifact emitted by `GoalAffectPhase` when a goal reaches
a terminal state, drained by `CognitionCore` and routed to a new
`GoalOutcomePressureSource`; (3) the pressure source maps OCC emotion
types to disposition terms (satisfaction→dominant,
relief/disappointment/distress→auxiliary).

**Tech Stack:** Java 21, Quarkus CDI, JUnit 5, AssertJ, Mockito

## Global Constraints

- Java 21 source on Java 26 JVM
- Build: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn clean install`
- Use `ide-tooling` for all code navigation and structural editing
- Every commit references #1102
- TDD: failing test first, then minimal implementation

---

## Batch 1: Dead code removal and GoalOutcomeDetected artifact

### Task 1: Delete RelationshipPressureSource and its observer

**Files:**
- Delete: `cognition/src/main/java/io/casehub/neocortex/cognition/personality/RelationshipPressureSource.java` (use `ide_refactor_safe_delete`)
- Modify: `cognition/src/main/java/io/casehub/neocortex/cognition/personality/DispositionSignalRecorder.java:58-60` — remove `onRelationshipRecorded` method
- Modify: `cognition/src/test/java/io/casehub/neocortex/cognition/personality/DispositionSignalRecorderTest.java` — remove `RelationshipPressureSource` from setup and the `neutralRelationshipShortCircuits` test

**Interfaces:**
- Consumes: nothing new
- Produces: `DispositionSignalRecorder` no longer has `onRelationshipRecorded`; `RelationshipPressureSource` no longer exists as a CDI bean

- [ ] **Step 1: Check references to RelationshipPressureSource**

Use `ide_find_references` on `RelationshipPressureSource` to confirm it
is only referenced from `DispositionSignalRecorderTest`. If referenced
elsewhere, assess before deleting.

- [ ] **Step 2: Remove RelationshipPressureSource from test setup**

In `DispositionSignalRecorderTest.setUp()`, remove `new RelationshipPressureSource()` from the sources list (line 52). Remove the `neutralRelationshipShortCircuits` test method (lines 57-65). Remove unused imports for `RelationshipEvent` and `RelationshipRecorded`.

- [ ] **Step 3: Remove onRelationshipRecorded from DispositionSignalRecorder**

Delete the `onRelationshipRecorded` method (lines 58-60). Remove the
`@Observes RelationshipRecorded` import and the `RelationshipRecorded`
import.

- [ ] **Step 4: Safe-delete RelationshipPressureSource.java**

Use `ide_refactor_safe_delete` on `RelationshipPressureSource`. This
will verify no remaining references exist. If references remain, resolve
them first.

- [ ] **Step 5: Run tests to verify nothing breaks**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dsurefire.failIfNoSpecifiedTests=false -Dtest=DispositionSignalRecorderTest`
Expected: all remaining tests PASS

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "refactor(cognition): remove dead RelationshipPressureSource and observer

InteractionAppraised is the sole JPAF interaction signal source (D1).
RelationshipPressureSource never received non-NEUTRAL events, and
the @Observes handler always exited early after the source was removed.

Refs #1102

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 2: Add GoalOutcomeDetected to ConsolidationArtifact sealed hierarchy

**Files:**
- Modify: `mindmap-api/src/main/java/io/casehub/neocortex/mindmap/ConsolidationArtifact.java` — add `GoalOutcomeDetected` record variant
- Modify: `cognition/src/main/java/io/casehub/neocortex/cognition/core/ConsolidationMediator.java:52-60` — add pattern match case for `GoalOutcomeDetected`

**Interfaces:**
- Consumes: `EmotionType` from `cognitive-api`
- Produces: `ConsolidationArtifact.GoalOutcomeDetected(String tenantId, String agentId, String goalNodeId, String goalName, EmotionType outcomeEmotion, double emotionIntensity, String goalStatus, Instant timestamp)`

- [ ] **Step 1: Write a compilation test for GoalOutcomeDetected**

Create a test in `mindmap-testing` that constructs a `GoalOutcomeDetected`:

```java
// mindmap-testing/src/test/java/io/casehub/neocortex/mindmap/testing/ConsolidationArtifactTest.java
package io.casehub.neocortex.mindmap.testing;

import io.casehub.neocortex.cognitive.EmotionType;
import io.casehub.neocortex.mindmap.ConsolidationArtifact;
import org.junit.jupiter.api.Test;
import java.time.Instant;
import static org.assertj.core.api.Assertions.assertThat;

class ConsolidationArtifactTest {

    @Test
    void goalOutcomeDetectedCarriesFields() {
        var now = Instant.now();
        var artifact = new ConsolidationArtifact.GoalOutcomeDetected(
                "t1", "agent-1", "goal-1", "Learn Spanish",
                EmotionType.SATISFACTION, 0.72, "completed", now);
        assertThat(artifact.tenantId()).isEqualTo("t1");
        assertThat(artifact.agentId()).isEqualTo("agent-1");
        assertThat(artifact.outcomeEmotion()).isEqualTo(EmotionType.SATISFACTION);
        assertThat(artifact.goalStatus()).isEqualTo("completed");
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-testing -Dtest=ConsolidationArtifactTest`
Expected: FAIL — `GoalOutcomeDetected` does not exist

- [ ] **Step 3: Add GoalOutcomeDetected record to ConsolidationArtifact**

Add inside the `ConsolidationArtifact` sealed interface, after `RecurringThoughtDetected`:

```java
record GoalOutcomeDetected(String tenantId, String agentId,
        String goalNodeId, String goalName,
        io.casehub.neocortex.cognitive.EmotionType outcomeEmotion,
        double emotionIntensity, String goalStatus,
        Instant timestamp) implements ConsolidationArtifact {}
```

- [ ] **Step 4: Fix the exhaustive pattern match in ConsolidationMediator.isRelevant**

The switch in `ConsolidationMediator.isRelevant()` (line 52) must handle the
new variant or compilation fails. Add:

```java
case ConsolidationArtifact.GoalOutcomeDetected g -> g.agentId().equals(agentId);
```

- [ ] **Step 5: Run test to verify it passes**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-testing -Dtest=ConsolidationArtifactTest`
Expected: PASS

- [ ] **Step 6: Fix any other exhaustive pattern matches**

Search for `switch` expressions over `ConsolidationArtifact` using
`ide_search_text`. Fix each exhaustive match to include the new variant.
Build the full project to confirm:

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn compile -pl mindmap-api,cognition,mindmap-intelligence,cognitive-observability`
Expected: compilation succeeds

- [ ] **Step 7: Commit**

```bash
git add -A
git commit -m "feat(mindmap-api): add GoalOutcomeDetected consolidation artifact

Sealed variant carrying OCC emotion type, intensity, goal status, and
agent/tenant context. Flows through the existing consolidation pipeline
(GoalAffectPhase → ConsolidationScheduler → ConsolidationMediator →
CognitionCore).

Refs #1102

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 2: GoalAffectPhase emission and CognitionCore drain

### Task 3: Emit GoalOutcomeDetected from GoalAffectPhase

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/GoalAffectPhase.java` — add pending artifacts list, populate on terminal goal states, override `artifacts()`
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/GoalAffectPhaseTest.java` — add test for artifact emission on completed/abandoned goals

**Interfaces:**
- Consumes: `ConsolidationArtifact.GoalOutcomeDetected` (from Task 2)
- Produces: `GoalAffectPhase.artifacts()` returns `GoalOutcomeDetected` entries for terminal goals with OCC appraisal

- [ ] **Step 1: Write failing test — completed goal emits GoalOutcomeDetected artifact**

Add to `GoalAffectPhaseTest`:

```java
@Test
void occAppraisal_emitsGoalOutcomeDetectedOnCompletion() {
    io.casehub.neocortex.mindmap.GoalAppraisal appraisal = (node, ctx) -> {
        var emotion = new io.casehub.neocortex.cognitive.CognitiveEmotion(
                io.casehub.neocortex.cognitive.EmotionType.SATISFACTION, 0.72, node.id(),
                java.time.Instant.now(), io.casehub.neocortex.cognitive.EmotionSource.INTRINSIC,
                io.casehub.neocortex.cognitive.AlmaPadTable.project(
                        io.casehub.neocortex.cognitive.EmotionType.SATISFACTION, 0.72));
        return java.util.List.of(emotion);
    };
    var clock = java.time.Clock.fixed(java.time.Instant.parse("2026-11-30T12:00:00Z"),
            java.time.ZoneOffset.UTC);
    var phase = new GoalAffectPhase(store, appraisal, null, clock);
    phase.beginTick();

    store.addNode(io.casehub.neocortex.mindmap.NodeInput.of("Done goal", goalSubgraphId)
            .withProperties(Map.of("description", "done", "status", "completed",
                    "agent-id", "agent-1")), TENANT);

    phase.run(TENANT, List.of());

    var artifacts = phase.artifacts();
    assertThat(artifacts).hasSize(1);
    var goal = (io.casehub.neocortex.mindmap.ConsolidationArtifact.GoalOutcomeDetected)
            artifacts.get(0);
    assertThat(goal.agentId()).isEqualTo("agent-1");
    assertThat(goal.outcomeEmotion())
            .isEqualTo(io.casehub.neocortex.cognitive.EmotionType.SATISFACTION);
    assertThat(goal.goalStatus()).isEqualTo("completed");
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=GoalAffectPhaseTest#occAppraisal_emitsGoalOutcomeDetectedOnCompletion`
Expected: FAIL — `artifacts()` returns empty list

- [ ] **Step 3: Implement artifact emission in GoalAffectPhase**

Add a `pendingArtifacts` field following the `RecurringThoughtPhase` pattern:

```java
private final List<ConsolidationArtifact> pendingArtifacts = new ArrayList<>();
```

In `beginTick()`, add `pendingArtifacts.clear();` alongside the existing
`pendingSignals.clear();`.

Override `artifacts()`:

```java
@Override
public List<ConsolidationArtifact> artifacts() {
    var result = List.copyOf(pendingArtifacts);
    pendingArtifacts.clear();
    return result;
}
```

In `applyOccAppraisal()`, inside the `isTerminal && outcome-emotion is
empty` block (after storing outcome properties on lines 155-166), add
artifact emission — guarded by `agentId != null`:

```java
if (agentId != null) {
    pendingArtifacts.add(new ConsolidationArtifact.GoalOutcomeDetected(
            tenantId, agentId, node.id(), node.name(),
            dominant.type(), dominant.intensity(), status,
            now));
}
```

This fires only on the first appraisal of a terminal goal (the
`outcome-emotion` empty guard prevents re-emission on subsequent ticks).

- [ ] **Step 4: Run test to verify it passes**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=GoalAffectPhaseTest#occAppraisal_emitsGoalOutcomeDetectedOnCompletion`
Expected: PASS

- [ ] **Step 5: Write test — abandoned goal also emits artifact**

```java
@Test
void occAppraisal_emitsGoalOutcomeDetectedOnAbandonment() {
    io.casehub.neocortex.mindmap.GoalAppraisal appraisal = (node, ctx) -> {
        var emotion = new io.casehub.neocortex.cognitive.CognitiveEmotion(
                io.casehub.neocortex.cognitive.EmotionType.DISAPPOINTMENT, 0.65, node.id(),
                java.time.Instant.now(), io.casehub.neocortex.cognitive.EmotionSource.INTRINSIC,
                io.casehub.neocortex.cognitive.AlmaPadTable.project(
                        io.casehub.neocortex.cognitive.EmotionType.DISAPPOINTMENT, 0.65));
        return java.util.List.of(emotion);
    };
    var clock = java.time.Clock.fixed(java.time.Instant.parse("2026-11-30T12:00:00Z"),
            java.time.ZoneOffset.UTC);
    var phase = new GoalAffectPhase(store, appraisal, null, clock);
    phase.beginTick();

    store.addNode(io.casehub.neocortex.mindmap.NodeInput.of("Abandoned goal", goalSubgraphId)
            .withProperties(Map.of("description", "gave up", "status", "abandoned",
                    "agent-id", "agent-1")), TENANT);

    phase.run(TENANT, List.of());

    var artifacts = phase.artifacts();
    assertThat(artifacts).hasSize(1);
    var goal = (io.casehub.neocortex.mindmap.ConsolidationArtifact.GoalOutcomeDetected)
            artifacts.get(0);
    assertThat(goal.outcomeEmotion())
            .isEqualTo(io.casehub.neocortex.cognitive.EmotionType.DISAPPOINTMENT);
    assertThat(goal.goalStatus()).isEqualTo("abandoned");
}
```

- [ ] **Step 6: Run test — should already pass**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=GoalAffectPhaseTest#occAppraisal_emitsGoalOutcomeDetectedOnAbandonment`
Expected: PASS (implementation handles both terminal statuses)

- [ ] **Step 7: Write test — dormant goal does NOT emit artifact**

```java
@Test
void occAppraisal_dormantGoalDoesNotEmitArtifact() {
    io.casehub.neocortex.mindmap.GoalAppraisal appraisal = (node, ctx) -> {
        var emotion = new io.casehub.neocortex.cognitive.CognitiveEmotion(
                io.casehub.neocortex.cognitive.EmotionType.DISTRESS, 0.3, node.id(),
                java.time.Instant.now(), io.casehub.neocortex.cognitive.EmotionSource.INTRINSIC,
                io.casehub.neocortex.cognitive.AlmaPadTable.project(
                        io.casehub.neocortex.cognitive.EmotionType.DISTRESS, 0.3));
        return java.util.List.of(emotion);
    };
    var clock = java.time.Clock.fixed(java.time.Instant.parse("2026-11-30T12:00:00Z"),
            java.time.ZoneOffset.UTC);
    var phase = new GoalAffectPhase(store, appraisal, null, clock);
    phase.beginTick();

    store.addNode(io.casehub.neocortex.mindmap.NodeInput.of("Dormant goal", goalSubgraphId)
            .withProperties(Map.of("description", "sleeping", "status", "dormant",
                    "agent-id", "agent-1")), TENANT);

    phase.run(TENANT, List.of());

    assertThat(phase.artifacts()).isEmpty();
}
```

Per D3: dormant goals do not activate — they can be reactivated, so the
outcome isn't terminal for disposition purposes.

- [ ] **Step 8: Run test — verify dormant exclusion**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=GoalAffectPhaseTest#occAppraisal_dormantGoalDoesNotEmitArtifact`
Expected: PASS — the existing `isTerminal` guard includes "dormant" in the
terminal set, but the `outcome-emotion` guard on lines 155-166 prevents
artifact emission for dormant goals only if they already had an outcome
emotion stored. We need to verify this passes. If it fails, adjust the
terminal guard to exclude dormant from artifact emission (keep it for
PAD/emotion storage but not for disposition signalling).

- [ ] **Step 9: Write test — no agent-id means no artifact**

```java
@Test
void occAppraisal_noAgentIdNoArtifact() {
    io.casehub.neocortex.mindmap.GoalAppraisal appraisal = (node, ctx) -> {
        var emotion = new io.casehub.neocortex.cognitive.CognitiveEmotion(
                io.casehub.neocortex.cognitive.EmotionType.SATISFACTION, 0.8, node.id(),
                java.time.Instant.now(), io.casehub.neocortex.cognitive.EmotionSource.INTRINSIC,
                io.casehub.neocortex.cognitive.AlmaPadTable.project(
                        io.casehub.neocortex.cognitive.EmotionType.SATISFACTION, 0.8));
        return java.util.List.of(emotion);
    };
    var clock = java.time.Clock.fixed(java.time.Instant.parse("2026-11-30T12:00:00Z"),
            java.time.ZoneOffset.UTC);
    var phase = new GoalAffectPhase(store, appraisal, null, clock);
    phase.beginTick();

    store.addNode(io.casehub.neocortex.mindmap.NodeInput.of("Orphan goal", goalSubgraphId)
            .withProperties(Map.of("description", "no owner", "status", "completed")), TENANT);

    phase.run(TENANT, List.of());

    assertThat(phase.artifacts()).isEmpty();
}
```

- [ ] **Step 10: Run test to verify**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=GoalAffectPhaseTest#occAppraisal_noAgentIdNoArtifact`
Expected: PASS

- [ ] **Step 11: Run all GoalAffectPhaseTest tests**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=GoalAffectPhaseTest`
Expected: all tests PASS

- [ ] **Step 12: Commit**

```bash
git add -A
git commit -m "feat(mindmap-intelligence): emit GoalOutcomeDetected from GoalAffectPhase

Terminal goals (completed/abandoned, not dormant) with OCC appraisal
emit a GoalOutcomeDetected artifact via the consolidation pipeline.
Guarded by agent-id presence and outcome-emotion idempotency (fires
only on first appraisal of a terminal state).

Refs #1102

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 3: GoalOutcomePressureSource and CognitionCore wiring

### Task 4: Create GoalOutcomePressureSource with OCC emotion mapping

**Files:**
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/personality/GoalOutcomePressureSource.java`
- Create: `cognition/src/test/java/io/casehub/neocortex/cognition/personality/GoalOutcomePressureSourceTest.java`

**Interfaces:**
- Consumes: `TraitPressureSource<ConsolidationArtifact.GoalOutcomeDetected>`, `EmotionType`, `AgentDescriptor`, `DispositionValue`
- Produces: `GoalOutcomePressureSource` — CDI `@ApplicationScoped` bean implementing `TraitPressureSource<ConsolidationArtifact.GoalOutcomeDetected>`. Maps:
  - SATISFACTION → dominant term (index 0 by weight)
  - RELIEF, DISAPPOINTMENT, DISTRESS → auxiliary term (index 1 by weight)
  - Any other emotion → binary fallback: completed→dominant, abandoned→auxiliary

- [ ] **Step 1: Write failing test — satisfaction activates dominant**

```java
// cognition/src/test/java/.../GoalOutcomePressureSourceTest.java
package io.casehub.neocortex.cognition.personality;

import io.casehub.eidos.api.AgentDescriptor;
import io.casehub.eidos.api.AgentDisposition;
import io.casehub.eidos.api.DispositionValue;
import io.casehub.neocortex.cognitive.EmotionType;
import io.casehub.neocortex.mindmap.ConsolidationArtifact;
import org.junit.jupiter.api.Test;
import java.time.Instant;
import java.util.List;
import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

class GoalOutcomePressureSourceTest {

    private static final Instant NOW = Instant.parse("2026-11-30T12:00:00Z");
    private static final List<DispositionValue> TI_NE = List.of(
            new DispositionValue("Ti", 0.35), new DispositionValue("Ne", 0.20));

    private final GoalOutcomePressureSource source = new GoalOutcomePressureSource();

    @Test
    void satisfactionActivatesDominant() {
        var event = new ConsolidationArtifact.GoalOutcomeDetected(
                "t1", "agent-1", "g1", "Learn Spanish",
                EmotionType.SATISFACTION, 0.72, "completed", NOW);
        var activations = source.translate(event, descriptor(TI_NE));
        assertThat(activations).hasSize(1);
        assertThat(activations.get(0).functionTerm()).isEqualTo("Ti");
    }

    private AgentDescriptor descriptor(List<DispositionValue> profile) {
        var disposition = mock(AgentDisposition.class);
        when(disposition.dispositionProfile()).thenReturn(profile);
        var descriptor = mock(AgentDescriptor.class);
        when(descriptor.disposition()).thenReturn(disposition);
        return descriptor;
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=GoalOutcomePressureSourceTest#satisfactionActivatesDominant`
Expected: FAIL — class does not exist

- [ ] **Step 3: Implement GoalOutcomePressureSource**

```java
// cognition/src/main/java/.../GoalOutcomePressureSource.java
package io.casehub.neocortex.cognition.personality;

import io.casehub.eidos.api.AgentDescriptor;
import io.casehub.eidos.api.DispositionValue;
import io.casehub.neocortex.cognitive.EmotionType;
import io.casehub.neocortex.mindmap.ConsolidationArtifact;
import jakarta.enterprise.context.ApplicationScoped;

import java.util.Comparator;
import java.util.List;
import java.util.Set;

@ApplicationScoped
public class GoalOutcomePressureSource
        implements TraitPressureSource<ConsolidationArtifact.GoalOutcomeDetected> {

    private static final Set<EmotionType> AUXILIARY_EMOTIONS =
            Set.of(EmotionType.RELIEF, EmotionType.DISAPPOINTMENT, EmotionType.DISTRESS);

    @Override
    public Class<ConsolidationArtifact.GoalOutcomeDetected> eventType() {
        return ConsolidationArtifact.GoalOutcomeDetected.class;
    }

    @Override
    public List<TraitActivation> translate(
            ConsolidationArtifact.GoalOutcomeDetected event,
            AgentDescriptor descriptor) {
        var profile = descriptor.disposition().dispositionProfile();
        if (profile == null || profile.isEmpty()) {
            return List.of();
        }
        var sorted = profile.stream()
                .sorted(Comparator.comparingDouble(DispositionValue::weight).reversed())
                .toList();

        boolean activateDominant;
        if (event.outcomeEmotion() == EmotionType.SATISFACTION) {
            activateDominant = true;
        } else if (AUXILIARY_EMOTIONS.contains(event.outcomeEmotion())) {
            activateDominant = false;
        } else {
            activateDominant = "completed".equals(event.goalStatus());
        }

        if (activateDominant) {
            return List.of(new TraitActivation(sorted.getFirst().term()));
        }
        var target = sorted.size() > 1 ? sorted.get(1) : sorted.getFirst();
        return List.of(new TraitActivation(target.term()));
    }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=GoalOutcomePressureSourceTest#satisfactionActivatesDominant`
Expected: PASS

- [ ] **Step 5: Add remaining tests**

Add to `GoalOutcomePressureSourceTest`:

```java
@Test
void reliefActivatesAuxiliary() {
    var event = new ConsolidationArtifact.GoalOutcomeDetected(
            "t1", "agent-1", "g1", "Pass exam",
            EmotionType.RELIEF, 0.6, "completed", NOW);
    var activations = source.translate(event, descriptor(TI_NE));
    assertThat(activations).hasSize(1);
    assertThat(activations.get(0).functionTerm()).isEqualTo("Ne");
}

@Test
void disappointmentActivatesAuxiliary() {
    var event = new ConsolidationArtifact.GoalOutcomeDetected(
            "t1", "agent-1", "g1", "Ship feature",
            EmotionType.DISAPPOINTMENT, 0.65, "abandoned", NOW);
    var activations = source.translate(event, descriptor(TI_NE));
    assertThat(activations).hasSize(1);
    assertThat(activations.get(0).functionTerm()).isEqualTo("Ne");
}

@Test
void distressActivatesAuxiliary() {
    var event = new ConsolidationArtifact.GoalOutcomeDetected(
            "t1", "agent-1", "g1", "Survive deadline",
            EmotionType.DISTRESS, 0.8, "abandoned", NOW);
    var activations = source.translate(event, descriptor(TI_NE));
    assertThat(activations).hasSize(1);
    assertThat(activations.get(0).functionTerm()).isEqualTo("Ne");
}

@Test
void unknownEmotionFallsBackToBinary_completedIsDominant() {
    var event = new ConsolidationArtifact.GoalOutcomeDetected(
            "t1", "agent-1", "g1", "Build thing",
            EmotionType.JOY, 0.9, "completed", NOW);
    var activations = source.translate(event, descriptor(TI_NE));
    assertThat(activations.get(0).functionTerm()).isEqualTo("Ti");
}

@Test
void unknownEmotionFallsBackToBinary_abandonedIsAuxiliary() {
    var event = new ConsolidationArtifact.GoalOutcomeDetected(
            "t1", "agent-1", "g1", "Build thing",
            EmotionType.FEAR, 0.5, "abandoned", NOW);
    var activations = source.translate(event, descriptor(TI_NE));
    assertThat(activations.get(0).functionTerm()).isEqualTo("Ne");
}

@Test
void emptyProfileReturnsNoActivations() {
    var event = new ConsolidationArtifact.GoalOutcomeDetected(
            "t1", "agent-1", "g1", "Goal",
            EmotionType.SATISFACTION, 0.7, "completed", NOW);
    var activations = source.translate(event, descriptor(List.of()));
    assertThat(activations).isEmpty();
}

@Test
void singleTermProfile_bothPathsReturnSameTerm() {
    var single = List.of(new DispositionValue("Fi", 0.40));
    var completed = new ConsolidationArtifact.GoalOutcomeDetected(
            "t1", "agent-1", "g1", "Goal",
            EmotionType.SATISFACTION, 0.7, "completed", NOW);
    assertThat(source.translate(completed, descriptor(single)).get(0).functionTerm())
            .isEqualTo("Fi");
    var abandoned = new ConsolidationArtifact.GoalOutcomeDetected(
            "t1", "agent-1", "g1", "Goal",
            EmotionType.DISAPPOINTMENT, 0.5, "abandoned", NOW);
    assertThat(source.translate(abandoned, descriptor(single)).get(0).functionTerm())
            .isEqualTo("Fi");
}
```

- [ ] **Step 6: Run all GoalOutcomePressureSourceTest tests**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=GoalOutcomePressureSourceTest`
Expected: all PASS

- [ ] **Step 7: Commit**

```bash
git add -A
git commit -m "feat(cognition): add GoalOutcomePressureSource with OCC emotion mapping

Maps goal-outcome OCC emotions to disposition term activations:
satisfaction → dominant, relief/disappointment/distress → auxiliary.
Falls back to binary completed→dominant / abandoned→auxiliary for
other emotion types.

Refs #1102

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 5: Wire CognitionCore to drain GoalOutcomeDetected and route to DispositionSignalRecorder

**Files:**
- Modify: `cognition/src/main/java/io/casehub/neocortex/cognition/personality/DispositionSignalRecorder.java` — add `onGoalOutcome(GoalOutcomeDetected)` method
- Modify: `cognition/src/main/java/io/casehub/neocortex/cognition/core/CognitionCore.java:385-398` — add pattern match for `GoalOutcomeDetected` in drain loop
- Modify: `cognition/src/test/java/io/casehub/neocortex/cognition/personality/DispositionSignalRecorderTest.java` — add test for `onGoalOutcome`

**Interfaces:**
- Consumes: `GoalOutcomePressureSource` (from Task 4), `ConsolidationArtifact.GoalOutcomeDetected` (from Task 2)
- Produces: `DispositionSignalRecorder.onGoalOutcome(GoalOutcomeDetected)` — routes to `record()` via the same `TraitPressureSource` dispatch as `onInteractionAppraised`

- [ ] **Step 1: Write failing test for onGoalOutcome in DispositionSignalRecorderTest**

Add to `DispositionSignalRecorderTest`:

Update `setUp()` to include the new source:

```java
var sources = List.<TraitPressureSource<?>>of(
        new InteractionPressureSource(),
        new GoalOutcomePressureSource());
```

Add test:

```java
@Test
void goalOutcomeSatisfactionActivatesDominant() {
    var descriptor = descriptorWith(List.of(
            new DispositionValue("Ti", 0.35), new DispositionValue("Ne", 0.20)));
    when(agentRegistry.findById(AGENT, TENANT)).thenReturn(Optional.of(descriptor));

    var event = new io.casehub.neocortex.mindmap.ConsolidationArtifact.GoalOutcomeDetected(
            TENANT, AGENT, "goal-1", "Learn Spanish",
            io.casehub.neocortex.cognitive.EmotionType.SATISFACTION, 0.72, "completed", NOW);
    recorder.onGoalOutcome(event);

    verify(signalWriter).enqueue(eq(TENANT), eq(AGENT), eq(List.of("Ti")));
}

@Test
void goalOutcomeDisappointmentActivatesAuxiliary() {
    var descriptor = descriptorWith(List.of(
            new DispositionValue("Ti", 0.35), new DispositionValue("Ne", 0.20)));
    when(agentRegistry.findById(AGENT, TENANT)).thenReturn(Optional.of(descriptor));

    var event = new io.casehub.neocortex.mindmap.ConsolidationArtifact.GoalOutcomeDetected(
            TENANT, AGENT, "goal-1", "Ship feature",
            io.casehub.neocortex.cognitive.EmotionType.DISAPPOINTMENT, 0.65, "abandoned", NOW);
    recorder.onGoalOutcome(event);

    verify(signalWriter).enqueue(eq(TENANT), eq(AGENT), eq(List.of("Ne")));
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=DispositionSignalRecorderTest#goalOutcomeSatisfactionActivatesDominant`
Expected: FAIL — `onGoalOutcome` does not exist

- [ ] **Step 3: Add onGoalOutcome to DispositionSignalRecorder**

Add after `onInteractionAppraised`:

```java
public void onGoalOutcome(ConsolidationArtifact.GoalOutcomeDetected event) {
    record(event, event.tenantId(), event.agentId());
}
```

Add import for `ConsolidationArtifact`.

- [ ] **Step 4: Run tests to verify they pass**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=DispositionSignalRecorderTest`
Expected: all tests PASS

- [ ] **Step 5: Wire CognitionCore drain loop**

In `CognitionCore.java`, in the artifact drain loop (around line 390),
add a pattern match case after `RecurringThoughtDetected`:

```java
if (artifact instanceof ConsolidationArtifact.GoalOutcomeDetected g) {
    if (dispositionSignalRecorder != null) {
        safeRun(() -> dispositionSignalRecorder.onGoalOutcome(g));
    }
}
```

- [ ] **Step 6: Build cognition module to verify compilation**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn compile -pl cognition`
Expected: compilation succeeds

- [ ] **Step 7: Commit**

```bash
git add -A
git commit -m "feat(cognition): wire GoalOutcomeDetected drain into disposition pipeline

CognitionCore drains GoalOutcomeDetected artifacts from the consolidation
mediator and routes them to DispositionSignalRecorder.onGoalOutcome(),
which dispatches through GoalOutcomePressureSource via the same
record() path as InteractionAppraised.

Refs #1102

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 4: Integration test

### Task 6: End-to-end integration test with real memory writes

**Files:**
- Create: `cognition/src/test/java/io/casehub/neocortex/cognition/personality/ValencedSignalIntegrationTest.java`

**Interfaces:**
- Consumes: `DispositionSignalRecorder`, `InteractionPressureSource`, `GoalOutcomePressureSource`, `GoalAffectPhase`, `ConsolidationMediator`, `DispositionSignalWriter`
- Produces: test proving non-zero `DispositionSignalStore` activation counts from real event sequences

- [ ] **Step 1: Write the integration test**

This test wires the real components (no mocking of the signal path) and
verifies the acceptance criterion: a sequence of positive and negative
interaction events AND a goal outcome produces non-zero signal writer
enqueue calls.

```java
package io.casehub.neocortex.cognition.personality;

import io.casehub.eidos.api.AgentDescriptor;
import io.casehub.eidos.api.AgentDisposition;
import io.casehub.eidos.api.AgentRegistry;
import io.casehub.eidos.api.DispositionSignalStore;
import io.casehub.eidos.api.DispositionValue;
import io.casehub.neocortex.cognitive.AlmaPadTable;
import io.casehub.neocortex.cognitive.CognitiveEmotion;
import io.casehub.neocortex.cognitive.EmotionSource;
import io.casehub.neocortex.cognitive.EmotionType;
import io.casehub.neocortex.cognition.situational.PersonalityState;
import io.casehub.neocortex.cognition.situational.PersonalityStateService;
import io.casehub.neocortex.memory.relationship.QualitySignal;
import io.casehub.neocortex.mindmap.ConsolidationArtifact;
import io.casehub.neocortex.mindmap.NodeInput;
import io.casehub.neocortex.mindmap.SubgraphInput;
import io.casehub.neocortex.mindmap.SubgraphTypes;
import io.casehub.neocortex.mindmap.inmem.InMemoryMindMapStore;
import io.casehub.neocortex.mindmap.intelligence.consolidation.GoalAffectPhase;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.time.Clock;
import java.time.Instant;
import java.time.ZoneOffset;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

class ValencedSignalIntegrationTest {

    private static final String TENANT = "t1";
    private static final String AGENT = "agent-1";
    private static final Instant NOW = Instant.parse("2026-11-30T12:00:00Z");

    private List<EnqueuedSignal> enqueuedSignals;
    private DispositionSignalRecorder recorder;
    private InMemoryMindMapStore mindMapStore;

    record EnqueuedSignal(String tenantId, String agentId, List<String> terms) {}

    @BeforeEach
    void setUp() {
        enqueuedSignals = new ArrayList<>();
        mindMapStore = new InMemoryMindMapStore();

        var stateService = mock(PersonalityStateService.class);
        when(stateService.read(any(), any(), any())).thenReturn(
                PersonalityState.initial(Set.of("Anxiousness"), NOW));

        var agentRegistry = mock(AgentRegistry.class);
        var descriptor = AgentDescriptor.builder()
                .agentId(AGENT).name("Test").slot("test").tenancyId(TENANT)
                .disposition(AgentDisposition.builder()
                        .socialOrient("cooperative")
                        .dispositionProfile(List.of(
                                new DispositionValue("Ti", 0.35),
                                new DispositionValue("Ne", 0.20)))
                        .build())
                .build();
        when(agentRegistry.findById(AGENT, TENANT)).thenReturn(Optional.of(descriptor));

        var signalStore = mock(DispositionSignalStore.class);
        var signalWriter = new DispositionSignalWriter(signalStore, Runnable::run) {
            @Override
            public void enqueue(String tenantId, String agentId, List<String> terms) {
                enqueuedSignals.add(new EnqueuedSignal(tenantId, agentId, List.copyOf(terms)));
                super.enqueue(tenantId, agentId, terms);
            }
        };

        var sources = List.<TraitPressureSource<?>>of(
                new InteractionPressureSource(),
                new GoalOutcomePressureSource());
        recorder = new DispositionSignalRecorder(sources, stateService, agentRegistry, signalWriter);
    }

    @Test
    void interactionSequenceProducesNonZeroActivations() {
        recorder.onInteractionAppraised(new InteractionAppraised(
                TENANT, AGENT, "subject-1", QualitySignal.POSITIVE, NOW));
        recorder.onInteractionAppraised(new InteractionAppraised(
                TENANT, AGENT, "subject-2", QualitySignal.NEGATIVE, NOW.plusSeconds(60)));
        recorder.onInteractionAppraised(new InteractionAppraised(
                TENANT, AGENT, "subject-1", QualitySignal.POSITIVE, NOW.plusSeconds(120)));

        assertThat(enqueuedSignals).hasSize(3);
        assertThat(enqueuedSignals.stream().map(s -> s.terms().get(0)).toList())
                .containsExactly("Ti", "Ne", "Ti");
    }

    @Test
    void goalOutcomeProducesNonZeroActivations() {
        var goalAppraisal = new io.casehub.neocortex.mindmap.GoalAppraisal() {
            @Override
            public List<CognitiveEmotion> appraise(
                    io.casehub.neocortex.mindmap.MindMapNode node,
                    io.casehub.neocortex.mindmap.AppraisalContext ctx) {
                String status = node.property("status").orElse("active");
                EmotionType type = "completed".equals(status)
                        ? EmotionType.SATISFACTION : EmotionType.DISAPPOINTMENT;
                double intensity = 0.72;
                return List.of(new CognitiveEmotion(type, intensity, node.id(),
                        Instant.now(), EmotionSource.INTRINSIC,
                        AlmaPadTable.project(type, intensity)));
            }
        };
        var clock = Clock.fixed(NOW, ZoneOffset.UTC);
        var phase = new GoalAffectPhase(mindMapStore, goalAppraisal, null, clock);

        var sgId = mindMapStore.createSubgraph(
                new SubgraphInput("Goals", SubgraphTypes.GOAL, null), TENANT);
        mindMapStore.addNode(NodeInput.of("Learn Spanish", sgId)
                .withProperties(Map.of("description", "language",
                        "status", "completed", "agent-id", AGENT)), TENANT);
        mindMapStore.addNode(NodeInput.of("Ship feature", sgId)
                .withProperties(Map.of("description", "feature",
                        "status", "abandoned", "agent-id", AGENT)), TENANT);

        phase.beginTick();
        phase.run(TENANT, List.of());
        var artifacts = phase.artifacts();

        assertThat(artifacts).hasSize(2);
        for (var artifact : artifacts) {
            recorder.onGoalOutcome(
                    (ConsolidationArtifact.GoalOutcomeDetected) artifact);
        }

        assertThat(enqueuedSignals).hasSize(2);
        var terms = enqueuedSignals.stream().map(s -> s.terms().get(0)).toList();
        assertThat(terms).contains("Ti");
        assertThat(terms).contains("Ne");
    }
}
```

- [ ] **Step 2: Run integration tests**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=ValencedSignalIntegrationTest`
Expected: all tests PASS

- [ ] **Step 3: Run full build to verify nothing is broken**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn clean install -pl mindmap-api,mindmap-inmem,mindmap-testing,mindmap-intelligence,cognition-api,cognition,cognitive-observability`
Expected: BUILD SUCCESS

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "test(cognition): integration test for valenced disposition signals

Verifies acceptance criterion: a sequence of positive and negative
interactions + goal outcomes with real memory writes produces non-zero
DispositionSignalStore activation counts via InteractionPressureSource
and GoalOutcomePressureSource.

Closes #1102

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## References

- `wsp-casehub-neocortex/specs/issue-1102-valenced-relationship-signals/decisions.md` — D1-D4 design decisions
- `cognition/src/main/java/.../RelationshipPressureSource.java` — dead code to delete (D1/D4)
- `cognition/src/main/java/.../InteractionPressureSource.java:13` — existing pattern for TraitPressureSource
- `cognition/src/main/java/.../DispositionSignalRecorder.java:58-64` — observer to remove + onInteractionAppraised pattern
- `mindmap-api/src/main/java/.../ConsolidationArtifact.java:5-33` — sealed hierarchy to extend
- `mindmap-intelligence/src/main/java/.../GoalAffectPhase.java:129-192` — OCC appraisal + terminal state detection
- `mindmap-intelligence/src/main/java/.../RecurringThoughtPhase.java:41,126-128,197` — pendingArtifacts pattern to follow
- `cognition/src/main/java/.../core/ConsolidationMediator.java:52-60` — artifact drain + relevance filter
- `cognition/src/main/java/.../core/CognitionCore.java:385-398` — drain loop where GoalOutcomeDetected is consumed
- `cognition/src/main/java/.../core/CognitionCore.java:649-656` — InteractionAppraised emission pattern
- `cognitive-api/src/main/java/.../EmotionType.java:6-22` — OCC emotion enum (SATISFACTION, RELIEF, DISAPPOINTMENT, DISTRESS)
- GitHub #1102, #1060, #126
