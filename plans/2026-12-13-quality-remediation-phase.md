# QualityRemediationPhase Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** `docs/specs/issue-1372-llm-quality-remediation/2026-12-13-quality-remediation-design.md`
**Focal issue:** #1372 — LLM quality remediation — targeted questions from inspection findings
**Issue group:** #1372

**Goal:** Add a consolidation phase that takes inspection findings, sends LLM questions with graph context, applies answers back to the graph, and classifies outcomes for downstream concern management.

**Architecture:** `QualityRemediationPhase` in `mindmap-intelligence` consolidation package, `@Priority(51)`. Receives `InspectionReport` by calling `QualityInspectionPhase.inspect()`. Groups findings by category, builds remediation prompts using each finding's question and context, invokes `MindMapExtractor.parse()`→`apply()` per group, classifies outcomes heuristically. Data model types (`RemediationOutcome`, `RemediationResult`, `RemediationReport`) in `cognition-api` inspection package.

**Tech Stack:** Java 21, JUnit 5, AssertJ, InMemoryMindMapStore, InMemoryMemoryStore

## Global Constraints

- Java 21, Quarkus 3.39.3
- No new module dependencies — uses existing `cognition-api`, `mindmap-api`, `mindmap-intelligence` dependencies
- Follows `ConsolidationPhase` interface contract
- `@Priority(51)` — immediately after QualityInspectionPhase(50)
- Progress reporting via `ProgressScope` from #1376
- LLM calls via `MindMapExtractor.parse()` — reuses extraction schema
- Applied answers use `ConfidenceOrigin.INFERRED` via `KnowledgeEnrichmentPhase.forceInferred()`
- Provenance set to `quality-remediation` on created/updated nodes

---

## Batch 1: Data model — remediation types and config

### Task 1: RemediationOutcome, RemediationResult, RemediationReport, config, ConsolidationArtifact variant

**Files:**
- Create: `cognition-api/src/main/java/io/casehub/neocortex/cognition/inspection/RemediationOutcome.java`
- Create: `cognition-api/src/main/java/io/casehub/neocortex/cognition/inspection/RemediationResult.java`
- Create: `cognition-api/src/main/java/io/casehub/neocortex/cognition/inspection/RemediationReport.java`
- Create: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityRemediationConfig.java`
- Modify: `mindmap-api/src/main/java/io/casehub/neocortex/mindmap/ConsolidationArtifact.java` — add `RemediationCompleted` variant
- Test: `cognition-api/src/test/java/io/casehub/neocortex/cognition/inspection/RemediationResultTest.java`

**Interfaces:**
- Consumes: `InspectionFinding`, `InspectionSeverity` (from #1371 Task 1)
- Produces: `RemediationOutcome` enum, `RemediationResult` record, `RemediationReport` record, `QualityRemediationConfig` record, `ConsolidationArtifact.RemediationCompleted` record — all used by Task 2–3

- [ ] **Step 1: Write failing test for RemediationResult and report construction**

```java
package io.casehub.neocortex.cognition.inspection;

import org.junit.jupiter.api.Test;

import java.time.Instant;
import java.util.List;
import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;

class RemediationResultTest {

    @Test
    void resultCarriesOutcomeAndCounts() {
        var finding = new InspectionFinding(
                FindingCategory.ORPHANED_NODE,
                InspectionSeverity.MEDIUM,
                "Node 'Unknown' has no edges",
                List.of("node-1"),
                "Who is Unknown?",
                Map.of("entityName", "Unknown"));
        var result = new RemediationResult(
                finding, RemediationOutcome.RESOLVED, 1, 2, "Added 2 relationships");

        assertThat(result.finding().category()).isEqualTo(FindingCategory.ORPHANED_NODE);
        assertThat(result.outcome()).isEqualTo(RemediationOutcome.RESOLVED);
        assertThat(result.appliedEntities()).isEqualTo(1);
        assertThat(result.appliedRelationships()).isEqualTo(2);
        assertThat(result.reason()).contains("relationships");
    }

    @Test
    void reportAggregatesOutcomes() {
        var finding1 = new InspectionFinding(
                FindingCategory.ORPHANED_NODE, InspectionSeverity.MEDIUM,
                "orphan", List.of("n1"), "question?", Map.of());
        var finding2 = new InspectionFinding(
                FindingCategory.KNOWLEDGE_GAP, InspectionSeverity.HIGH,
                "gap", List.of("n2"), "question?", Map.of());
        var r1 = new RemediationResult(finding1, RemediationOutcome.RESOLVED, 0, 1, "ok");
        var r2 = new RemediationResult(finding2, RemediationOutcome.UNRESOLVABLE, 0, 0, "unknown");
        var summary = Map.of(
                RemediationOutcome.RESOLVED, 1,
                RemediationOutcome.UNRESOLVABLE, 1);
        var report = new RemediationReport("tenant-1", Instant.now(), List.of(r1, r2), summary);

        assertThat(report.results()).hasSize(2);
        assertThat(report.outcomeSummary()).containsEntry(RemediationOutcome.RESOLVED, 1);
        assertThat(report.outcomeSummary()).containsEntry(RemediationOutcome.UNRESOLVABLE, 1);
    }

    @Test
    void allFourOutcomesExist() {
        assertThat(RemediationOutcome.values()).hasSize(4);
        assertThat(RemediationOutcome.valueOf("RESOLVED")).isNotNull();
        assertThat(RemediationOutcome.valueOf("PARTIALLY_RESOLVED")).isNotNull();
        assertThat(RemediationOutcome.valueOf("UNRESOLVABLE")).isNotNull();
        assertThat(RemediationOutcome.valueOf("REMOVAL_RECOMMENDED")).isNotNull();
    }
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -pl cognition-api -Dtest=RemediationResultTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: Compilation failure — classes not found

- [ ] **Step 3: Create RemediationOutcome enum**

```java
package io.casehub.neocortex.cognition.inspection;

public enum RemediationOutcome {
    RESOLVED,
    PARTIALLY_RESOLVED,
    UNRESOLVABLE,
    REMOVAL_RECOMMENDED
}
```

- [ ] **Step 4: Create RemediationResult record**

```java
package io.casehub.neocortex.cognition.inspection;

import java.util.Objects;

public record RemediationResult(
        InspectionFinding finding,
        RemediationOutcome outcome,
        int appliedEntities,
        int appliedRelationships,
        String reason
) {
    public RemediationResult {
        Objects.requireNonNull(finding, "finding");
        Objects.requireNonNull(outcome, "outcome");
        Objects.requireNonNull(reason, "reason");
    }
}
```

- [ ] **Step 5: Create RemediationReport record**

```java
package io.casehub.neocortex.cognition.inspection;

import java.time.Instant;
import java.util.List;
import java.util.Map;
import java.util.Objects;

public record RemediationReport(
        String tenantId,
        Instant remediatedAt,
        List<RemediationResult> results,
        Map<RemediationOutcome, Integer> outcomeSummary
) {
    public RemediationReport {
        Objects.requireNonNull(tenantId, "tenantId");
        Objects.requireNonNull(remediatedAt, "remediatedAt");
        results = List.copyOf(results);
        outcomeSummary = Map.copyOf(outcomeSummary);
    }
}
```

- [ ] **Step 6: Create QualityRemediationConfig record**

```java
package io.casehub.neocortex.mindmap.intelligence.consolidation;

import io.casehub.neocortex.cognition.inspection.InspectionSeverity;

public record QualityRemediationConfig(
    int maxPerPass,
    InspectionSeverity minSeverity
) {}
```

- [ ] **Step 7: Add RemediationCompleted variant to ConsolidationArtifact**

Add inside the `ConsolidationArtifact` sealed interface, after `InspectionCompleted`:

```java
record RemediationCompleted(String tenantId, int resolved, int unresolvable,
        int removalRecommended, Instant timestamp) implements ConsolidationArtifact {}
```

- [ ] **Step 8: Run tests to verify they pass**

Run: `mvn test -pl cognition-api -Dtest=RemediationResultTest`
Expected: 3 tests PASS

- [ ] **Step 9: Compile affected modules**

Run: `mvn compile -pl mindmap-api,mindmap-intelligence`
Expected: BUILD SUCCESS

- [ ] **Step 10: Commit**

```bash
git add cognition-api/src/main/java/io/casehub/neocortex/cognition/inspection/RemediationOutcome.java cognition-api/src/main/java/io/casehub/neocortex/cognition/inspection/RemediationResult.java cognition-api/src/main/java/io/casehub/neocortex/cognition/inspection/RemediationReport.java cognition-api/src/test/java/io/casehub/neocortex/cognition/inspection/RemediationResultTest.java mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityRemediationConfig.java mindmap-api/src/main/java/io/casehub/neocortex/mindmap/ConsolidationArtifact.java
git commit -m "feat(remediation): data model — RemediationOutcome, RemediationResult, RemediationReport Refs #1372"
```

---

## Batch 2: Core — phase with prompt building and outcome classification

### Task 2: QualityRemediationPhase with prompt construction, extractor invocation, outcome heuristic

**Files:**
- Create: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityRemediationPhase.java`
- Create: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityRemediationPhaseTest.java`

**Interfaces:**
- Consumes: `RemediationOutcome`, `RemediationResult`, `RemediationReport`, `QualityRemediationConfig` (from Task 1). `QualityInspectionPhase.inspect()` (from #1371). `MindMapExtractor.parse()`, `MindMapExtractor.apply()`, `KnowledgeEnrichmentPhase.forceInferred()`. `ConsolidationPhase` interface.
- Produces: `QualityRemediationPhase` class with `run()`, `remediate()` returning `RemediationReport`, `buildRemediationPrompt()`, `classifyOutcome()` — used by Task 3 (wiring).

- [ ] **Step 1: Write failing tests**

```java
package io.casehub.neocortex.mindmap.intelligence.consolidation;

import io.casehub.neocortex.cognitive.Confidence;
import io.casehub.neocortex.cognition.inspection.FindingCategory;
import io.casehub.neocortex.cognition.inspection.InspectionFinding;
import io.casehub.neocortex.cognition.inspection.InspectionReport;
import io.casehub.neocortex.cognition.inspection.InspectionSeverity;
import io.casehub.neocortex.cognition.inspection.RemediationOutcome;
import io.casehub.neocortex.cognition.inspection.RemediationReport;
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

class QualityRemediationPhaseTest {

    private static final String TENANT = "test-tenant";

    private final CurrentPrincipal principal = new CurrentPrincipal() {
        @Override public String actorId() { return "actor"; }
        @Override public Set<String> groups() { return Set.of(); }
        @Override public String tenancyId() { return TENANT; }
        @Override public boolean isCrossTenantAdmin() { return false; }
    };

    private InMemoryMindMapStore store;
    private InMemoryMemoryStore memoryStore;
    private QualityInspectionPhase inspectionPhase;
    private QualityRemediationPhase phase;

    @BeforeEach
    void setUp() {
        store = new InMemoryMindMapStore();
        memoryStore = new InMemoryMemoryStore(principal);
        inspectionPhase = new QualityInspectionPhase(store, memoryStore,
                new QualityInspectionConfig(0.2, 0.3, 0.5, 50, 0.5, 2, 100));
        phase = new QualityRemediationPhase(inspectionPhase, store, null,
                new QualityRemediationConfig(20, InspectionSeverity.MEDIUM));
    }

    @Test
    void nameIsQualityRemediation() {
        assertThat(phase.name()).isEqualTo("quality-remediation");
    }

    @Test
    void noOpWithoutExtractor() {
        String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
        store.addNode(NodeInput.of("Orphan", sgId)
                .withConfidence(Confidence.inferred(0.1, Instant.now())), TENANT);

        phase.run(TENANT, List.of());
        // Should not throw — graceful no-op
    }

    @Test
    void remediateReturnsEmptyReportForEmptyGraph() {
        var report = new InspectionReport(TENANT, Instant.now(), List.of(), Map.of(), null);
        RemediationReport result = phase.remediate(report, TENANT);

        assertThat(result.results()).isEmpty();
        assertThat(result.outcomeSummary()).isEmpty();
    }

    @Test
    void filtersOutInfoSeverityFindings() {
        var infoFinding = new InspectionFinding(
                FindingCategory.CONFIDENCE_CLUSTERING, InspectionSeverity.INFO,
                "clustering", List.of("n1"), "question?",
                Map.of("entityName", "test", "clusterSize", "5", "totalNodes", "10"));
        var medFinding = new InspectionFinding(
                FindingCategory.ORPHANED_NODE, InspectionSeverity.MEDIUM,
                "orphan", List.of("n2"), "Who is X?",
                Map.of("entityName", "X", "subgraphType", "person", "subgraphId", "sg1"));
        var report = new InspectionReport(TENANT, Instant.now(),
                List.of(infoFinding, medFinding), Map.of(), null);

        RemediationReport result = phase.remediate(report, TENANT);

        // INFO findings are filtered out; MEDIUM finding produces UNRESOLVABLE (no extractor)
        assertThat(result.results()).hasSize(1);
        assertThat(result.results().getFirst().finding().severity())
                .isEqualTo(InspectionSeverity.MEDIUM);
    }

    @Test
    void promptIncludesFindingQuestionAndContext() {
        var finding = new InspectionFinding(
                FindingCategory.ORPHANED_NODE, InspectionSeverity.MEDIUM,
                "Node 'Darwin' has no edges",
                List.of("node-1"),
                "Who is Darwin? What is their relationship to the subject?",
                Map.of("entityName", "Darwin", "subgraphType", "person"));

        String prompt = phase.buildRemediationPrompt(
                FindingCategory.ORPHANED_NODE, List.of(finding), TENANT);

        assertThat(prompt).contains("Darwin");
        assertThat(prompt).contains("Who is Darwin?");
        assertThat(prompt).contains("INFERRED");
        assertThat(prompt).contains("quality-remediation");
    }

    @Test
    void promptIncludesGraphNeighbourhood() {
        String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
        String darwinId = store.addNode(NodeInput.of("Darwin", sgId), TENANT);
        String beagleId = store.addNode(NodeInput.of("Beagle", sgId), TENANT);
        store.addEdge(EdgeInput.of(darwinId, beagleId, "sailed-on"), TENANT);

        var finding = new InspectionFinding(
                FindingCategory.WEAK_EDGE, InspectionSeverity.LOW,
                "Weak edge",
                List.of(darwinId),
                "Is the relationship supported?",
                Map.of("entityName", "Darwin", "edgeType", "sailed-on"));

        String prompt = phase.buildRemediationPrompt(
                FindingCategory.WEAK_EDGE, List.of(finding), TENANT);

        assertThat(prompt).contains("Beagle");
        assertThat(prompt).contains("sailed-on");
    }

    @Test
    void classifyOutcomeResolved() {
        var finding = new InspectionFinding(
                FindingCategory.ORPHANED_NODE, InspectionSeverity.MEDIUM,
                "orphan", List.of("n1"), "q?", Map.of("entityName", "X"));

        var outcome = QualityRemediationPhase.classifyOutcome(
                finding, 1, 2, false);

        assertThat(outcome).isEqualTo(RemediationOutcome.RESOLVED);
    }

    @Test
    void classifyOutcomeUnresolvable() {
        var finding = new InspectionFinding(
                FindingCategory.ORPHANED_NODE, InspectionSeverity.MEDIUM,
                "orphan", List.of("n1"), "q?", Map.of("entityName", "X"));

        var outcome = QualityRemediationPhase.classifyOutcome(
                finding, 0, 0, false);

        assertThat(outcome).isEqualTo(RemediationOutcome.UNRESOLVABLE);
    }

    @Test
    void classifyOutcomeRemovalRecommended() {
        var finding = new InspectionFinding(
                FindingCategory.NOISE_NODE, InspectionSeverity.LOW,
                "noise", List.of("n1"), "q?", Map.of("entityName", "X"));

        var outcome = QualityRemediationPhase.classifyOutcome(
                finding, 0, 0, true);

        assertThat(outcome).isEqualTo(RemediationOutcome.REMOVAL_RECOMMENDED);
    }

    @Test
    void producesRemediationCompletedArtifact() {
        var finding = new InspectionFinding(
                FindingCategory.ORPHANED_NODE, InspectionSeverity.MEDIUM,
                "orphan", List.of("n1"), "q?", Map.of("entityName", "X"));
        var report = new InspectionReport(TENANT, Instant.now(),
                List.of(finding), Map.of(), null);

        phase.beginTick();
        phase.remediate(report, TENANT);

        var artifacts = phase.artifacts();
        assertThat(artifacts).hasSize(1);
        assertThat(artifacts.getFirst()).isInstanceOf(
                io.casehub.neocortex.mindmap.ConsolidationArtifact.RemediationCompleted.class);
    }
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `mvn test -pl mindmap-intelligence -Dtest=QualityRemediationPhaseTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: Compilation failure — QualityRemediationPhase not found

- [ ] **Step 3: Create QualityRemediationPhase**

```java
package io.casehub.neocortex.mindmap.intelligence.consolidation;

import io.casehub.neocortex.cognition.inspection.CategorySummary;
import io.casehub.neocortex.cognition.inspection.FindingCategory;
import io.casehub.neocortex.cognition.inspection.InspectionFinding;
import io.casehub.neocortex.cognition.inspection.InspectionReport;
import io.casehub.neocortex.cognition.inspection.RemediationOutcome;
import io.casehub.neocortex.cognition.inspection.RemediationReport;
import io.casehub.neocortex.cognition.inspection.RemediationResult;
import io.casehub.neocortex.mindmap.ConsolidationArtifact;
import io.casehub.neocortex.mindmap.MindMapEdge;
import io.casehub.neocortex.mindmap.MindMapNode;
import io.casehub.neocortex.mindmap.MindMapStore;
import io.casehub.neocortex.mindmap.NodeUpdate;
import io.casehub.neocortex.mindmap.intelligence.ExtractionResult;
import io.casehub.neocortex.mindmap.intelligence.MindMapExtractor;
import io.casehub.neocortex.mindmap.intelligence.ParsedExtraction;

import java.time.Instant;
import java.util.ArrayList;
import java.util.EnumMap;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.logging.Level;
import java.util.logging.Logger;
import java.util.stream.Collectors;

public class QualityRemediationPhase implements ConsolidationPhase {

    private static final Logger LOG = Logger.getLogger(
            QualityRemediationPhase.class.getName());
    private static final Set<FindingCategory> SKIP_CATEGORIES = Set.of(
            FindingCategory.CONFIDENCE_CLUSTERING,
            FindingCategory.STRUCTURAL_ANOMALY);

    private final QualityInspectionPhase inspectionPhase;
    private final MindMapStore store;
    private final MindMapExtractor extractor;
    private final QualityRemediationConfig config;
    private final List<ConsolidationArtifact> pendingArtifacts = new ArrayList<>();
    private volatile io.casehub.neocortex.cognition.progress.ProgressScope progressScope;

    public QualityRemediationPhase(QualityInspectionPhase inspectionPhase,
                                    MindMapStore store,
                                    MindMapExtractor extractor,
                                    QualityRemediationConfig config) {
        this.inspectionPhase = inspectionPhase;
        this.store = store;
        this.extractor = extractor;
        this.config = config;
    }

    @Override
    public String name() {
        return "quality-remediation";
    }

    @Override
    public void setProgressScope(io.casehub.neocortex.cognition.progress.ProgressScope scope) {
        this.progressScope = scope;
    }

    @Override
    public void beginTick() {
        pendingArtifacts.clear();
    }

    @Override
    public List<ConsolidationArtifact> artifacts() {
        var result = List.copyOf(pendingArtifacts);
        pendingArtifacts.clear();
        return result;
    }

    @Override
    public void run(String tenantId, List<String> subgraphPriority) {
        if (extractor == null) {
            LOG.info("Quality remediation skipped — no MindMapExtractor");
            return;
        }
        InspectionReport report = inspectionPhase.inspect(tenantId);
        remediate(report, tenantId);
    }

    public RemediationReport remediate(InspectionReport report, String tenantId) {
        var scope = progressScope != null ? progressScope
                : io.casehub.neocortex.cognition.progress.ProgressScope.NOOP;

        List<InspectionFinding> eligible = report.findings().stream()
                .filter(f -> f.severity().ordinal() <= config.minSeverity().ordinal())
                .filter(f -> !SKIP_CATEGORIES.contains(f.category()))
                .limit(config.maxPerPass())
                .toList();

        if (eligible.isEmpty()) {
            var empty = new RemediationReport(tenantId, Instant.now(), List.of(), Map.of());
            pendingArtifacts.add(new ConsolidationArtifact.RemediationCompleted(
                    tenantId, 0, 0, 0, Instant.now()));
            return empty;
        }

        Map<FindingCategory, List<InspectionFinding>> grouped = eligible.stream()
                .collect(Collectors.groupingBy(InspectionFinding::category));

        List<RemediationResult> allResults = new ArrayList<>();

        try (var remediate = scope.beginSubStage(
                "remediate", "Remediating findings", grouped.size())) {
            int processed = 0;
            for (var entry : grouped.entrySet()) {
                FindingCategory category = entry.getKey();
                List<InspectionFinding> findings = entry.getValue();

                List<RemediationResult> groupResults = remediateGroup(
                        category, findings, tenantId);
                allResults.addAll(groupResults);

                processed++;
                remediate.item(processed, processed, 0, category.name().toLowerCase());
            }
        }

        Map<RemediationOutcome, Integer> summary = new EnumMap<>(RemediationOutcome.class);
        for (var result : allResults) {
            summary.merge(result.outcome(), 1, Integer::sum);
        }

        var remReport = new RemediationReport(tenantId, Instant.now(), allResults, summary);

        pendingArtifacts.add(new ConsolidationArtifact.RemediationCompleted(
                tenantId,
                summary.getOrDefault(RemediationOutcome.RESOLVED, 0),
                summary.getOrDefault(RemediationOutcome.UNRESOLVABLE, 0),
                summary.getOrDefault(RemediationOutcome.REMOVAL_RECOMMENDED, 0),
                remReport.remediatedAt()));

        LOG.info("Quality remediation: " + allResults.size() + " findings processed — "
                + summary.getOrDefault(RemediationOutcome.RESOLVED, 0) + " resolved, "
                + summary.getOrDefault(RemediationOutcome.UNRESOLVABLE, 0) + " unresolvable "
                + "[tenant=" + tenantId + "]");

        return remReport;
    }

    private List<RemediationResult> remediateGroup(FindingCategory category,
                                                     List<InspectionFinding> findings,
                                                     String tenantId) {
        if (extractor == null) {
            return findings.stream()
                    .map(f -> new RemediationResult(f, RemediationOutcome.UNRESOLVABLE,
                            0, 0, "No LLM available"))
                    .toList();
        }

        String prompt = buildRemediationPrompt(category, findings, tenantId);
        List<String> existingNames = findings.stream()
                .map(f -> f.context().getOrDefault("entityName", ""))
                .filter(n -> !n.isEmpty())
                .toList();

        List<RemediationResult> results = new ArrayList<>();
        try {
            var parsed = extractor.parse(prompt, tenantId, existingNames);
            if (parsed == null) {
                return findings.stream()
                        .map(f -> new RemediationResult(f, RemediationOutcome.UNRESOLVABLE,
                                0, 0, "LLM returned no response"))
                        .toList();
            }

            var forced = KnowledgeEnrichmentPhase.forceInferred(parsed);
            var extraction = extractor.apply(forced, tenantId);

            for (var entity : extraction.entities()) {
                store.updateNode(entity.nodeId(),
                        NodeUpdate.empty().withPropertiesToSet(
                                Map.of("source", "quality-remediation")),
                        tenantId);
            }

            boolean hasContradictions = !extraction.contradictions().isEmpty();
            int totalEntities = extraction.entities().size();
            int totalRelationships = extraction.relationships().size();

            for (var finding : findings) {
                var outcome = classifyOutcome(finding, totalEntities,
                        totalRelationships, hasContradictions);
                results.add(new RemediationResult(finding, outcome,
                        totalEntities, totalRelationships,
                        describeOutcome(outcome, totalEntities, totalRelationships)));
            }
        } catch (Exception e) {
            LOG.log(Level.WARNING, "Remediation failed for " + category + " (non-fatal)", e);
            for (var finding : findings) {
                results.add(new RemediationResult(finding, RemediationOutcome.UNRESOLVABLE,
                        0, 0, "Error: " + e.getMessage()));
            }
        }
        return results;
    }

    String buildRemediationPrompt(FindingCategory category,
                                   List<InspectionFinding> findings,
                                   String tenantId) {
        var sb = new StringBuilder();
        sb.append("TASK: Answer the questions below about entities in a knowledge graph. ");
        sb.append("Use only well-established facts. ALL confidence values MUST be \"INFERRED\" — never \"STATED\". ");
        sb.append("Set provenance to \"quality-remediation\".\n\n");
        sb.append("Finding category: ").append(category).append("\n\n");

        sb.append("Questions:\n\n");
        for (InspectionFinding finding : findings) {
            sb.append("Question: ").append(finding.question()).append("\n");
            sb.append("  Description: ").append(finding.description()).append("\n");
            if (!finding.context().isEmpty()) {
                sb.append("  Context:\n");
                for (var ctx : finding.context().entrySet()) {
                    sb.append("    ").append(ctx.getKey()).append(": ")
                      .append(ctx.getValue()).append("\n");
                }
            }

            for (String entityId : finding.affectedEntities()) {
                MindMapNode node = store.getNode(entityId, tenantId);
                if (node != null) {
                    sb.append("  Entity: ").append(node.name()).append("\n");
                    if (!node.properties().isEmpty()) {
                        sb.append("  Properties:\n");
                        for (var prop : node.properties().entrySet()) {
                            sb.append("    ").append(prop.getKey()).append("=")
                              .append(prop.getValue()).append("\n");
                        }
                    }
                    List<MindMapEdge> neighbors = store.neighbors(entityId, tenantId);
                    if (!neighbors.isEmpty()) {
                        sb.append("  Connections:\n");
                        for (MindMapEdge edge : neighbors) {
                            String otherId = edge.sourceNodeId().equals(entityId)
                                    ? edge.targetNodeId() : edge.sourceNodeId();
                            MindMapNode other = store.getNode(otherId, tenantId);
                            String otherName = other != null ? other.name() : otherId;
                            sb.append("    —[").append(edge.edgeType()).append("]→ ")
                              .append(otherName).append("\n");
                        }
                    }
                }
            }
            sb.append("\n");
        }

        return sb.toString();
    }

    static RemediationOutcome classifyOutcome(InspectionFinding finding,
                                               int entityCount,
                                               int relationshipCount,
                                               boolean hasContradictions) {
        if (hasContradictions && (finding.category() == FindingCategory.NOISE_NODE
                || finding.category() == FindingCategory.ORPHANED_NODE)) {
            return RemediationOutcome.REMOVAL_RECOMMENDED;
        }
        if (entityCount == 0 && relationshipCount == 0) {
            return RemediationOutcome.UNRESOLVABLE;
        }
        if (entityCount > 0 || relationshipCount > 0) {
            return RemediationOutcome.RESOLVED;
        }
        return RemediationOutcome.PARTIALLY_RESOLVED;
    }

    private static String describeOutcome(RemediationOutcome outcome,
                                           int entities, int relationships) {
        return switch (outcome) {
            case RESOLVED -> "Applied " + entities + " entities, "
                    + relationships + " relationships";
            case PARTIALLY_RESOLVED -> "Partial: " + entities + " entities, "
                    + relationships + " relationships";
            case UNRESOLVABLE -> "LLM could not resolve";
            case REMOVAL_RECOMMENDED -> "Entity flagged for removal";
        };
    }
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -pl mindmap-intelligence -Dtest=QualityRemediationPhaseTest`
Expected: 10 tests PASS

- [ ] **Step 5: Commit**

```bash
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityRemediationPhase.java mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityRemediationPhaseTest.java
git commit -m "feat(remediation): QualityRemediationPhase with prompt building and outcome classification Refs #1372"
```

---

## Batch 3: Wiring — factory method, pipeline integration, CDI

### Task 3: Factory method, GenerationPipeline wiring, CDI annotations

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityRemediationPhase.java` — add `@ApplicationScoped`, `@Priority(51)`, CDI constructor
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/InceptionConsolidationFactory.java` — add `qualityRemediation()` factory method
- Modify: `generation-pipeline/src/main/java/io/casehub/neocortex/generation/GenerationPipeline.java` — wire into `runGestation()` after `inspection`
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityRemediationPhaseTest.java` — add factory test
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/InceptionConsolidationFactoryTest.java` — add factory test

**Interfaces:**
- Consumes: `QualityRemediationPhase` (from Task 2), `QualityInspectionPhase` (from #1371), `InceptionConsolidationFactory` (existing), `GenerationPipeline.runGestation()` (existing)
- Produces: CDI-discoverable `QualityRemediationPhase`, factory method, pipeline wiring

- [ ] **Step 1: Write failing test for factory method**

Add to `QualityRemediationPhaseTest`:

```java
@Test
void factoryCreatesPhase() {
    var phase = InceptionConsolidationFactory.qualityRemediation(
            inspectionPhase, store, null);
    assertThat(phase).isNotNull();
    assertThat(phase.name()).isEqualTo("quality-remediation");
}
```

Add to `InceptionConsolidationFactoryTest`:

```java
@Test
void qualityRemediationFactory() {
    var store = new InMemoryMindMapStore();
    var memory = new InMemoryMemoryStore(principal);
    var inspection = InceptionConsolidationFactory.qualityInspection(store, memory);
    var phase = InceptionConsolidationFactory.qualityRemediation(inspection, store, null);
    assertNotNull(phase);
    assertEquals("quality-remediation", phase.name());
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl mindmap-intelligence -Dtest=QualityRemediationPhaseTest#factoryCreatesPhase`
Expected: Compilation failure — method not found

- [ ] **Step 3: Add factory method to InceptionConsolidationFactory**

Add after the `qualityInspection` method:

```java
public static QualityRemediationPhase qualityRemediation(
        QualityInspectionPhase inspection, MindMapStore store,
        MindMapExtractor extractor) {
    return new QualityRemediationPhase(inspection, store, extractor,
            new QualityRemediationConfig(20,
                    io.casehub.neocortex.cognition.inspection.InspectionSeverity.MEDIUM));
}
```

- [ ] **Step 4: Wire into GenerationPipeline.runGestation()**

After the `inspection` variable, add:

```java
var remediation = InceptionConsolidationFactory.qualityRemediation(inspection, mindMap, extractor);
```

Add `remediation` to the phase list after `inspection`:

```java
List<ConsolidationPhase> phases = List.of(
        accessFrequency, surfacing, retokenise,
        experience, subThought, behavioural,
        merge, recurring, schema, contradiction, enrichment, calibration, inspection, remediation,
        goalResolution, goalAffect, goalPriority);
```

- [ ] **Step 5: Add CDI annotations to QualityRemediationPhase**

Add class-level annotations:

```java
@jakarta.enterprise.context.ApplicationScoped
@jakarta.annotation.Priority(51)
public class QualityRemediationPhase implements ConsolidationPhase {
```

Add CDI constructor:

```java
@jakarta.inject.Inject
public QualityRemediationPhase(QualityInspectionPhase inspectionPhase,
                                MindMapStore store,
                                jakarta.enterprise.inject.Instance<MindMapExtractor> extractor,
                                jakarta.enterprise.inject.Instance<QualityRemediationConfig> config) {
    this.inspectionPhase = inspectionPhase;
    this.store = store;
    this.extractor = extractor.isResolvable() ? extractor.get() : null;
    QualityRemediationConfig c = config.isResolvable() ? config.get() : null;
    this.config = c != null ? c : new QualityRemediationConfig(20,
            io.casehub.neocortex.cognition.inspection.InspectionSeverity.MEDIUM);
}
```

- [ ] **Step 6: Run full test suite for affected modules**

Run: `mvn test -pl mindmap-intelligence,generation-pipeline`
Expected: All tests PASS

- [ ] **Step 7: Commit**

```bash
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityRemediationPhase.java mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/InceptionConsolidationFactory.java generation-pipeline/src/main/java/io/casehub/neocortex/generation/GenerationPipeline.java mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/QualityRemediationPhaseTest.java mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/InceptionConsolidationFactoryTest.java
git commit -m "feat(remediation): factory method, pipeline wiring, CDI annotations Refs #1372"
```

---

## References

- `docs/specs/issue-1372-llm-quality-remediation/2026-12-13-quality-remediation-design.md` — design spec
- `mindmap-intelligence/src/main/java/.../consolidation/KnowledgeEnrichmentPhase.java` — primary pattern reference (enrichTypeGroup, forceInferred, buildEnrichmentPrompt)
- `mindmap-intelligence/src/main/java/.../MindMapExtractor.java:192-222` — parse() and apply() methods
- `mindmap-intelligence/src/main/java/.../ParsedExtraction.java` — LLM response structure
- `mindmap-intelligence/src/main/java/.../ExtractionResult.java` — applied extraction result
- `mindmap-intelligence/src/main/java/.../consolidation/QualityInspectionPhase.java` — produces InspectionReport
- `cognition-api/src/main/java/.../inspection/InspectionFinding.java` — finding with question() and context()
- `mindmap-intelligence/src/main/java/.../consolidation/InceptionConsolidationFactory.java` — factory wiring
- `generation-pipeline/src/main/java/.../GenerationPipeline.java:139-162` — runGestation phase list
- `mindmap-api/src/main/java/.../ConsolidationArtifact.java` — sealed interface
- GitHub #1372 — focal issue
- GitHub #1371 — quality inspection (dependency)
- GitHub #1373 — concern management (blocked by this)
- GitHub #1370 — epic
