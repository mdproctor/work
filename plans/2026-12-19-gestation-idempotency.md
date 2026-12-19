# Gestation Idempotency Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** Design approved in chat (brainstorming session 2026-12-19)
**Focal issue:** #1382 — Gestation idempotency
**Issue group:** #1382

**Goal:** Verify consolidation phases don't duplicate nodes/edges on re-run; fix any that do.

**Architecture:** Extend `DarwinGestationTest` with a 3+3 idempotency contract (3 passes to converge, 3 more with zero delta). Add per-phase idempotency tests for the 6 structural mutation phases. Fix `SubThoughtConsolidationPhase` which lacks an existing-node guard. Add an LLM convergence test that verifies diminishing deltas across gestation cycles via `EngramSerializer` round-trip.

**Tech Stack:** Java 21, JUnit 5, AssertJ, InMemoryMindMapStore, InMemoryMemoryStore, InMemoryCapsEngine

## Global Constraints

- No new dependencies — all test infrastructure already exists
- All non-LLM tests run without network access or LLM credentials
- LLM convergence test tagged `@Tag("llm-eval")` — skipped in normal CI
- PhaseOutcome tracking used for mutation counts (not manual node counting)
- Fix must follow existing patterns (ExperienceConsolidation's absorbed-set guard)

---

## Batch 1: SubThoughtConsolidationPhase idempotency fix + per-phase tests

### Task 1: Fix SubThoughtConsolidationPhase — add existing-node guard

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/SubThoughtConsolidationPhase.java:267-313`
- Test: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/SubThoughtConsolidationPhaseTest.java`

**Interfaces:**
- Consumes: `MindMapStore.search()`, `MindMapQuery.withTraits()`, `ConsolidationTraits.GRADUATED_SUB_THOUGHT`
- Produces: Same `graduateSubThought` method, now idempotent — strengthens existing nodes instead of duplicating

- [ ] **Step 1: Write the failing test — `reRunProducesZeroDelta`**

Add to `SubThoughtConsolidationPhaseTest`:

```java
@Test
void reRunProducesZeroDelta() {
    for (int i = 0; i < 3; i++) {
        storeMemoryWithSubThought(SubThoughtTypes.CAUSAL_INFERENCE,
            "Inference " + i, "Sarah");
    }

    phase.beginTick();
    var firstOutcome = phase.runWithOutcome(TENANT, List.of());
    assertThat(firstOutcome.nodesAdded()).as("first run graduates").isGreaterThan(0);

    int nodeCount = mindMapStore.search(
        MindMapQuery.of(TENANT, 100).withTraits(Set.of(ConsolidationTraits.GRADUATED_SUB_THOUGHT))).size();

    // Fresh phase instance — simulates sentinel state surviving but phase instance reset
    var freshPhase = new SubThoughtConsolidationPhase(memoryStore, mindMapStore, 3);
    freshPhase.beginTick();
    var secondOutcome = freshPhase.runWithOutcome(TENANT, List.of());

    int nodeCountAfter = mindMapStore.search(
        MindMapQuery.of(TENANT, 100).withTraits(Set.of(ConsolidationTraits.GRADUATED_SUB_THOUGHT))).size();

    assertThat(secondOutcome.nodesAdded()).as("second run adds no new nodes").isZero();
    assertThat(nodeCountAfter).as("node count unchanged").isEqualTo(nodeCount);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl mindmap-intelligence -Dtest="SubThoughtConsolidationPhaseTest#reRunProducesZeroDelta" -Dsurefire.failIfNoSpecifiedTests=false`
Expected: FAIL — second run creates duplicate nodes because `graduateSubThought` doesn't check for existing nodes.

- [ ] **Step 3: Fix `graduateSubThought` — add existing-node lookup before creation**

In `SubThoughtConsolidationPhase.graduateSubThought()`, before `mindMapStore.addNode()` at line 289, add a check for an existing graduated node with matching entity+type+agent. If found, strengthen it instead of creating a duplicate:

```java
private String graduateSubThought(EntityTypePair pair, List<SubThoughtSource> sources,
                                  String tenantId, Map<String, String> transcriptRefs) {
    String subgraphId = SubgraphUtils.ensureNamedSubgraph(
            mindMapStore, "cognitive-" + pair.agent(), SubgraphTypes.COGNITIVE, tenantId);

    // Idempotency guard: check for existing graduated node with same entity+type+agent
    var existingNodes = mindMapStore.search(
            MindMapQuery.of(tenantId, 100)
                .withSubgraphId(subgraphId)
                .withTraits(Set.of(ConsolidationTraits.GRADUATED_SUB_THOUGHT)));
    String displayName = entityDisplayName(pair.entity(), tenantId);
    for (var existing : existingNodes) {
        if (pair.type().equals(existing.property("cognitiveKind").orElse(null))
                && pair.agent().equals(existing.property("agent-id").orElse(null))
                && existing.name().startsWith(displayName)) {
            // Strengthen existing node
            int oldCount = Integer.parseInt(existing.property("source-count").orElse("0"));
            mindMapStore.updateNode(existing.id(),
                    NodeUpdate.empty().withPropertiesToSet(
                            Map.of("source-count", String.valueOf(oldCount + sources.size()))),
                    tenantId);
            markSourcesGraduated(sources, tenantId);
            return existing.id();
        }
    }

    // No existing node — create new one
    Set<NodeRef> refs = new HashSet<>();
    for (var source : sources) {
        if (PERSISTED_SOURCE.equals(source.memoryId())) continue;
        refs.add(SubThoughtRef.of(source.memoryId(), source.subThoughtIndex()));
    }
    for (var source : sources) {
        if (PERSISTED_SOURCE.equals(source.memoryId())) continue;
        String tRef = transcriptRefs.get(source.memoryId());
        if (tRef != null) {
            refs.add(TranscriptRef.of(tRef));
            break;
        }
    }

    String nodeId = mindMapStore.addNode(
            NodeInput.of(displayName + " — " + pair.type(), subgraphId)
                     .withConfidence(Confidence.inferred(0.7, clock.instant()))
                     .withProvenance("sub-thought-graduation")
                     .withTraits(Set.of(ConsolidationTraits.GRADUATED_SUB_THOUGHT))
                     .withRefs(refs)
                     .withPrincipalId(io.casehub.platform.api.identity.PrincipalId.agent(pair.agent()))
                     .withProperties(Map.of(
                             "cognitiveKind", pair.type(),
                             io.casehub.neocortex.cognitive.AgentVisibility.AGENT_ID, pair.agent(),
                             "source-count", String.valueOf(sources.size()))),
            tenantId);
    lastNodesAdded++;

    markSourcesGraduated(sources, tenantId);
    return nodeId;
}

private void markSourcesGraduated(List<SubThoughtSource> sources, String tenantId) {
    for (var source : sources) {
        try {
            memoryStore.enrichAttributes(source.memoryId(),
                                         Map.of(SubThoughtAttributeKeys.graduated(source.subThoughtIndex()), "true"),
                                         tenantId);
        } catch (Exception e) {
            LOG.warning("Could not mark sub-thought graduated: " + source.memoryId()
                        + "#" + source.subThoughtIndex());
        }
    }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `mvn test -pl mindmap-intelligence -Dtest="SubThoughtConsolidationPhaseTest#reRunProducesZeroDelta" -Dsurefire.failIfNoSpecifiedTests=false`
Expected: PASS

- [ ] **Step 5: Run full SubThoughtConsolidationPhaseTest suite**

Run: `mvn test -pl mindmap-intelligence -Dtest="SubThoughtConsolidationPhaseTest" -Dsurefire.failIfNoSpecifiedTests=false`
Expected: All existing tests still pass — the guard only activates on re-runs.

- [ ] **Step 6: Commit**

```bash
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/SubThoughtConsolidationPhase.java
git add mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/SubThoughtConsolidationPhaseTest.java
git commit -m "fix: SubThoughtConsolidationPhase idempotency — guard against duplicate graduated nodes

Add existing-node lookup before creating graduated cognitive nodes.
If a node with the same (entity, cognitiveKind, agent-id) triple already
exists, strengthen it instead of creating a duplicate.

Refs casehubio/neocortex#1382"
```

---

### Task 2: Per-phase idempotency tests for the remaining 5 phases

**Files:**
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/MergeDetectionPhaseTest.java`
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ExperienceConsolidationPhaseTest.java`
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/BehavioralSynthesisPhaseTest.java`
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/SchemaDiscoveryPhaseTest.java`
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/RetokenisationPhaseTest.java`

**Interfaces:**
- Consumes: Each phase's `runWithOutcome()` returning `PhaseOutcome` with mutation counts
- Produces: One `reRunProducesZeroDelta` test per phase class

Each test follows the same pattern: set up data, run the phase once, run it again, assert zero additional mutations. The specifics vary by phase since each has different data requirements.

- [ ] **Step 1: Add `reRunProducesZeroDelta` to MergeDetectionPhaseTest**

Pattern: create two similar-named nodes (above auto-merge threshold), run phase (merges them), run again (nothing to merge).

```java
@Test
void reRunProducesZeroDelta() {
    // Setup: two similar nodes that will auto-merge
    String sgId = mindMapStore.listSubgraphs(TENANT).getFirst().id();
    mindMapStore.addNode(NodeInput.of("Charles Darwin", sgId), TENANT);
    mindMapStore.addNode(NodeInput.of("Charles R. Darwin", sgId), TENANT);

    phase.beginTick();
    phase.run(TENANT, List.of());
    int nodesAfterFirst = mindMapStore.search(MindMapQuery.of(TENANT, 1000)).size();

    phase.beginTick();
    var secondOutcome = phase.runWithOutcome(TENANT, List.of());
    int nodesAfterSecond = mindMapStore.search(MindMapQuery.of(TENANT, 1000)).size();

    assertThat(nodesAfterSecond).as("node count unchanged on re-run").isEqualTo(nodesAfterFirst);
    assertThat(secondOutcome.totalMutations()).as("zero mutations on re-run").isZero();
}
```

Note: MergeDetectionPhaseTest may need setup adjustments — read the test's `@BeforeEach` to understand how nodes are created and what `phase` refers to. The pattern above is illustrative; adjust constructor arguments and node setup to match the test class's existing patterns.

- [ ] **Step 2: Add `reRunProducesZeroDelta` to ExperienceConsolidationPhaseTest**

The existing `dedupGuard_reprocessedMemoryNotDuplicated` test at line 170 already covers this. Verify it also checks `PhaseOutcome`:

```java
@Test
void reRunProducesZeroDelta() {
    storeExperience("a1", "observation", "same event",
        Map.of("subject", "A"), 0.8);
    phase.run(TENANT, List.of());

    var freshPhase = new ExperienceConsolidationPhase(
        memoryStore, mindMapStore, scorer, classifier, 0.5, 20);
    freshPhase.beginTick();
    var outcome = freshPhase.runWithOutcome(TENANT, List.of());

    assertThat(outcome.nodesAdded()).as("no new nodes on re-run").isZero();
    assertThat(outcome.edgesAdded()).as("no new edges on re-run").isZero();
    assertThat(cognitiveNodes()).hasSize(1);
}
```

- [ ] **Step 3: Add `reRunProducesZeroDelta` to BehavioralSynthesisPhaseTest**

Requires graduated cognitive nodes as input. Setup: create a cognitive node with the right properties, run behavioral synthesis, run again.

```java
@Test
void reRunProducesZeroDelta() {
    // Setup graduated cognitive node (prerequisite for behavioral synthesis)
    // Follow the test class's existing setup pattern for creating cognitive nodes
    setupGraduatedCognitiveNode();

    phase.beginTick();
    phase.run(TENANT, List.of());
    int attractorCount = behavioralNodes().size();

    phase.beginTick();
    var secondOutcome = phase.runWithOutcome(TENANT, List.of());
    int attractorCountAfter = behavioralNodes().size();

    assertThat(secondOutcome.nodesAdded()).as("no new attractors on re-run").isZero();
    assertThat(attractorCountAfter).as("attractor count unchanged").isEqualTo(attractorCount);
}
```

Note: Read `BehavioralSynthesisPhaseTest` to understand the existing test setup — it needs a `SituationClassifier`, CAPS topology, and graduated cognitive nodes. Match the existing helper methods.

- [ ] **Step 4: Add `reRunProducesZeroDelta` to SchemaDiscoveryPhaseTest**

Schema overwrites are by design, but the total mutation count should be zero on re-run (same data = same schema = no updates needed if values match).

```java
@Test
void reRunProducesZeroDelta() {
    // Setup: enough nodes of one type to trigger schema discovery
    setupNodesForSchemaDiscovery();

    phase.beginTick();
    phase.run(TENANT, List.of());

    phase.beginTick();
    var secondOutcome = phase.runWithOutcome(TENANT, List.of());

    assertThat(secondOutcome.nodesUpdated()).as("no schema updates on re-run with same data").isZero();
}
```

Note: Read `SchemaDiscoveryPhaseTest` for setup patterns. If the phase unconditionally overwrites schema properties, `nodesUpdated` may be non-zero — in that case, assert the values are identical instead (node count delta = 0).

- [ ] **Step 5: Add `reRunProducesZeroDelta` to RetokenisationPhaseTest**

The existing `idempotent_on_already_tokenised_text` test covers the core case. Add a PhaseOutcome-based variant:

```java
@Test
void reRunProducesZeroDelta() {
    // Setup: memory with entity name that gets tokenised
    setupMemoryWithEntityName();

    phase.beginTick();
    phase.run(TENANT, List.of());

    var freshPhase = createRetokenisationPhase(); // fresh instance, same stores
    freshPhase.beginTick();
    var outcome = freshPhase.runWithOutcome(TENANT, List.of());

    assertThat(outcome.totalMutations()).as("zero mutations on re-run").isZero();
}
```

Note: Read `RetokenisationPhaseTest` for the exact setup and constructor pattern.

- [ ] **Step 6: Run all 6 phase test suites**

Run: `mvn test -pl mindmap-intelligence -Dtest="SubThoughtConsolidationPhaseTest,MergeDetectionPhaseTest,ExperienceConsolidationPhaseTest,BehavioralSynthesisPhaseTest,SchemaDiscoveryPhaseTest,RetokenisationPhaseTest" -Dsurefire.failIfNoSpecifiedTests=false`
Expected: All pass. If SchemaDiscoveryPhase over-reports updates, adjust the assertion to check value equality instead of zero mutations.

- [ ] **Step 7: Commit**

```bash
git add mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/
git commit -m "test: per-phase idempotency tests for 6 consolidation phases

Each phase's test class now has reRunProducesZeroDelta verifying that
running the phase twice on the same data produces zero additional
mutations. Covers MergeDetection, ExperienceConsolidation,
BehavioralSynthesis, SchemaDiscovery, SubThoughtConsolidation,
and Retokenisation.

Refs casehubio/neocortex#1382"
```

---

## Batch 2: Full-pipeline 3+3 idempotency test

### Task 3: Add 3+3 idempotency nested class to DarwinGestationTest

**Files:**
- Modify: `memory-seeding/src/test/java/io/casehub/neocortex/memory/seeding/engram/DarwinGestationTest.java`

**Interfaces:**
- Consumes: `gestationPhases` (List<ConsolidationPhase>), `captureQuality()`, `PhaseOutcome`, `countEdges()`
- Produces: New `IdempotencyContract` nested class with 3+3 assertions

- [ ] **Step 1: Add field to capture per-pass PhaseOutcome breakdown**

The existing `runPhasesToConvergence()` already stores per-phase outcomes in `PassResult`. Add a field to track them:

```java
// In the class fields (after convergenceResult)
private List<PassResult> allPasses;
```

After `convergenceResult = runPhasesToConvergence();` in `importAndGestate()`, save the passes:

```java
allPasses = convergenceResult.passes();
```

- [ ] **Step 2: Add the IdempotencyContract nested class**

```java
@Nested
class IdempotencyContract {

    @Test
    void convergesWithinThreePasses() {
        assertThat(allPasses).as("at least 1 pass ran").isNotEmpty();
        boolean convergedByThree = allPasses.size() >= 3
                && allPasses.get(2).totalMutations() == 0;
        boolean convergedEarlier = allPasses.stream()
                .limit(3)
                .anyMatch(p -> p.totalMutations() == 0);
        assertThat(convergedByThree || convergedEarlier)
                .as("gestation converges within 3 passes (actual passes to convergence: %d)",
                    allPasses.stream().takeWhile(p -> p.totalMutations() > 0).count() + 1)
                .isTrue();
    }

    @Test
    void threeAdditionalPassesProduceZeroDelta() {
        // Run 3 more passes beyond what importAndGestate already ran
        int nodesBefore = mindMap.search(MindMapQuery.of(TENANT, 100_000)).size();
        int edgesBefore = countEdges();
        var qualityBefore = captureQuality();

        for (int extra = 0; extra < 3; extra++) {
            var passOutcome = PhaseOutcome.ZERO;
            for (var phase : gestationPhases) {
                phase.beginTick();
                passOutcome = passOutcome.plus(phase.runWithOutcome(TENANT, List.of()));
            }
            assertThat(passOutcome.totalMutations())
                    .as("extra pass %d produces zero mutations", extra + 1)
                    .isZero();
        }

        int nodesAfter = mindMap.search(MindMapQuery.of(TENANT, 100_000)).size();
        int edgesAfter = countEdges();
        var qualityAfter = captureQuality();

        assertThat(nodesAfter).as("node count unchanged after 3 extra passes").isEqualTo(nodesBefore);
        assertThat(edgesAfter).as("edge count unchanged after 3 extra passes").isEqualTo(edgesBefore);
        assertThat(qualityAfter.orphanRatio).as("orphan ratio unchanged").isEqualTo(qualityBefore.orphanRatio);
        assertThat(qualityAfter.traitedNodeCount).as("trait count unchanged").isEqualTo(qualityBefore.traitedNodeCount);
    }

    @Test
    void perPhaseZeroDeltaOnExtraPasses() {
        // Verify each individual phase reports zero on an extra pass
        for (var phase : gestationPhases) {
            phase.beginTick();
            var outcome = phase.runWithOutcome(TENANT, List.of());
            assertThat(outcome.totalMutations())
                    .as("phase '%s' produces zero mutations on extra pass", phase.name())
                    .isZero();
        }
    }
}
```

- [ ] **Step 3: Run DarwinGestationTest to verify**

Run: `mvn test -pl memory-seeding -Dtest="DarwinGestationTest" -Dsurefire.failIfNoSpecifiedTests=false`
Expected: All tests pass including the new IdempotencyContract tests. If `convergesWithinThreePasses` fails, that's the signal the issue predicted — either a phase has an idempotency bug or the convergence rate is too slow. Diagnose before adjusting the threshold.

- [ ] **Step 4: Commit**

```bash
git add memory-seeding/src/test/java/io/casehub/neocortex/memory/seeding/engram/DarwinGestationTest.java
git commit -m "test: 3+3 idempotency contract for gestation pipeline

Add IdempotencyContract nested class: verifies gestation converges within
3 passes, then 3 additional passes produce zero node/edge/metric delta.
Also checks each phase individually reports zero mutations after
convergence.

Refs casehubio/neocortex#1382"
```

---

## Batch 3: LLM convergence test

### Task 4: LLM convergence test with EngramSerializer round-trip

**Files:**
- Create: `memory-seeding/src/test/java/io/casehub/neocortex/memory/seeding/engram/DarwinConvergenceTest.java`

**Interfaces:**
- Consumes: `EngramImporter`, `EngramSerializer`, `InceptionConsolidationFactory`, `DarwinFullGestationTest` patterns
- Produces: LLM convergence test verifying diminishing deltas across 2+ gestation cycles

- [ ] **Step 1: Write the test class skeleton**

Read `DarwinFullGestationTest` first to understand LLM phase wiring (KnowledgeEnrichmentPhase, QualityRemediationPhase, Vertex AI setup). The convergence test follows the same pattern but runs multiple cycles.

```java
package io.casehub.neocortex.memory.seeding.engram;

import io.casehub.neocortex.caps.testing.InMemoryCapsEngine;
import io.casehub.neocortex.cognitive.index.CognitiveDefaultsRegistry;
import io.casehub.neocortex.memory.inmem.InMemoryMemoryStore;
import io.casehub.neocortex.mindmap.MindMapQuery;
import io.casehub.neocortex.mindmap.inmem.InMemoryMindMapStore;
import io.casehub.neocortex.mindmap.intelligence.consolidation.ConsolidationPhase;
import io.casehub.neocortex.mindmap.intelligence.consolidation.PhaseOutcome;
import org.junit.jupiter.api.Tag;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.TestInstance;

import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.util.ArrayList;
import java.util.List;

import static io.casehub.neocortex.memory.seeding.engram.EngramImporterTest.PRINCIPAL;
import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assumptions.assumeTrue;

@Tag("llm-eval")
@TestInstance(TestInstance.Lifecycle.PER_CLASS)
class DarwinConvergenceTest {

    private static final String TENANT = "tenant-1";
    private static final String AGENT = "darwin";
    private static final int CONSOLIDATION_PASSES = 3;
    private static final int CYCLES = 2;

    @Test
    void convergenceCycle_diminishingDeltas() throws IOException {
        var engramPath = DarwinGestationTest.resolveEngramPath();
        assumeTrue(Files.exists(engramPath), "Darwin engram not found");

        var cycleMutations = new ArrayList<Integer>();

        // Initial import
        var mindMap = new InMemoryMindMapStore();
        var memory = new InMemoryMemoryStore(PRINCIPAL);
        var caps = new InMemoryCapsEngine();
        var registry = new CognitiveDefaultsRegistry();
        var importer = new EngramImporter(mindMap, memory, caps, registry);

        try (var is = Files.newInputStream(engramPath)) {
            importer.importEngram(is, new ImportConfig(TENANT, AGENT, "Charles Darwin", "darwin"));
        }

        for (int cycle = 0; cycle < CYCLES; cycle++) {
            // Wire gestation phases (including LLM phases)
            var phases = wireGestationPhases(mindMap, memory, caps, registry);

            // Run consolidation passes, accumulate total mutations
            int totalMutations = 0;
            for (int pass = 0; pass < CONSOLIDATION_PASSES; pass++) {
                var passOutcome = PhaseOutcome.ZERO;
                for (var phase : phases) {
                    phase.beginTick();
                    passOutcome = passOutcome.plus(phase.runWithOutcome(TENANT, List.of()));
                }
                totalMutations += passOutcome.totalMutations();
            }
            cycleMutations.add(totalMutations);

            if (cycle < CYCLES - 1) {
                // Serialize and re-import into fresh stores
                String enrichedEngram = EngramSerializer.serialize(
                        mindMap, memory, caps, registry, TENANT, "Charles Darwin");

                mindMap = new InMemoryMindMapStore();
                memory = new InMemoryMemoryStore(PRINCIPAL);
                caps = new InMemoryCapsEngine();
                registry = new CognitiveDefaultsRegistry();
                importer = new EngramImporter(mindMap, memory, caps, registry);

                importer.importEngram(
                        new ByteArrayInputStream(enrichedEngram.getBytes(StandardCharsets.UTF_8)),
                        new ImportConfig(TENANT, AGENT, "Charles Darwin", "darwin"));
            }
        }

        // Assert diminishing deltas
        System.out.printf("  Convergence cycle mutations: %s%n", cycleMutations);
        for (int i = 1; i < cycleMutations.size(); i++) {
            assertThat(cycleMutations.get(i))
                    .as("cycle %d mutations (%d) < cycle %d mutations (%d)",
                        i + 1, cycleMutations.get(i), i, cycleMutations.get(i - 1))
                    .isLessThan(cycleMutations.get(i - 1));
        }
    }

    private List<ConsolidationPhase> wireGestationPhases(
            InMemoryMindMapStore mindMap, InMemoryMemoryStore memory,
            InMemoryCapsEngine caps, CognitiveDefaultsRegistry registry) {
        // Wire the same 17 phases as DarwinFullGestationTest, including LLM phases.
        // Copy the phase wiring from DarwinFullGestationTest's setup method.
        // Key difference: KnowledgeEnrichmentPhase and QualityRemediationPhase need
        // a ChatLanguageModel (Vertex AI). Follow DarwinFullGestationTest's pattern.
        // TODO: implementer copies the exact wiring from DarwinFullGestationTest
        throw new UnsupportedOperationException("Wire phases from DarwinFullGestationTest");
    }
}
```

- [ ] **Step 2: Copy LLM phase wiring from DarwinFullGestationTest**

Read `DarwinFullGestationTest` and copy the exact phase wiring into `wireGestationPhases()`. This includes Vertex AI ChatLanguageModel setup, KnowledgeEnrichmentPhase, QualityRemediationPhase, and all 17 non-LLM phases. Use `InceptionConsolidationFactory` methods matching the existing test.

- [ ] **Step 3: Make `resolveEngramPath()` package-visible in DarwinGestationTest**

The convergence test needs to find the engram. Change the visibility of `resolveEngramPath()` in `DarwinGestationTest` from `private` to package-private (remove `private` keyword, or make `static`). It's already `static`, so just change to default visibility:

```java
// In DarwinGestationTest — change from:
private static Path resolveEngramPath() {
// To:
static Path resolveEngramPath() {
```

- [ ] **Step 4: Run the LLM convergence test**

Run: `mvn test -pl memory-seeding -Dtest="DarwinConvergenceTest" -Dsurefire.failIfNoSpecifiedTests=false -Dgroups="llm-eval"`
Expected: PASS — cycle 2 mutations < cycle 1 mutations. If it fails, the LLM phases are introducing non-convergent mutations, which needs investigation.

- [ ] **Step 5: Commit**

```bash
git add memory-seeding/src/test/java/io/casehub/neocortex/memory/seeding/engram/DarwinConvergenceTest.java
git add memory-seeding/src/test/java/io/casehub/neocortex/memory/seeding/engram/DarwinGestationTest.java
git commit -m "test: LLM convergence test — diminishing deltas across gestation cycles

DarwinConvergenceTest verifies that gestate → serialize → re-import →
re-gestate produces fewer mutations in each cycle. Uses EngramSerializer
round-trip to create enriched engrams. Tagged llm-eval (requires Vertex AI).

Refs casehubio/neocortex#1382"
```

---

## References

- [DarwinGestationTest.java:328-360] — existing runPhasesToConvergence loop
- [DarwinGestationTest.java:960-970] — existing settledGraphRemainsStable (1-pass check)
- [SubThoughtConsolidationPhase.java:267-313] — graduateSubThought method (fix target)
- [ExperienceConsolidationPhaseTest.java:170] — dedupGuard pattern to follow
- [EngramSerializer.java] — round-trip serializer for LLM convergence test
- [InceptionConsolidationFactory] — phase wiring factory
- [GitHub #1382] — Gestation idempotency issue
- [GitHub #1370] — Epic: pipeline cycle requiring convergence
