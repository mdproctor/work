# ConfidenceCalibrationPhase Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** `docs/specs/issue-1362-confidence-calibration-phase/2026-12-13-confidence-calibration-design.md`
**Focal issue:** #1362 — ConfidenceCalibrationPhase
**Issue group:** #1362

**Goal:** Add a consolidation phase that adjusts node confidence values based on corroboration evidence (edge count, memory mentions, source diversity).

**Architecture:** Single class `ConfidenceCalibrationPhase` in `mindmap-intelligence` consolidation package, following the established `ConsolidationPhase` pattern. Config record for tunable thresholds. Memory mention cache built once per tick via `CaseMemoryStore.scan()`. Factory method in `InceptionConsolidationFactory`, wired into both `GenerationPipeline.runGestation()` and CDI `ConsolidationScheduler`.

**Tech Stack:** Java 21, JUnit 5, AssertJ, InMemoryMindMapStore, InMemoryMemoryStore

## Global Constraints

- Java 21, Quarkus 3.39.3
- No new dependencies — uses existing `mindmap-api`, `memory-api`, `cognitive-api` types
- Follows `ConsolidationPhase` interface contract
- `@Priority(44)` — after content-producing phases (enrichment has no priority; CuriosityRefreshPhase is 40), before GoalRecognitionPhase(45)
- Config record with `@WithDefault` annotations for SmallRye — non-empty defaults required
- Progress reporting via `ProgressScope` from #1376

---

## Batch 1: Core — ConfidenceCalibrationConfig and ConfidenceCalibrationPhase with scoring logic

### Task 1: ConfidenceCalibrationConfig record and ConfidenceCalibrationPhase with scoring

**Files:**
- Create: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConfidenceCalibrationConfig.java`
- Create: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConfidenceCalibrationPhase.java`
- Create: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConfidenceCalibrationPhaseTest.java`

**Interfaces:**
- Consumes: `ConsolidationPhase` (interface), `MindMapStore.nodesIn()`, `MindMapStore.neighbors()`, `MindMapStore.listSubgraphs()`, `MindMapStore.updateNode()`, `CaseMemoryStore.scan()`, `MindMapNode.confidence()`, `MindMapNode.property()`, `NodeUpdate.empty().withConfidence().withPropertiesToSet()`, `Confidence.withValue()`, `ConfidenceOrigin.STATED`, `ProgressScope`, `MemoryScanRequest`
- Produces: `ConfidenceCalibrationPhase` class (used by factory and pipeline wiring in Task 2), `ConfidenceCalibrationConfig` record (constructor param for phase)

**ConfidenceCalibrationConfig record:**

```java
package io.casehub.neocortex.mindmap.intelligence.consolidation;

public record ConfidenceCalibrationConfig(
    int edgeSaturation,
    int mentionSaturation,
    int sourceSaturation,
    double edgeWeight,
    double mentionWeight,
    double diversityWeight
) {}
```

**ConfidenceCalibrationPhase — key methods:**

- `name()` → `"confidence-calibration"`
- `run(tenantId, subgraphPriority)`:
  1. Build mention cache via `buildMentionCache(tenantId)` — paginated scan of experience memories, parse `related_entities` attribute, return `Map<String, Integer>`
  2. Iterate all subgraphs → all nodes via `store.listSubgraphs(tenantId)` then `store.nodesIn(sgId, tenantId)`
  3. For each node: collect signals, compute corroboration score, apply origin-aware rule
  4. Update changed nodes with `store.updateNode()`
- `buildMentionCache(tenantId)` — scan `CaseMemoryStore` with domain `"experience"`, parse `related_entities` comma-separated attribute, count per entity name. Paginate with 500-item pages until exhausted.
- `computeCorroboration(edgeCount, mentionCount, sourceCount, hasSourceDiversity)` — the weighted normalized sum formula from spec. When `hasSourceDiversity` is false, redistribute weights proportionally across edge and mention signals only.
- Origin-aware rule: STATED → `max(original, corroboration)`, all others → `corroboration` directly.

- [ ] **Step 1: Write failing tests for scoring formula**

```java
package io.casehub.neocortex.mindmap.intelligence.consolidation;

import io.casehub.neocortex.cognitive.Confidence;
import io.casehub.neocortex.cognitive.ConfidenceOrigin;
import io.casehub.neocortex.memory.Memory;
import io.casehub.neocortex.memory.MemoryDomain;
import io.casehub.neocortex.memory.MemoryInput;
import io.casehub.neocortex.memory.Subject;
import io.casehub.neocortex.memory.inmem.InMemoryMemoryStore;
import io.casehub.neocortex.mindmap.EdgeInput;
import io.casehub.neocortex.mindmap.MindMapNode;
import io.casehub.neocortex.mindmap.NodeInput;
import io.casehub.neocortex.mindmap.SubgraphInput;
import io.casehub.neocortex.mindmap.inmem.InMemoryMindMapStore;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.time.Instant;
import java.util.List;
import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.within;

class ConfidenceCalibrationPhaseTest {

    private static final String TENANT = "test-tenant";
    private static final ConfidenceCalibrationConfig DEFAULT_CONFIG =
            new ConfidenceCalibrationConfig(10, 5, 3, 0.4, 0.4, 0.2);

    private InMemoryMindMapStore store;
    private InMemoryMemoryStore memoryStore;
    private ConfidenceCalibrationPhase phase;

    @BeforeEach
    void setUp() {
        store = new InMemoryMindMapStore();
        memoryStore = new InMemoryMemoryStore();
        phase = new ConfidenceCalibrationPhase(store, memoryStore, DEFAULT_CONFIG);
    }

    @Test
    void nameIsConfidenceCalibration() {
        assertThat(phase.name()).isEqualTo("confidence-calibration");
    }

    @Test
    void corroborationWithAllThreeSignals() {
        // 5 edges (5/10=0.5), 3 mentions (3/5=0.6), 2 sources (2/3=0.667)
        double score = phase.computeCorroboration(5, 3, 2, true);
        // 0.4*0.5 + 0.4*0.6 + 0.2*0.667 = 0.200 + 0.240 + 0.133 = 0.573
        assertThat(score).isCloseTo(0.573, within(0.01));
    }

    @Test
    void corroborationWithoutSourceDiversity() {
        // 5 edges (5/10=0.5), 3 mentions (3/5=0.6), no source diversity
        double score = phase.computeCorroboration(5, 3, 0, false);
        // totalWeight = 0.4+0.4 = 0.8
        // (0.4/0.8)*0.5 + (0.4/0.8)*0.6 = 0.5*0.5 + 0.5*0.6 = 0.250 + 0.300 = 0.550
        assertThat(score).isCloseTo(0.55, within(0.01));
    }

    @Test
    void corroborationSaturatesAtOne() {
        // 20 edges (capped at 10/10=1.0), 10 mentions (capped at 5/5=1.0), 5 sources (capped at 3/3=1.0)
        double score = phase.computeCorroboration(20, 10, 5, true);
        assertThat(score).isCloseTo(1.0, within(0.001));
    }

    @Test
    void corroborationWithZeroSignals() {
        double score = phase.computeCorroboration(0, 0, 0, true);
        assertThat(score).isCloseTo(0.0, within(0.001));
    }
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -pl mindmap-intelligence -Dtest=ConfidenceCalibrationPhaseTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: Compilation failure — classes not found

- [ ] **Step 3: Create ConfidenceCalibrationConfig record**

```java
package io.casehub.neocortex.mindmap.intelligence.consolidation;

public record ConfidenceCalibrationConfig(
    int edgeSaturation,
    int mentionSaturation,
    int sourceSaturation,
    double edgeWeight,
    double mentionWeight,
    double diversityWeight
) {}
```

- [ ] **Step 4: Create ConfidenceCalibrationPhase with scoring logic**

```java
package io.casehub.neocortex.mindmap.intelligence.consolidation;

import io.casehub.neocortex.cognitive.Confidence;
import io.casehub.neocortex.cognitive.ConfidenceOrigin;
import io.casehub.neocortex.memory.CaseMemoryStore;
import io.casehub.neocortex.memory.Memory;
import io.casehub.neocortex.memory.MemoryScanRequest;
import io.casehub.neocortex.mindmap.MindMapNode;
import io.casehub.neocortex.mindmap.MindMapStore;
import io.casehub.neocortex.mindmap.NodeUpdate;

import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.logging.Logger;

public class ConfidenceCalibrationPhase implements ConsolidationPhase {

    private static final Logger LOG = Logger.getLogger(
            ConfidenceCalibrationPhase.class.getName());

    private final MindMapStore store;
    private final CaseMemoryStore memoryStore;
    private final ConfidenceCalibrationConfig config;
    private volatile io.casehub.neocortex.cognition.progress.ProgressScope progressScope;

    public ConfidenceCalibrationPhase(MindMapStore store, CaseMemoryStore memoryStore,
                                      ConfidenceCalibrationConfig config) {
        this.store = store;
        this.memoryStore = memoryStore;
        this.config = config;
    }

    @Override
    public String name() {
        return "confidence-calibration";
    }

    @Override
    public void setProgressScope(io.casehub.neocortex.cognition.progress.ProgressScope scope) {
        this.progressScope = scope;
    }

    @Override
    public void run(String tenantId, List<String> subgraphPriority) {
        var scope = progressScope != null ? progressScope
                : io.casehub.neocortex.cognition.progress.ProgressScope.NOOP;

        Map<String, Integer> mentionCache = buildMentionCache(tenantId);

        var subgraphs = store.listSubgraphs(tenantId);
        int totalNodes = 0;
        int updated = 0;
        int failed = 0;

        // discover sub-stage: count nodes
        List<MindMapNode> allNodes;
        try (var discover = scope.beginSubStage("discover",
                "Scanning nodes for calibration", 0)) {
            allNodes = subgraphs.stream()
                    .flatMap(sg -> store.nodesIn(sg.id(), tenantId).stream())
                    .toList();
            totalNodes = allNodes.size();
            discover.item(1, totalNodes, 0,
                    "found " + totalNodes + " nodes across " + subgraphs.size() + " subgraphs");
        }

        if (allNodes.isEmpty()) return;

        // resolve sub-stage: calibrate
        try (var resolve = scope.beginSubStage("resolve",
                "Calibrating confidence", totalNodes)) {
            int processed = 0;
            for (MindMapNode node : allNodes) {
                int edgeCount = store.neighbors(node.id(), tenantId).size();
                int mentionCount = mentionCache.getOrDefault(node.name(), 0);
                var sourceProp = node.property("source-passages");
                boolean hasSourceDiversity = sourceProp.isPresent();
                int sourceCount = sourceProp.map(s -> s.split(",").length).orElse(0);

                double corroboration = computeCorroboration(
                        edgeCount, mentionCount, sourceCount, hasSourceDiversity);

                Confidence original = node.confidence();
                double newValue;
                if (original.origin() == ConfidenceOrigin.STATED) {
                    newValue = Math.max(original.value(), corroboration);
                } else {
                    newValue = corroboration;
                }

                processed++;
                if (Math.abs(newValue - original.value()) > 1e-9) {
                    store.updateNode(node.id(),
                            NodeUpdate.empty()
                                    .withConfidence(original.withValue(newValue))
                                    .withPropertiesToSet(
                                            Map.of("confidence-calibrated", "true")),
                            tenantId);
                    updated++;
                }
                resolve.item(processed, updated, failed, node.name());
            }
        }

        LOG.info("Confidence calibration: " + updated + " of " + totalNodes
                + " nodes updated [tenant=" + tenantId + "]");
    }

    Map<String, Integer> buildMentionCache(String tenantId) {
        Map<String, Integer> cache = new HashMap<>();
        String cursor = null;
        while (true) {
            var request = new MemoryScanRequest(tenantId, "experience",
                    null, null, 500, cursor);
            List<Memory> page = memoryStore.scan(request);
            if (page.isEmpty()) break;
            for (Memory mem : page) {
                String related = mem.attributes().getOrDefault("related_entities", "");
                if (related.isBlank()) continue;
                for (String part : related.split(",")) {
                    String name = part.strip();
                    if (!name.isEmpty()) {
                        cache.merge(name, 1, Integer::sum);
                    }
                }
            }
            cursor = page.getLast().memoryId();
        }
        return cache;
    }

    double computeCorroboration(int edgeCount, int mentionCount,
                                int sourceCount, boolean hasSourceDiversity) {
        double edgeScore = Math.min(1.0, (double) edgeCount / config.edgeSaturation());
        double mentionScore = Math.min(1.0, (double) mentionCount / config.mentionSaturation());

        if (hasSourceDiversity) {
            double diversityScore = Math.min(1.0, (double) sourceCount / config.sourceSaturation());
            return config.edgeWeight() * edgeScore
                    + config.mentionWeight() * mentionScore
                    + config.diversityWeight() * diversityScore;
        }

        double totalWeight = config.edgeWeight() + config.mentionWeight();
        return (config.edgeWeight() / totalWeight) * edgeScore
                + (config.mentionWeight() / totalWeight) * mentionScore;
    }
}
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `mvn test -pl mindmap-intelligence -Dtest=ConfidenceCalibrationPhaseTest`
Expected: 5 tests PASS

- [ ] **Step 6: Add tests for origin-aware application and memory mention cache**

Add to `ConfidenceCalibrationPhaseTest`:

```java
@Test
void statedConfidenceNeverLowered() {
    String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
    // High stated confidence (0.9) with no corroboration evidence
    String nodeId = store.addNode(NodeInput.of("Darwin", sgId)
            .withConfidence(Confidence.stated(0.9, Instant.now())), TENANT);

    phase.run(TENANT, List.of());

    MindMapNode updated = store.getNode(nodeId, TENANT);
    // corroboration = 0 (no edges, no mentions, no sources), but STATED ⇒ max(0.9, 0.0) = 0.9
    assertThat(updated.confidence().value()).isCloseTo(0.9, within(0.001));
}

@Test
void statedConfidenceRaisedByStrongCorroboration() {
    String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
    String darwinId = store.addNode(NodeInput.of("Darwin", sgId)
            .withConfidence(Confidence.stated(0.3, Instant.now())), TENANT);
    // Add 10 edges to saturate edge score
    for (int i = 0; i < 10; i++) {
        String otherId = store.addNode(NodeInput.of("related-" + i, sgId), TENANT);
        store.addEdge(EdgeInput.of(darwinId, otherId, "knows"), TENANT);
    }
    // Add 5 memory mentions to saturate mention score
    for (int i = 0; i < 5; i++) {
        memoryStore.store(new MemoryInput("test-entity", io.casehub.neocortex.memory.MemoryDomain.EXPERIENCE,
                TENANT, null, "memory " + i,
                Map.of("related_entities", "Darwin"), Instant.now(),
                null, null, null, null));
    }

    phase.run(TENANT, List.of());

    MindMapNode updated = store.getNode(darwinId, TENANT);
    // corroboration ≈ 1.0 (10/10 + 5/5 → redistributed without sources ≈ 1.0)
    // STATED: max(0.3, ~1.0) ≈ 1.0
    assertThat(updated.confidence().value()).isGreaterThan(0.3);
    assertThat(updated.property("confidence-calibrated")).hasValue("true");
}

@Test
void inferredConfidenceReplacedFreely() {
    String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
    String nodeId = store.addNode(NodeInput.of("Darwin", sgId)
            .withConfidence(Confidence.inferred(0.9, Instant.now())), TENANT);
    // No corroboration evidence → score near 0

    phase.run(TENANT, List.of());

    MindMapNode updated = store.getNode(nodeId, TENANT);
    // INFERRED: newValue = corroboration ≈ 0.0
    assertThat(updated.confidence().value()).isLessThan(0.1);
    assertThat(updated.property("confidence-calibrated")).hasValue("true");
}

@Test
void mentionCacheCountsAcrossMultipleMemories() {
    for (int i = 0; i < 3; i++) {
        memoryStore.store(new MemoryInput("test-entity", io.casehub.neocortex.memory.MemoryDomain.EXPERIENCE,
                TENANT, null, "memory " + i,
                Map.of("related_entities", "Darwin,Beagle"), Instant.now(),
                null, null, null, null));
    }

    Map<String, Integer> cache = phase.buildMentionCache(TENANT);
    assertThat(cache).containsEntry("Darwin", 3);
    assertThat(cache).containsEntry("Beagle", 3);
}

@Test
void noUpdateWhenConfidenceUnchanged() {
    String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
    // A node with 0.0 confidence and no evidence → score = 0.0, no change needed
    String nodeId = store.addNode(NodeInput.of("Darwin", sgId)
            .withConfidence(Confidence.inferred(0.0, Instant.now())), TENANT);

    phase.run(TENANT, List.of());

    MindMapNode updated = store.getNode(nodeId, TENANT);
    // No property set because value didn't change
    assertThat(updated.property("confidence-calibrated")).isEmpty();
}

@Test
void sourcePassagesSignalUsedWhenPresent() {
    String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
    String nodeId = store.addNode(NodeInput.of("Darwin", sgId)
            .withConfidence(Confidence.inferred(0.0, Instant.now()))
            .withProperties(Map.of("source-passages", "p1,p2,p3")), TENANT);

    phase.run(TENANT, List.of());

    MindMapNode updated = store.getNode(nodeId, TENANT);
    // With 3 sources (3/3=1.0 diversity) and 0 edges, 0 mentions:
    // 0.4*0 + 0.4*0 + 0.2*1.0 = 0.2
    assertThat(updated.confidence().value()).isCloseTo(0.2, within(0.01));
    assertThat(updated.property("confidence-calibrated")).hasValue("true");
}
```

- [ ] **Step 7: Run tests to verify they pass**

Run: `mvn test -pl mindmap-intelligence -Dtest=ConfidenceCalibrationPhaseTest`
Expected: 11 tests PASS

- [ ] **Step 8: Commit**

```bash
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConfidenceCalibrationConfig.java mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConfidenceCalibrationPhase.java mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConfidenceCalibrationPhaseTest.java
git commit -m "feat(calibration): ConfidenceCalibrationPhase with 3-signal scoring Refs #1362"
```

---

## Batch 2: Wiring — Factory method and pipeline integration

### Task 2: Factory method, GenerationPipeline wiring, and CDI priority

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/InceptionConsolidationFactory.java`
- Modify: `generation-pipeline/src/main/java/io/casehub/neocortex/generation/GenerationPipeline.java:139-159` (runGestation phase list)
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConfidenceCalibrationPhase.java` (add `@ApplicationScoped`, `@Priority(44)`, CDI constructor)
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConfidenceCalibrationPhaseTest.java` (add factory test)

**Interfaces:**
- Consumes: `ConfidenceCalibrationPhase` (from Task 1), `ConfidenceCalibrationConfig`, `InceptionConsolidationFactory` (existing), `GenerationPipeline.runGestation()` (existing)
- Produces: `InceptionConsolidationFactory.confidenceCalibration()` static factory method, CDI-discoverable `ConfidenceCalibrationPhase` with `@Priority(44)`

- [ ] **Step 1: Write failing test for factory method**

Add to `ConfidenceCalibrationPhaseTest`:

```java
@Test
void factoryCreatesPhase() {
    var phase = InceptionConsolidationFactory.confidenceCalibration(store, memoryStore);
    assertThat(phase).isNotNull();
    assertThat(phase.name()).isEqualTo("confidence-calibration");
}
```

Also add to `InceptionConsolidationFactoryTest`:

```java
@Test
void confidenceCalibrationFactory() {
    var store = new io.casehub.neocortex.mindmap.inmem.InMemoryMindMapStore();
    var memory = new io.casehub.neocortex.memory.inmem.InMemoryMemoryStore();
    var phase = InceptionConsolidationFactory.confidenceCalibration(store, memory);
    assertThat(phase).isNotNull();
    assertThat(phase.name()).isEqualTo("confidence-calibration");
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl mindmap-intelligence -Dtest=ConfidenceCalibrationPhaseTest#factoryCreatesPhase`
Expected: Compilation failure — method not found

- [ ] **Step 3: Add factory method to InceptionConsolidationFactory**

Add to `InceptionConsolidationFactory.java` after the `knowledgeEnrichment` method:

```java
public static ConfidenceCalibrationPhase confidenceCalibration(
        MindMapStore store, CaseMemoryStore memory) {
    return new ConfidenceCalibrationPhase(store, memory,
            new ConfidenceCalibrationConfig(10, 5, 3, 0.4, 0.4, 0.2));
}
```

Add `CaseMemoryStore` import if not present (it already is).

- [ ] **Step 4: Run test to verify it passes**

Run: `mvn test -pl mindmap-intelligence -Dtest=ConfidenceCalibrationPhaseTest#factoryCreatesPhase,InceptionConsolidationFactoryTest#confidenceCalibrationFactory`
Expected: PASS

- [ ] **Step 5: Wire into GenerationPipeline.runGestation()**

In `GenerationPipeline.java:runGestation()`, add after the `enrichment` variable declaration (line ~150):

```java
var calibration = InceptionConsolidationFactory.confidenceCalibration(mindMap, memory);
```

Add `calibration` to the phase list, after `enrichment` and before `goalResolution`:

```java
List<ConsolidationPhase> phases = List.of(
        accessFrequency, surfacing, retokenise,
        experience, subThought, behavioural,
        merge, recurring, schema, contradiction, enrichment, calibration,
        goalResolution, goalAffect, goalPriority);
```

- [ ] **Step 6: Add CDI annotations to ConfidenceCalibrationPhase**

Add to `ConfidenceCalibrationPhase.java`:
- Class-level: `@ApplicationScoped`, `@Priority(44)`
- CDI constructor with `@Inject`:

```java
@Inject
public ConfidenceCalibrationPhase(MindMapStore store, CaseMemoryStore memoryStore,
                                   Instance<ConfidenceCalibrationConfig> config) {
    this.store = store;
    this.memoryStore = memoryStore;
    ConfidenceCalibrationConfig c = config.isResolvable() ? config.get() : null;
    this.config = c != null ? c : new ConfidenceCalibrationConfig(10, 5, 3, 0.4, 0.4, 0.2);
}
```

Keep the existing test-friendly constructor alongside.

- [ ] **Step 7: Run full test suite for affected modules**

Run: `mvn test -pl mindmap-intelligence,generation-pipeline`
Expected: All tests PASS

- [ ] **Step 8: Commit**

```bash
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConfidenceCalibrationPhase.java mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/InceptionConsolidationFactory.java generation-pipeline/src/main/java/io/casehub/neocortex/generation/GenerationPipeline.java mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ConfidenceCalibrationPhaseTest.java mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/InceptionConsolidationFactoryTest.java
git commit -m "feat(calibration): factory method and pipeline wiring Refs #1362"
```

---

## References

- `docs/specs/issue-1362-confidence-calibration-phase/2026-12-13-confidence-calibration-design.md` — design spec
- `mindmap-intelligence/src/main/java/.../consolidation/ConsolidationPhase.java` — interface contract
- `mindmap-intelligence/src/main/java/.../consolidation/KnowledgeEnrichmentPhase.java` — exemplar phase with progress, scoring
- `mindmap-intelligence/src/main/java/.../consolidation/ExperienceConsolidationPhase.java` — memory scan pattern, CDI constructor
- `mindmap-intelligence/src/main/java/.../consolidation/InceptionConsolidationFactory.java` — factory wiring pattern
- `mindmap-intelligence/src/main/java/.../consolidation/EdgeInferencePhase.java:266-272` — `related_entities` parsing pattern
- `generation-pipeline/src/main/java/.../GenerationPipeline.java:139-178` — `runGestation()` phase list
- `cognitive-api/src/main/java/.../Confidence.java` — `Confidence` record with `withValue()`, origin
- `mindmap-api/src/main/java/.../NodeUpdate.java` — `withConfidence()`, `withPropertiesToSet()`
- `memory-api/src/main/java/.../MemoryScanRequest.java` — scan request with pagination
- GitHub #1362 — focal issue
- GitHub #1376 — ProgressScope integration
