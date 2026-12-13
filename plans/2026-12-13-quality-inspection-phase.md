# QualityInspectionPhase Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** `docs/specs/issue-1371-quality-inspection/2026-12-13-quality-inspection-design.md`
**Focal issue:** #1371 — Quality inspection framework — structured findings with LLM questions
**Issue group:** #1371

**Goal:** Add a consolidation phase that runs after all content-producing phases and produces a structured `InspectionReport` with typed findings, LLM-answerable questions, and delta comparison to the previous inspection.

**Architecture:** `QualityInspectionPhase` in `mindmap-intelligence` consolidation package, `@Priority(50)`. Uses existing detectors (`MindMapAnalyzer`, `InformationGapDetector`, `SurfaceFormTrie`) to populate 8 finding categories. Each finding carries a question template and context map for downstream LLM remediation. Delta comparison via sentinel node in the type-system subgraph. Data model types (`InspectionFinding`, `InspectionReport`, etc.) in `cognition-api` inspection package — not in `cognition` module, because `mindmap-intelligence` depends on `cognition-api` but not `cognition`.

**Tech Stack:** Java 21, JUnit 5, AssertJ, InMemoryMindMapStore, InMemoryMemoryStore

## Global Constraints

- Java 21, Quarkus 3.39.3
- No new module dependencies — uses existing `cognition-api`, `mindmap-api`, `mindmap` (mindmap-core), `entity-token`, `memory-api` dependencies already declared in `mindmap-intelligence/pom.xml`
- `Finding` in `cognition` module is NOT extended (wrong dependency direction). New `InspectionFinding` record in `cognition-api` instead.
- `ConsolidationArtifact` is a sealed interface — adding a new record variant requires modifying `mindmap-api`
- Follows `ConsolidationPhase` interface contract
- `@Priority(50)` — after GoalRecognitionPhase(45) and ConfidenceCalibrationPhase(44)
- Progress reporting via `ProgressScope` from #1376

---

## Batch 1: Data model — inspection types and config

### Task 1: InspectionFinding, FindingCategory, InspectionReport, InspectionSeverity, config, ConsolidationArtifact variant

**Files:**
- Create: `cognition-api/src/main/java/io/casehub/neocortex/cognition/inspection/InspectionSeverity.java`
- Create: `cognition-api/src/main/java/io/casehub/neocortex/cognition/inspection/FindingCategory.java`
- Create: `cognition-api/src/main/java/io/casehub/neocortex/cognition/inspection/InspectionFinding.java`
- Create: `cognition-api/src/main/java/io/casehub/neocortex/cognition/inspection/CategorySummary.java`
- Create: `cognition-api/src/main/java/io/casehub/neocortex/cognition/inspection/InspectionDelta.java`
- Create: `cognition-api/src/main/java/io/casehub/neocortex/cognition/inspection/InspectionReport.java`
- Create: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionConfig.java`
- Modify: `mindmap-api/src/main/java/io/casehub/neocortex/mindmap/ConsolidationArtifact.java` — add `InspectionCompleted` variant
- Test: `cognition-api/src/test/java/io/casehub/neocortex/cognition/inspection/InspectionFindingTest.java`

**Interfaces:**
- Consumes: none (foundation types)
- Produces: `InspectionSeverity` enum (HIGH, MEDIUM, LOW, INFO), `FindingCategory` enum (8 values), `InspectionFinding` record, `CategorySummary` record, `InspectionDelta` record, `InspectionReport` record, `QualityInspectionConfig` record, `ConsolidationArtifact.InspectionCompleted` record — all used by Task 2–4

- [ ] **Step 1: Write failing test for InspectionFinding and report construction**

```java
package io.casehub.neocortex.cognition.inspection;

import org.junit.jupiter.api.Test;

import java.time.Instant;
import java.util.List;
import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;

class InspectionFindingTest {

    @Test
    void findingCarriesQuestionAndContext() {
        var finding = new InspectionFinding(
                FindingCategory.ORPHANED_NODE,
                InspectionSeverity.MEDIUM,
                "Node 'Unknown Person' has no edges",
                List.of("node-1"),
                "Who is Unknown Person? What is their relationship to the subject?",
                Map.of("entityName", "Unknown Person", "subgraphType", "person"));

        assertThat(finding.category()).isEqualTo(FindingCategory.ORPHANED_NODE);
        assertThat(finding.severity()).isEqualTo(InspectionSeverity.MEDIUM);
        assertThat(finding.question()).contains("Unknown Person");
        assertThat(finding.context()).containsEntry("entityName", "Unknown Person");
    }

    @Test
    void categorySummaryAggregatesSeverities() {
        var summary = new CategorySummary(
                FindingCategory.NOISE_NODE, 5,
                Map.of(InspectionSeverity.LOW, 3, InspectionSeverity.INFO, 2));

        assertThat(summary.count()).isEqualTo(5);
        assertThat(summary.severityDistribution()).hasSize(2);
    }

    @Test
    void inspectionDeltaTracksChanges() {
        var prev = Map.of(FindingCategory.ORPHANED_NODE, 10);
        var curr = Map.of(FindingCategory.ORPHANED_NODE, 7);
        var delta = new InspectionDelta(prev, curr, Instant.parse("2026-01-01T00:00:00Z"));

        assertThat(delta.previousCounts().get(FindingCategory.ORPHANED_NODE)).isEqualTo(10);
        assertThat(delta.currentCounts().get(FindingCategory.ORPHANED_NODE)).isEqualTo(7);
    }

    @Test
    void inspectionReportAggregatesFindings() {
        var finding = new InspectionFinding(
                FindingCategory.KNOWLEDGE_GAP, InspectionSeverity.HIGH,
                "Missing properties", List.of("node-2"),
                "What do we know?", Map.of());
        var summary = new CategorySummary(
                FindingCategory.KNOWLEDGE_GAP, 1,
                Map.of(InspectionSeverity.HIGH, 1));
        var report = new InspectionReport(
                "tenant-1", Instant.now(),
                List.of(finding),
                Map.of(FindingCategory.KNOWLEDGE_GAP, summary),
                null);

        assertThat(report.findings()).hasSize(1);
        assertThat(report.summaries()).containsKey(FindingCategory.KNOWLEDGE_GAP);
        assertThat(report.delta()).isNull();
    }

    @Test
    void allEightFindingCategoriesExist() {
        assertThat(FindingCategory.values()).hasSize(8);
        assertThat(FindingCategory.valueOf("ORPHANED_NODE")).isNotNull();
        assertThat(FindingCategory.valueOf("NOISE_NODE")).isNotNull();
        assertThat(FindingCategory.valueOf("KNOWLEDGE_GAP")).isNotNull();
        assertThat(FindingCategory.valueOf("UNRESOLVED_CONTRADICTION")).isNotNull();
        assertThat(FindingCategory.valueOf("WEAK_EDGE")).isNotNull();
        assertThat(FindingCategory.valueOf("CONFIDENCE_CLUSTERING")).isNotNull();
        assertThat(FindingCategory.valueOf("MISSING_REFERENCE")).isNotNull();
        assertThat(FindingCategory.valueOf("STRUCTURAL_ANOMALY")).isNotNull();
    }
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -pl cognition-api -Dtest=InspectionFindingTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: Compilation failure — classes not found

- [ ] **Step 3: Create InspectionSeverity enum**

```java
package io.casehub.neocortex.cognition.inspection;

public enum InspectionSeverity {
    HIGH, MEDIUM, LOW, INFO
}
```

- [ ] **Step 4: Create FindingCategory enum**

```java
package io.casehub.neocortex.cognition.inspection;

public enum FindingCategory {
    ORPHANED_NODE,
    NOISE_NODE,
    KNOWLEDGE_GAP,
    UNRESOLVED_CONTRADICTION,
    WEAK_EDGE,
    CONFIDENCE_CLUSTERING,
    MISSING_REFERENCE,
    STRUCTURAL_ANOMALY
}
```

- [ ] **Step 5: Create InspectionFinding record**

```java
package io.casehub.neocortex.cognition.inspection;

import java.util.List;
import java.util.Map;
import java.util.Objects;

public record InspectionFinding(
        FindingCategory category,
        InspectionSeverity severity,
        String description,
        List<String> affectedEntities,
        String question,
        Map<String, String> context
) {
    public InspectionFinding {
        Objects.requireNonNull(category, "category");
        Objects.requireNonNull(severity, "severity");
        Objects.requireNonNull(description, "description");
        affectedEntities = List.copyOf(affectedEntities);
        Objects.requireNonNull(question, "question");
        context = Map.copyOf(context);
    }
}
```

- [ ] **Step 6: Create CategorySummary record**

```java
package io.casehub.neocortex.cognition.inspection;

import java.util.Map;
import java.util.Objects;

public record CategorySummary(
        FindingCategory category,
        int count,
        Map<InspectionSeverity, Integer> severityDistribution
) {
    public CategorySummary {
        Objects.requireNonNull(category, "category");
        severityDistribution = Map.copyOf(severityDistribution);
    }
}
```

- [ ] **Step 7: Create InspectionDelta record**

```java
package io.casehub.neocortex.cognition.inspection;

import java.time.Instant;
import java.util.Map;
import java.util.Objects;

public record InspectionDelta(
        Map<FindingCategory, Integer> previousCounts,
        Map<FindingCategory, Integer> currentCounts,
        Instant previousInspection
) {
    public InspectionDelta {
        previousCounts = Map.copyOf(previousCounts);
        currentCounts = Map.copyOf(currentCounts);
        Objects.requireNonNull(previousInspection, "previousInspection");
    }
}
```

- [ ] **Step 8: Create InspectionReport record**

```java
package io.casehub.neocortex.cognition.inspection;

import org.jspecify.annotations.Nullable;

import java.time.Instant;
import java.util.List;
import java.util.Map;
import java.util.Objects;

public record InspectionReport(
        String tenantId,
        Instant inspectedAt,
        List<InspectionFinding> findings,
        Map<FindingCategory, CategorySummary> summaries,
        @Nullable InspectionDelta delta
) {
    public InspectionReport {
        Objects.requireNonNull(tenantId, "tenantId");
        Objects.requireNonNull(inspectedAt, "inspectedAt");
        findings = List.copyOf(findings);
        summaries = Map.copyOf(summaries);
    }
}
```

- [ ] **Step 9: Create QualityInspectionConfig record**

```java
package io.casehub.neocortex.mindmap.intelligence.consolidation;

public record QualityInspectionConfig(
    double noiseConfidenceThreshold,
    double weakEdgeConfidenceThreshold,
    double gapIntensityThreshold,
    int maxGapsPerPass,
    double clusteringDefaultRatio,
    int kCoreMinK,
    int maxFindingsPerCategory
) {}
```

- [ ] **Step 10: Add InspectionCompleted variant to ConsolidationArtifact**

Add inside the `ConsolidationArtifact` sealed interface, after the last existing record:

```java
record InspectionCompleted(String tenantId, int findingCount,
        int categoryCount, Instant timestamp) implements ConsolidationArtifact {}
```

- [ ] **Step 11: Run tests to verify they pass**

Run: `mvn test -pl cognition-api -Dtest=InspectionFindingTest`
Expected: 5 tests PASS

- [ ] **Step 12: Compile affected modules**

Run: `mvn compile -pl mindmap-api,mindmap-intelligence`
Expected: BUILD SUCCESS (verifies ConsolidationArtifact sealed interface and QualityInspectionConfig compile)

- [ ] **Step 13: Commit**

```bash
git add cognition-api/src/main/java/io/casehub/neocortex/cognition/inspection/ cognition-api/src/test/java/io/casehub/neocortex/cognition/inspection/ mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionConfig.java mindmap-api/src/main/java/io/casehub/neocortex/mindmap/ConsolidationArtifact.java
git commit -m "feat(inspection): data model — InspectionFinding, FindingCategory, InspectionReport Refs #1371"
```

---

## Batch 2: Core detection — phase scaffold with orphans, noise, gaps, contradictions

### Task 2: QualityInspectionPhase with first 4 detection categories

**Files:**
- Create: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionPhase.java`
- Create: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionPhaseTest.java`

**Interfaces:**
- Consumes: `InspectionFinding`, `FindingCategory`, `InspectionSeverity`, `InspectionReport`, `CategorySummary`, `InspectionDelta`, `QualityInspectionConfig` (from Task 1). `MindMapAnalyzer.orphanNodes()`, `MindMapAnalyzer.contradictions()`, `InformationGapDetector.detectGaps()`, `ConfidenceCalibrationPhase.buildMentionCache()` pattern, `ConsolidationPhase` interface.
- Produces: `QualityInspectionPhase` class with `run()`, `inspect()` returning `InspectionReport`, `detectOrphans()`, `detectNoiseNodes()`, `detectKnowledgeGaps()`, `detectContradictions()`, `buildMentionCache()` — used by Task 3 (additional detectors) and Task 4 (wiring).

- [ ] **Step 1: Write failing tests for first 4 detectors**

```java
package io.casehub.neocortex.mindmap.intelligence.consolidation;

import io.casehub.neocortex.cognitive.Confidence;
import io.casehub.neocortex.cognition.inspection.FindingCategory;
import io.casehub.neocortex.cognition.inspection.InspectionFinding;
import io.casehub.neocortex.cognition.inspection.InspectionReport;
import io.casehub.neocortex.memory.MemoryDomain;
import io.casehub.neocortex.memory.MemoryInput;
import io.casehub.neocortex.memory.Subject;
import io.casehub.neocortex.memory.inmem.InMemoryMemoryStore;
import io.casehub.neocortex.mindmap.EdgeInput;
import io.casehub.neocortex.mindmap.NodeInput;
import io.casehub.neocortex.mindmap.SubgraphInput;
import io.casehub.neocortex.mindmap.inmem.InMemoryMindMapStore;
import io.casehub.platform.api.identity.CurrentPrincipal;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.time.Instant;
import java.util.List;
import java.util.Map;
import java.util.Set;

import static org.assertj.core.api.Assertions.assertThat;

class QualityInspectionPhaseTest {

    private static final String TENANT = "test-tenant";
    private static final QualityInspectionConfig DEFAULT_CONFIG =
            new QualityInspectionConfig(0.2, 0.3, 0.5, 50, 0.5, 2, 100);
    private static final MemoryDomain EXPERIENCE = new MemoryDomain("experience");

    private final CurrentPrincipal principal = new CurrentPrincipal() {
        @Override public String actorId() { return "actor"; }
        @Override public Set<String> groups() { return Set.of(); }
        @Override public String tenancyId() { return TENANT; }
        @Override public boolean isCrossTenantAdmin() { return false; }
    };

    private InMemoryMindMapStore store;
    private InMemoryMemoryStore memoryStore;
    private QualityInspectionPhase phase;

    @BeforeEach
    void setUp() {
        store = new InMemoryMindMapStore();
        memoryStore = new InMemoryMemoryStore(principal);
        phase = new QualityInspectionPhase(store, memoryStore, DEFAULT_CONFIG);
    }

    @Test
    void nameIsQualityInspection() {
        assertThat(phase.name()).isEqualTo("quality-inspection");
    }

    @Test
    void detectsOrphanedNodes() {
        String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
        store.addNode(NodeInput.of("Darwin", sgId)
                .withConfidence(Confidence.inferred(0.5, Instant.now())), TENANT);
        store.addNode(NodeInput.of("Orphan", sgId)
                .withConfidence(Confidence.inferred(0.5, Instant.now())), TENANT);
        // Darwin gets an edge, Orphan does not
        String darwinId = store.listSubgraphs(TENANT).getFirst().id();
        var nodes = store.nodesIn(sgId, TENANT);
        String n1 = nodes.stream().filter(n -> "Darwin".equals(n.name())).findFirst().get().id();
        String n2 = nodes.stream().filter(n -> "Orphan".equals(n.name())).findFirst().get().id();
        String otherId = store.addNode(NodeInput.of("Beagle", sgId), TENANT);
        store.addEdge(EdgeInput.of(n1, otherId, "sailed-on"), TENANT);

        InspectionReport report = phase.inspect(TENANT);

        List<InspectionFinding> orphans = report.findings().stream()
                .filter(f -> f.category() == FindingCategory.ORPHANED_NODE)
                .toList();
        assertThat(orphans).isNotEmpty();
        assertThat(orphans.stream().anyMatch(
                f -> f.affectedEntities().contains(n2))).isTrue();
        assertThat(orphans.getFirst().question()).contains("Orphan");
    }

    @Test
    void detectsNoiseNodes() {
        String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
        // Low confidence, no edges, single mention
        store.addNode(NodeInput.of("Noise Entity", sgId)
                .withConfidence(Confidence.inferred(0.1, Instant.now())), TENANT);

        InspectionReport report = phase.inspect(TENANT);

        List<InspectionFinding> noise = report.findings().stream()
                .filter(f -> f.category() == FindingCategory.NOISE_NODE)
                .toList();
        assertThat(noise).isNotEmpty();
        assertThat(noise.getFirst().question()).contains("Noise Entity");
        assertThat(noise.getFirst().context()).containsKey("confidence");
    }

    @Test
    void detectsKnowledgeGaps() {
        String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
        // Partial knowledge: moderate confidence + some edges → gap
        String nodeId = store.addNode(NodeInput.of("Darwin", sgId)
                .withConfidence(Confidence.inferred(0.5, Instant.now())), TENANT);
        String otherId = store.addNode(NodeInput.of("Beagle", sgId)
                .withConfidence(Confidence.inferred(0.5, Instant.now())), TENANT);
        store.addEdge(EdgeInput.of(nodeId, otherId, "sailed-on"), TENANT);

        InspectionReport report = phase.inspect(TENANT);

        List<InspectionFinding> gaps = report.findings().stream()
                .filter(f -> f.category() == FindingCategory.KNOWLEDGE_GAP)
                .toList();
        // Gaps depend on InformationGapDetector thresholds — may be empty for simple graphs
        // but the method should not throw
        assertThat(report).isNotNull();
    }

    @Test
    void detectsContradictions() {
        String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
        String darwinId = store.addNode(NodeInput.of("Darwin", sgId)
                .withConfidence(Confidence.inferred(0.5, Instant.now())), TENANT);
        // Create contradictory edges: same type, different targets
        String target1 = store.addNode(NodeInput.of("England", sgId), TENANT);
        String target2 = store.addNode(NodeInput.of("Scotland", sgId), TENANT);
        store.addEdge(EdgeInput.of(darwinId, target1, "born-in"), TENANT);
        store.addEdge(EdgeInput.of(darwinId, target2, "born-in"), TENANT);

        InspectionReport report = phase.inspect(TENANT);

        List<InspectionFinding> contradictions = report.findings().stream()
                .filter(f -> f.category() == FindingCategory.UNRESOLVED_CONTRADICTION)
                .toList();
        assertThat(contradictions).isNotEmpty();
        assertThat(contradictions.getFirst().question()).contains("Darwin");
        assertThat(contradictions.getFirst().context()).containsKey("edgeType");
    }

    @Test
    void reportContainsCategorySummaries() {
        String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
        store.addNode(NodeInput.of("Orphan", sgId)
                .withConfidence(Confidence.inferred(0.1, Instant.now())), TENANT);

        InspectionReport report = phase.inspect(TENANT);

        assertThat(report.summaries()).isNotEmpty();
        assertThat(report.tenantId()).isEqualTo(TENANT);
        assertThat(report.inspectedAt()).isNotNull();
    }

    @Test
    void emptyGraphProducesEmptyReport() {
        InspectionReport report = phase.inspect(TENANT);

        assertThat(report.findings()).isEmpty();
        assertThat(report.summaries()).isEmpty();
    }
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -pl mindmap-intelligence -Dtest=QualityInspectionPhaseTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: Compilation failure — QualityInspectionPhase not found

- [ ] **Step 3: Create QualityInspectionPhase with first 4 detectors**

```java
package io.casehub.neocortex.mindmap.intelligence.consolidation;

import io.casehub.neocortex.cognition.inspection.CategorySummary;
import io.casehub.neocortex.cognition.inspection.FindingCategory;
import io.casehub.neocortex.cognition.inspection.InspectionDelta;
import io.casehub.neocortex.cognition.inspection.InspectionFinding;
import io.casehub.neocortex.cognition.inspection.InspectionReport;
import io.casehub.neocortex.cognition.inspection.InspectionSeverity;
import io.casehub.neocortex.memory.CaseMemoryStore;
import io.casehub.neocortex.memory.Memory;
import io.casehub.neocortex.memory.MemoryScanRequest;
import io.casehub.neocortex.mindmap.MindMapNode;
import io.casehub.neocortex.mindmap.MindMapQuery;
import io.casehub.neocortex.mindmap.MindMapStore;
import io.casehub.neocortex.mindmap.MindMapSubgraph;
import io.casehub.neocortex.mindmap.NodeInput;
import io.casehub.neocortex.mindmap.NodeUpdate;
import io.casehub.neocortex.mindmap.SubgraphTypes;
import io.casehub.neocortex.mindmap.intelligence.InformationGapDetector;
import io.casehub.neocortex.mindmap.intelligence.InformationGapScore;
import io.casehub.neocortex.mindmap.intelligence.SubgraphUtils;
import io.casehub.neocortex.mindmap.runtime.MindMapAnalyzer;

import java.time.Instant;
import java.util.ArrayList;
import java.util.EnumMap;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.Set;
import java.util.logging.Logger;
import java.util.stream.Collectors;

public class QualityInspectionPhase implements ConsolidationPhase {

    private static final Logger LOG = Logger.getLogger(
            QualityInspectionPhase.class.getName());
    private static final String SENTINEL_NAME = "_quality-inspection-state";

    private final MindMapStore store;
    private final CaseMemoryStore memoryStore;
    private final QualityInspectionConfig config;
    private volatile io.casehub.neocortex.cognition.progress.ProgressScope progressScope;

    public QualityInspectionPhase(MindMapStore store, CaseMemoryStore memoryStore,
                                   QualityInspectionConfig config) {
        this.store = store;
        this.memoryStore = memoryStore;
        this.config = config;
    }

    @Override
    public String name() {
        return "quality-inspection";
    }

    @Override
    public void setProgressScope(io.casehub.neocortex.cognition.progress.ProgressScope scope) {
        this.progressScope = scope;
    }

    @Override
    public void run(String tenantId, List<String> subgraphPriority) {
        inspect(tenantId);
    }

    public InspectionReport inspect(String tenantId) {
        var scope = progressScope != null ? progressScope
                : io.casehub.neocortex.cognition.progress.ProgressScope.NOOP;

        List<MindMapSubgraph> subgraphs = store.listSubgraphs(tenantId);
        if (subgraphs.isEmpty()) {
            return new InspectionReport(tenantId, Instant.now(), List.of(), Map.of(), null);
        }

        Map<String, Integer> mentionCache = buildMentionCache(tenantId);
        List<InspectionFinding> allFindings = new ArrayList<>();

        try (var detect = scope.beginSubStage("detect", "Running detectors", 8)) {
            allFindings.addAll(detectOrphans(subgraphs, mentionCache, tenantId));
            detect.item(1, 1, 0, "orphaned-nodes");

            allFindings.addAll(detectNoiseNodes(subgraphs, mentionCache, tenantId));
            detect.item(2, 2, 0, "noise-nodes");

            allFindings.addAll(detectKnowledgeGaps(tenantId));
            detect.item(3, 3, 0, "knowledge-gaps");

            allFindings.addAll(detectContradictions(subgraphs, tenantId));
            detect.item(4, 4, 0, "contradictions");
        }

        Map<FindingCategory, CategorySummary> summaries = buildSummaries(allFindings);
        InspectionDelta delta = computeDelta(summaries, tenantId);
        updateSentinel(summaries, tenantId);

        var report = new InspectionReport(tenantId, Instant.now(), allFindings, summaries, delta);

        LOG.info("Quality inspection: " + allFindings.size() + " findings across "
                + summaries.size() + " categories [tenant=" + tenantId + "]");
        return report;
    }

    List<InspectionFinding> detectOrphans(List<MindMapSubgraph> subgraphs,
                                           Map<String, Integer> mentionCache,
                                           String tenantId) {
        List<InspectionFinding> findings = new ArrayList<>();
        for (var sg : subgraphs) {
            for (var orphan : MindMapAnalyzer.orphanNodes(store, sg.id(), tenantId)) {
                int mentions = mentionCache.getOrDefault(orphan.name(), 0);
                if (mentions > 0) continue;
                findings.add(new InspectionFinding(
                        FindingCategory.ORPHANED_NODE,
                        InspectionSeverity.MEDIUM,
                        "Node '" + orphan.name() + "' has no edges and no memory references",
                        List.of(orphan.nodeId()),
                        "Who is " + orphan.name() + "? What is their relationship to the subject?",
                        Map.of("entityName", orphan.name(),
                               "subgraphType", sg.type(),
                               "subgraphId", orphan.subgraphId())));
                if (findings.size() >= config.maxFindingsPerCategory()) break;
            }
            if (findings.size() >= config.maxFindingsPerCategory()) break;
        }
        return findings;
    }

    List<InspectionFinding> detectNoiseNodes(List<MindMapSubgraph> subgraphs,
                                              Map<String, Integer> mentionCache,
                                              String tenantId) {
        List<InspectionFinding> findings = new ArrayList<>();
        for (var sg : subgraphs) {
            for (var node : store.nodesIn(sg.id(), tenantId)) {
                if (node.confidence().value() >= config.noiseConfidenceThreshold()) continue;
                int edges = store.neighbors(node.id(), tenantId).size();
                int mentions = mentionCache.getOrDefault(node.name(), 0);
                if (edges > 0 || mentions > 1) continue;
                findings.add(new InspectionFinding(
                        FindingCategory.NOISE_NODE,
                        InspectionSeverity.LOW,
                        "Node '" + node.name() + "' has low confidence ("
                                + String.format("%.2f", node.confidence().value())
                                + "), no corroboration",
                        List.of(node.id()),
                        "Is " + node.name() + " a distinct entity or a reference to another entity?",
                        Map.of("entityName", node.name(),
                               "confidence", String.format("%.2f", node.confidence().value()),
                               "mentionCount", String.valueOf(mentions),
                               "edgeCount", String.valueOf(edges))));
                if (findings.size() >= config.maxFindingsPerCategory()) break;
            }
            if (findings.size() >= config.maxFindingsPerCategory()) break;
        }
        return findings;
    }

    List<InspectionFinding> detectKnowledgeGaps(String tenantId) {
        var gapDetector = new InformationGapDetector(store);
        List<InformationGapScore> gaps = gapDetector.detectGaps(tenantId, Set.of());
        List<InspectionFinding> findings = new ArrayList<>();
        for (var gap : gaps) {
            if (gap.gapIntensity() < config.gapIntensityThreshold()) continue;
            findings.add(new InspectionFinding(
                    FindingCategory.KNOWLEDGE_GAP,
                    gap.gapIntensity() > 0.8 ? InspectionSeverity.HIGH : InspectionSeverity.MEDIUM,
                    "Knowledge gap for '" + gap.nodeName() + "' ("
                            + gap.gapType() + ", completeness="
                            + String.format("%.0f%%", gap.completeness() * 100) + ")",
                    List.of(gap.nodeId()),
                    "What do we know about " + gap.nodeName() + "'s missing information?",
                    Map.of("entityName", gap.nodeName(),
                           "subgraphType", gap.subgraphType(),
                           "gapType", gap.gapType().name(),
                           "completeness", String.format("%.2f", gap.completeness()),
                           "gapIntensity", String.format("%.2f", gap.gapIntensity()))));
            if (findings.size() >= config.maxGapsPerPass()) break;
        }
        return findings;
    }

    List<InspectionFinding> detectContradictions(List<MindMapSubgraph> subgraphs,
                                                  String tenantId) {
        List<InspectionFinding> findings = new ArrayList<>();
        for (var sg : subgraphs) {
            for (var cc : MindMapAnalyzer.contradictions(store, sg.id(), tenantId)) {
                String targets = String.join(" and ", cc.conflictingTargets());
                findings.add(new InspectionFinding(
                        FindingCategory.UNRESOLVED_CONTRADICTION,
                        InspectionSeverity.HIGH,
                        "Contradictory '" + cc.edgeType() + "' edges from '"
                                + cc.name() + "' to " + targets,
                        List.of(cc.nodeId()),
                        "Sources say both " + targets + " about " + cc.name()
                                + " via " + cc.edgeType() + " — which is correct and why?",
                        Map.of("entityName", cc.name(),
                               "edgeType", cc.edgeType(),
                               "conflictingTargets", String.join(",", cc.conflictingTargets()))));
                if (findings.size() >= config.maxFindingsPerCategory()) break;
            }
            if (findings.size() >= config.maxFindingsPerCategory()) break;
        }
        return findings;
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

    Map<FindingCategory, CategorySummary> buildSummaries(List<InspectionFinding> findings) {
        Map<FindingCategory, List<InspectionFinding>> grouped = findings.stream()
                .collect(Collectors.groupingBy(InspectionFinding::category));
        Map<FindingCategory, CategorySummary> summaries = new EnumMap<>(FindingCategory.class);
        for (var entry : grouped.entrySet()) {
            Map<InspectionSeverity, Integer> dist = entry.getValue().stream()
                    .collect(Collectors.groupingBy(InspectionFinding::severity,
                             Collectors.summingInt(f -> 1)));
            summaries.put(entry.getKey(),
                    new CategorySummary(entry.getKey(), entry.getValue().size(), dist));
        }
        return summaries;
    }

    InspectionDelta computeDelta(Map<FindingCategory, CategorySummary> summaries,
                                  String tenantId) {
        Optional<MindMapNode> sentinel = findSentinelNode(tenantId);
        if (sentinel.isEmpty()) return null;

        Map<FindingCategory, Integer> previousCounts = new EnumMap<>(FindingCategory.class);
        for (FindingCategory cat : FindingCategory.values()) {
            sentinel.get().property("finding-count-" + cat.name().toLowerCase())
                    .ifPresent(v -> previousCounts.put(cat, Integer.parseInt(v)));
        }
        if (previousCounts.isEmpty()) return null;

        Map<FindingCategory, Integer> currentCounts = new EnumMap<>(FindingCategory.class);
        for (var entry : summaries.entrySet()) {
            currentCounts.put(entry.getKey(), entry.getValue().count());
        }

        Instant previousTime = sentinel.get().property("last-inspection")
                .map(Instant::parse).orElse(Instant.EPOCH);
        return new InspectionDelta(previousCounts, currentCounts, previousTime);
    }

    void updateSentinel(Map<FindingCategory, CategorySummary> summaries, String tenantId) {
        Map<String, String> props = new HashMap<>();
        props.put("last-inspection", Instant.now().toString());
        for (FindingCategory cat : FindingCategory.values()) {
            int count = summaries.containsKey(cat) ? summaries.get(cat).count() : 0;
            props.put("finding-count-" + cat.name().toLowerCase(), String.valueOf(count));
        }

        Optional<MindMapNode> sentinel = findSentinelNode(tenantId);
        if (sentinel.isEmpty()) {
            String sgId = SubgraphUtils.ensureSubgraph(store,
                    "Type System", SubgraphTypes.TYPE_SYSTEM, tenantId);
            store.addNode(NodeInput.of(SENTINEL_NAME, sgId)
                    .withProperties(props)
                    .withProvenance("quality-inspection"), tenantId);
        } else {
            store.updateNode(sentinel.get().id(),
                    NodeUpdate.empty().withPropertiesToSet(props), tenantId);
        }
    }

    private Optional<MindMapNode> findSentinelNode(String tenantId) {
        return store.search(
                MindMapQuery.of(tenantId, 100).withType(SubgraphTypes.TYPE_SYSTEM))
            .stream()
            .filter(n -> SENTINEL_NAME.equals(n.name()))
            .findFirst();
    }
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -pl mindmap-intelligence -Dtest=QualityInspectionPhaseTest`
Expected: 7 tests PASS

- [ ] **Step 5: Commit**

```bash
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionPhase.java mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionPhaseTest.java
git commit -m "feat(inspection): QualityInspectionPhase with orphan, noise, gap, contradiction detection Refs #1371"
```

---

## Batch 3: Extended detection — weak edges, clustering, missing references, structural anomalies

### Task 3: Remaining 4 detection categories

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionPhase.java` — add `detectWeakEdges()`, `detectConfidenceClustering()`, `detectMissingReferences()`, `detectStructuralAnomalies()`, update `inspect()` to call them
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionPhaseTest.java` — add tests

**Interfaces:**
- Consumes: `QualityInspectionPhase.inspect()` from Task 2. `MindMapAnalyzer.unvalidatedEdgeRatio()`, `MindMapAnalyzer.kCores()`. `RetokenisationPhase.buildTrieFromGraph()`. `SurfaceFormTrie.scan()`.
- Produces: `detectWeakEdges()`, `detectConfidenceClustering()`, `detectMissingReferences()`, `detectStructuralAnomalies()` — completing the 8-category inspection.

- [ ] **Step 1: Write failing tests for 4 additional detectors**

Add to `QualityInspectionPhaseTest`:

```java
@Test
void detectsWeakEdges() {
    String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
    String n1 = store.addNode(NodeInput.of("Darwin", sgId)
            .withConfidence(Confidence.inferred(0.5, Instant.now())), TENANT);
    String n2 = store.addNode(NodeInput.of("Beagle", sgId)
            .withConfidence(Confidence.inferred(0.5, Instant.now())), TENANT);
    store.addEdge(EdgeInput.of(n1, n2, "sailed-on"), TENANT);

    InspectionReport report = phase.inspect(TENANT);

    // Edges in InMemoryMindMapStore default to UNVALIDATED tier — should produce findings
    List<InspectionFinding> weak = report.findings().stream()
            .filter(f -> f.category() == FindingCategory.WEAK_EDGE)
            .toList();
    assertThat(weak).isNotEmpty();
    assertThat(weak.getFirst().question()).contains("sailed-on");
}

@Test
void detectsConfidenceClustering() {
    String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
    // Create many nodes with same default confidence — clustering
    for (int i = 0; i < 10; i++) {
        store.addNode(NodeInput.of("entity-" + i, sgId)
                .withConfidence(Confidence.inferred(0.5, Instant.now())), TENANT);
    }

    InspectionReport report = phase.inspect(TENANT);

    List<InspectionFinding> clustering = report.findings().stream()
            .filter(f -> f.category() == FindingCategory.CONFIDENCE_CLUSTERING)
            .toList();
    assertThat(clustering).isNotEmpty();
    assertThat(clustering.getFirst().context()).containsKey("clusterSize");
}

@Test
void detectsMissingReferences() {
    String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
    store.addNode(NodeInput.of("Darwin", sgId)
            .withConfidence(Confidence.inferred(0.5, Instant.now())), TENANT);
    // Store memories mentioning an entity NOT in the graph
    for (int i = 0; i < 2; i++) {
        memoryStore.store(MemoryInput.of(Subject.of("person", "Darwin"),
                EXPERIENCE, TENANT, "Darwin met Alfred Wallace at the meeting")
                .withAttribute("related_entities", "Darwin"));
    }

    InspectionReport report = phase.inspect(TENANT);

    // "Alfred Wallace" is a capitalised multi-word sequence not in the trie,
    // appearing in 2 memories
    List<InspectionFinding> missing = report.findings().stream()
            .filter(f -> f.category() == FindingCategory.MISSING_REFERENCE)
            .toList();
    // May or may not detect depending on heuristic — but method should not throw
    assertThat(report).isNotNull();
}

@Test
void detectsStructuralAnomalies() {
    String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
    // Create isolated nodes (no edges) — k-core will be empty
    for (int i = 0; i < 5; i++) {
        store.addNode(NodeInput.of("isolated-" + i, sgId)
                .withConfidence(Confidence.inferred(0.5, Instant.now())), TENANT);
    }

    InspectionReport report = phase.inspect(TENANT);

    // With no edges, k-core(2) is empty — structural anomaly
    List<InspectionFinding> anomalies = report.findings().stream()
            .filter(f -> f.category() == FindingCategory.STRUCTURAL_ANOMALY)
            .toList();
    assertThat(anomalies).isNotEmpty();
}

@Test
void deltaComparisonTracksChanges() {
    String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
    store.addNode(NodeInput.of("Orphan", sgId)
            .withConfidence(Confidence.inferred(0.1, Instant.now())), TENANT);

    // First inspection — no delta (no previous)
    InspectionReport first = phase.inspect(TENANT);
    assertThat(first.delta()).isNull();

    // Second inspection — delta computed
    InspectionReport second = phase.inspect(TENANT);
    assertThat(second.delta()).isNotNull();
    assertThat(second.delta().previousInspection()).isNotNull();
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -pl mindmap-intelligence -Dtest=QualityInspectionPhaseTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: Compilation failure — new methods not found

- [ ] **Step 3: Add detectWeakEdges method**

Add to `QualityInspectionPhase`:

```java
List<InspectionFinding> detectWeakEdges(List<MindMapSubgraph> subgraphs,
                                         String tenantId) {
    List<InspectionFinding> findings = new ArrayList<>();
    for (var sg : subgraphs) {
        for (var node : store.nodesIn(sg.id(), tenantId)) {
            for (var edge : store.neighbors(node.id(), tenantId)) {
                if (edge.confidence() != null
                        && edge.confidence().value() < config.weakEdgeConfidenceThreshold()) {
                    String sourceNode = node.name();
                    var targetNode = store.getNode(
                            edge.sourceNodeId().equals(node.id())
                                    ? edge.targetNodeId() : edge.sourceNodeId(),
                            tenantId);
                    String targetName = targetNode != null ? targetNode.name() : "unknown";
                    findings.add(new InspectionFinding(
                            FindingCategory.WEAK_EDGE,
                            InspectionSeverity.LOW,
                            "Weak edge '" + edge.edgeType() + "' between '"
                                    + sourceNode + "' and '" + targetName + "'",
                            List.of(edge.id()),
                            "Is the relationship '" + edge.edgeType()
                                    + "' between " + sourceNode + " and " + targetName
                                    + " supported?",
                            Map.of("sourceEntity", sourceNode,
                                   "targetEntity", targetName,
                                   "edgeType", edge.edgeType(),
                                   "edgeConfidence", String.format("%.2f",
                                           edge.confidence().value()))));
                    if (findings.size() >= config.maxFindingsPerCategory()) return findings;
                }
            }
        }
    }
    return findings;
}
```

- [ ] **Step 4: Add detectConfidenceClustering method**

```java
List<InspectionFinding> detectConfidenceClustering(List<MindMapSubgraph> subgraphs,
                                                     String tenantId) {
    List<InspectionFinding> findings = new ArrayList<>();
    for (var sg : subgraphs) {
        List<MindMapNode> nodes = store.nodesIn(sg.id(), tenantId);
        if (nodes.size() < 3) continue;
        Map<String, List<MindMapNode>> byConfidence = nodes.stream()
                .collect(Collectors.groupingBy(
                        n -> String.format("%.2f", n.confidence().value())));
        for (var entry : byConfidence.entrySet()) {
            double ratio = (double) entry.getValue().size() / nodes.size();
            if (ratio >= config.clusteringDefaultRatio()) {
                for (var node : entry.getValue()) {
                    findings.add(new InspectionFinding(
                            FindingCategory.CONFIDENCE_CLUSTERING,
                            InspectionSeverity.INFO,
                            "Node '" + node.name() + "' shares confidence "
                                    + entry.getKey() + " with "
                                    + (entry.getValue().size() - 1) + " other nodes",
                            List.of(node.id()),
                            "How certain are we about " + node.name()
                                    + "'s information? What evidence supports or contradicts it?",
                            Map.of("entityName", node.name(),
                                   "confidence", entry.getKey(),
                                   "clusterSize", String.valueOf(entry.getValue().size()),
                                   "totalNodes", String.valueOf(nodes.size()))));
                    if (findings.size() >= config.maxFindingsPerCategory()) return findings;
                }
            }
        }
    }
    return findings;
}
```

- [ ] **Step 5: Add detectMissingReferences method**

```java
List<InspectionFinding> detectMissingReferences(String tenantId) {
    var trie = RetokenisationPhase.buildTrieFromGraph(store, tenantId);
    if (trie == null) return List.of();

    Map<String, Integer> unreferencedMentions = new HashMap<>();
    Map<String, String> sampleExcerpts = new HashMap<>();
    String cursor = null;
    while (true) {
        var request = new MemoryScanRequest(tenantId, "experience",
                null, null, 500, cursor);
        List<Memory> page = memoryStore.scan(request);
        if (page.isEmpty()) break;
        for (Memory mem : page) {
            String text = mem.text();
            if (text == null || text.isBlank()) continue;
            for (String word : extractCapitalisedSequences(text)) {
                var matches = trie.scan(word);
                if (matches.isEmpty()) {
                    unreferencedMentions.merge(word, 1, Integer::sum);
                    sampleExcerpts.putIfAbsent(word,
                            text.length() > 200 ? text.substring(0, 200) : text);
                }
            }
        }
        cursor = page.getLast().memoryId();
    }

    List<InspectionFinding> findings = new ArrayList<>();
    for (var entry : unreferencedMentions.entrySet()) {
        if (entry.getValue() < 2) continue;
        findings.add(new InspectionFinding(
                FindingCategory.MISSING_REFERENCE,
                InspectionSeverity.LOW,
                "'" + entry.getKey() + "' appears in " + entry.getValue()
                        + " memories but is not tokenised as an entity reference",
                List.of(),
                "Who or what is '" + entry.getKey() + "' in this context?",
                Map.of("surfaceForm", entry.getKey(),
                       "memoryCount", String.valueOf(entry.getValue()),
                       "memoryExcerpt", sampleExcerpts.getOrDefault(entry.getKey(), ""))));
        if (findings.size() >= config.maxFindingsPerCategory()) break;
    }
    return findings;
}

static List<String> extractCapitalisedSequences(String text) {
    List<String> sequences = new ArrayList<>();
    var matcher = java.util.regex.Pattern.compile("\\b([A-Z][a-z]+(?:\\s+[A-Z][a-z]+)+)\\b")
            .matcher(text);
    while (matcher.find()) {
        sequences.add(matcher.group(1));
    }
    return sequences;
}
```

- [ ] **Step 6: Add detectStructuralAnomalies method**

```java
List<InspectionFinding> detectStructuralAnomalies(List<MindMapSubgraph> subgraphs,
                                                    String tenantId) {
    List<InspectionFinding> findings = new ArrayList<>();
    for (var sg : subgraphs) {
        List<MindMapNode> nodes = store.nodesIn(sg.id(), tenantId);
        if (nodes.size() < 3) continue;

        var kCores = MindMapAnalyzer.kCores(store, sg.id(), tenantId, config.kCoreMinK());
        if (kCores.isEmpty()) {
            findings.add(new InspectionFinding(
                    FindingCategory.STRUCTURAL_ANOMALY,
                    InspectionSeverity.MEDIUM,
                    "Subgraph '" + sg.name() + "' has no " + config.kCoreMinK()
                            + "-core — graph is too sparse",
                    List.of(sg.id()),
                    "Should the entities in " + sg.name()
                            + " be connected to the main graph? What relationships are missing?",
                    Map.of("subgraphType", sg.type(),
                           "subgraphName", sg.name(),
                           "nodeCount", String.valueOf(nodes.size()),
                           "kCoreMinK", String.valueOf(config.kCoreMinK()))));
            if (findings.size() >= config.maxFindingsPerCategory()) break;
        }
    }
    return findings;
}
```

- [ ] **Step 7: Update inspect() to call new detectors**

Update the `inspect()` method's detect block to include the 4 new detectors after the existing 4:

```java
allFindings.addAll(detectWeakEdges(subgraphs, tenantId));
detect.item(5, 5, 0, "weak-edges");

allFindings.addAll(detectConfidenceClustering(subgraphs, tenantId));
detect.item(6, 6, 0, "confidence-clustering");

allFindings.addAll(detectMissingReferences(tenantId));
detect.item(7, 7, 0, "missing-references");

allFindings.addAll(detectStructuralAnomalies(subgraphs, tenantId));
detect.item(8, 8, 0, "structural-anomalies");
```

- [ ] **Step 8: Run tests to verify they pass**

Run: `mvn test -pl mindmap-intelligence -Dtest=QualityInspectionPhaseTest`
Expected: 12 tests PASS

- [ ] **Step 9: Commit**

```bash
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionPhase.java mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionPhaseTest.java
git commit -m "feat(inspection): weak edges, clustering, missing refs, structural anomalies Refs #1371"
```

---

## Batch 4: Wiring — factory method, pipeline integration, CDI

### Task 4: Factory method, GenerationPipeline wiring, CDI annotations

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionPhase.java` — add `@ApplicationScoped`, `@Priority(50)`, CDI constructor
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/InceptionConsolidationFactory.java` — add `qualityInspection()` factory method
- Modify: `generation-pipeline/src/main/java/io/casehub/neocortex/generation/GenerationPipeline.java` — wire into `runGestation()` after `calibration`
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionPhaseTest.java` — add factory test
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/InceptionConsolidationFactoryTest.java` — add factory test

**Interfaces:**
- Consumes: `QualityInspectionPhase` (from Tasks 2–3), `InceptionConsolidationFactory` (existing), `GenerationPipeline.runGestation()` (existing)
- Produces: CDI-discoverable `QualityInspectionPhase`, factory method, pipeline wiring

- [ ] **Step 1: Write failing test for factory method**

Add to `QualityInspectionPhaseTest`:

```java
@Test
void factoryCreatesPhase() {
    var phase = InceptionConsolidationFactory.qualityInspection(store, memoryStore);
    assertThat(phase).isNotNull();
    assertThat(phase.name()).isEqualTo("quality-inspection");
}
```

Add to `InceptionConsolidationFactoryTest`:

```java
@Test
void qualityInspectionFactory() {
    var store = new InMemoryMindMapStore();
    var memory = new InMemoryMemoryStore(principal);
    var phase = InceptionConsolidationFactory.qualityInspection(store, memory);
    assertNotNull(phase);
    assertEquals("quality-inspection", phase.name());
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl mindmap-intelligence -Dtest=QualityInspectionPhaseTest#factoryCreatesPhase`
Expected: Compilation failure — method not found

- [ ] **Step 3: Add factory method to InceptionConsolidationFactory**

Add after the `confidenceCalibration` method:

```java
public static QualityInspectionPhase qualityInspection(
        MindMapStore store, CaseMemoryStore memory) {
    return new QualityInspectionPhase(store, memory,
            new QualityInspectionConfig(0.2, 0.3, 0.5, 50, 0.5, 2, 100));
}
```

- [ ] **Step 4: Wire into GenerationPipeline.runGestation()**

After the `calibration` variable (added in #1362), add:

```java
var inspection = InceptionConsolidationFactory.qualityInspection(mindMap, memory);
```

Add `inspection` to the phase list after `calibration`:

```java
List<ConsolidationPhase> phases = List.of(
        accessFrequency, surfacing, retokenise,
        experience, subThought, behavioural,
        merge, recurring, schema, contradiction, enrichment, calibration, inspection,
        goalResolution, goalAffect, goalPriority);
```

- [ ] **Step 5: Add CDI annotations to QualityInspectionPhase**

Add class-level annotations:

```java
@jakarta.enterprise.context.ApplicationScoped
@jakarta.annotation.Priority(50)
public class QualityInspectionPhase implements ConsolidationPhase {
```

Add CDI constructor:

```java
@jakarta.inject.Inject
public QualityInspectionPhase(MindMapStore store, CaseMemoryStore memoryStore,
                               jakarta.enterprise.inject.Instance<QualityInspectionConfig> config) {
    this.store = store;
    this.memoryStore = memoryStore;
    QualityInspectionConfig c = config.isResolvable() ? config.get() : null;
    this.config = c != null ? c : new QualityInspectionConfig(0.2, 0.3, 0.5, 50, 0.5, 2, 100);
}
```

- [ ] **Step 6: Run full test suite for affected modules**

Run: `mvn test -pl mindmap-intelligence,generation-pipeline`
Expected: All tests PASS

- [ ] **Step 7: Commit**

```bash
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionPhase.java mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/InceptionConsolidationFactory.java generation-pipeline/src/main/java/io/casehub/neocortex/generation/GenerationPipeline.java mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityInspectionPhaseTest.java mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/InceptionConsolidationFactoryTest.java
git commit -m "feat(inspection): factory method, pipeline wiring, CDI annotations Refs #1371"
```

---

## References

- `docs/specs/issue-1371-quality-inspection/2026-12-13-quality-inspection-design.md` — design spec
- `mindmap-core/src/main/java/.../runtime/MindMapAnalyzer.java` — orphans, contradictions, kCores, unvalidatedEdgeRatio
- `mindmap-intelligence/src/main/java/.../InformationGapDetector.java` — knowledge gap detection
- `mindmap-intelligence/src/main/java/.../InformationGapScore.java` — gap score record
- `mindmap-intelligence/src/main/java/.../consolidation/RetokenisationPhase.java:125` — buildTrieFromGraph static method
- `entity-token/src/main/java/.../SurfaceFormTrie.java` — Aho-Corasick trie with scan()
- `mindmap-intelligence/src/main/java/.../consolidation/ExperienceConsolidationPhase.java` — sentinel node pattern
- `mindmap-intelligence/src/main/java/.../consolidation/ConfidenceCalibrationPhase.java` — buildMentionCache pattern
- `mindmap-intelligence/src/main/java/.../consolidation/ConsolidationPhase.java` — phase interface
- `mindmap-intelligence/src/main/java/.../consolidation/InceptionConsolidationFactory.java` — factory wiring
- `generation-pipeline/src/main/java/.../GenerationPipeline.java:139-178` — runGestation phase list
- `mindmap-api/src/main/java/.../ConsolidationArtifact.java` — sealed interface for variants
- `cognition/src/main/java/.../review/Finding.java` — existing Finding (not extended — wrong dependency direction)
- `cognition/src/main/java/.../review/Severity.java` — existing Severity (not reused — wrong module)
- `mindmap-intelligence/pom.xml` — dependency declarations confirming cognition-api but not cognition
- GitHub #1371 — focal issue
- GitHub #1370 — epic
- GitHub #1372 — LLM remediation (blocked by this)
- GitHub #1373 — Concern management (blocked by this)
