# KnowledgeEnrichmentPhase Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** `docs/specs/issue-1361-knowledge-enrichment-phase/2026-12-12-knowledge-enrichment-phase-design.md`
**Focal issue:** #1361 — KnowledgeEnrichmentPhase — LLM-driven gap-filling during gestation
**Issue group:** #1361

**Goal:** Add a consolidation phase that uses `InformationGapDetector` to find nodes with incomplete knowledge, then queries an LLM via `MindMapExtractor` to fill gaps with new properties, edges, and child nodes.

**Architecture:** `KnowledgeEnrichmentPhase` implements `ConsolidationPhase` in `mindmap-intelligence`. It detects gaps, groups them by subgraph type, builds enrichment prompts with `TypeRegistry` schema context, and feeds them through `MindMapExtractor.parse()` → `apply()`. All LLM-sourced knowledge is marked `ConfidenceOrigin.INFERRED` with `source=llm-enrichment` provenance. No-op when `SessionPipeline` is null.

**Tech Stack:** Java 21, MindMapExtractor, InformationGapDetector, ParallelLlmExecutor, TypeRegistry, JUnit 5, AssertJ

## Global Constraints

- Java 21 source, Java 26 JVM
- All new code in `mindmap-intelligence` module, package `io.casehub.neocortex.mindmap.intelligence.consolidation`
- TDD: write failing test → verify fail → implement → verify pass → commit
- Use `ide_create_file` for new files, `ide_insert_member`/`ide_replace_member` for structural edits
- Follow existing `SessionPipeline` injection pattern (override `setSessionPipeline`, null-guard in `run()`)
- All LLM-sourced additions use `ConfidenceOrigin.INFERRED`, never `STATED`

---

## Batch 1: Foundation — phase scaffold, prompt builder, no-op guard

### Task 1: KnowledgeEnrichmentPhase class with prompt builder

**Files:**
- Create: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/KnowledgeEnrichmentPhase.java`
- Test: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/KnowledgeEnrichmentPhaseTest.java`

**Interfaces:**
- Consumes: `InformationGapDetector.detectGaps(String tenantId, Set<String> goalNodeIds) → List<InformationGapScore>`, `InformationGapScore(nodeId, nodeName, subgraphType, gapIntensity, completeness, unanswered, gapType)`, `TypeRegistry.schemaFor(String typeName, String tenantId) → Map<String, SchemaField>`, `MindMapStore.getNode(String nodeId, String tenantId) → MindMapNode`, `MindMapStore.neighbors(String nodeId, String tenantId) → List<MindMapEdge>`, `MindMapEdge.targetId()`, `ConsolidationPhase` interface
- Produces: `KnowledgeEnrichmentPhase.run(String tenantId, List<String> subgraphPriority)`, `KnowledgeEnrichmentPhase.buildEnrichmentPrompt(String subgraphType, List<InformationGapScore> gaps, String tenantId) → String` (package-visible for testing)

- [ ] **Step 1: Write failing tests**

```java
package io.casehub.neocortex.mindmap.intelligence.consolidation;

import io.casehub.neocortex.mindmap.NodeInput;
import io.casehub.neocortex.mindmap.SubgraphInput;
import io.casehub.neocortex.mindmap.inmem.InMemoryMindMapStore;
import io.casehub.neocortex.mindmap.intelligence.InformationGapDetector;
import io.casehub.neocortex.mindmap.intelligence.InformationGapScore;
import io.casehub.neocortex.mindmap.intelligence.TypeRegistry;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.List;
import java.util.Set;

import static org.assertj.core.api.Assertions.assertThat;

class KnowledgeEnrichmentPhaseTest {

    private static final String TENANT = "test-tenant";
    private InMemoryMindMapStore store;
    private KnowledgeEnrichmentPhase phase;

    @BeforeEach
    void setUp() {
        store = new InMemoryMindMapStore();
        var gapDetector = new InformationGapDetector(store);
        var typeRegistry = new TypeRegistry(store);
        phase = new KnowledgeEnrichmentPhase(store, null, gapDetector,
                typeRegistry, 0.3, 20, 3);
    }

    @Test
    void noOpWithoutSessionPipeline() {
        store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
        store.addNode(NodeInput.of("Charles Darwin", store.listSubgraphs(TENANT).getFirst().id()), TENANT);
        phase.run(TENANT, List.of());
        // should complete without error — no SessionPipeline means no-op
    }

    @Test
    void nameIsKnowledgeEnrichment() {
        assertThat(phase.name()).isEqualTo("knowledge-enrichment");
    }

    @Test
    void promptIncludesNodeNameAndSchema() {
        String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
        store.addNode(NodeInput.of("Charles Darwin", sgId), TENANT);

        var gap = new InformationGapScore(
                "node-1", "Charles Darwin", "person",
                0.5, 0.8, 3, 0.4,
                InformationGapScore.GapType.PARTIAL_KNOWLEDGE, 0.0, 0.6, 2);

        String prompt = phase.buildEnrichmentPrompt("person", List.of(gap), TENANT);

        assertThat(prompt).contains("Charles Darwin");
        assertThat(prompt).contains("person");
        assertThat(prompt).contains("PARTIAL_KNOWLEDGE");
        assertThat(prompt).contains("60%");
    }

    @Test
    void promptIncludesNeighborContext() {
        String sgId = store.createSubgraph(new SubgraphInput("persons", "person", null), TENANT);
        String darwinId = store.addNode(NodeInput.of("Charles Darwin", sgId), TENANT);
        String beagleId = store.addNode(NodeInput.of("HMS Beagle", sgId), TENANT);
        store.addEdge(new io.casehub.neocortex.mindmap.EdgeInput(
                darwinId, beagleId, "sailed-on", null), TENANT);

        var gap = new InformationGapScore(
                darwinId, "Charles Darwin", "person",
                0.5, 0.8, 1, 0.4,
                InformationGapScore.GapType.PARTIAL_KNOWLEDGE, 0.0, 0.6, 2);

        String prompt = phase.buildEnrichmentPrompt("person", List.of(gap), TENANT);

        assertThat(prompt).contains("HMS Beagle");
        assertThat(prompt).contains("sailed-on");
    }
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=KnowledgeEnrichmentPhaseTest`
Expected: FAIL — `KnowledgeEnrichmentPhase` class doesn't exist

- [ ] **Step 3: Implement KnowledgeEnrichmentPhase**

```java
package io.casehub.neocortex.mindmap.intelligence.consolidation;

import io.casehub.neocortex.mindmap.MindMapEdge;
import io.casehub.neocortex.mindmap.MindMapNode;
import io.casehub.neocortex.mindmap.MindMapStore;
import io.casehub.neocortex.mindmap.SchemaField;
import io.casehub.neocortex.mindmap.intelligence.InformationGapDetector;
import io.casehub.neocortex.mindmap.intelligence.InformationGapScore;
import io.casehub.neocortex.mindmap.intelligence.MindMapExtractor;
import io.casehub.neocortex.mindmap.intelligence.TypeRegistry;
import io.casehub.platform.agent.session.SessionPipeline;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.logging.Level;
import java.util.logging.Logger;
import java.util.stream.Collectors;

public class KnowledgeEnrichmentPhase implements ConsolidationPhase {

    private static final Logger LOG = Logger.getLogger(
            KnowledgeEnrichmentPhase.class.getName());

    static final String ENRICHMENT_SYSTEM_PROMPT = """
            You are a knowledge enrichment agent. Given a list of entities with \
            incomplete knowledge, fill in missing information from your training data.

            Respond with a JSON object:
            {
              "entities": [
                {"name": "...", "type": "PERSON|PROJECT|RESEARCH_AREA|ORGANISATION|CONCEPT|GENERAL", \
            "properties": {"key": "value"}, "confidence": "INFERRED"}
              ],
              "relationships": [
                {"source": "entity name", "target": "entity name", "type": "relationship-type", \
            "confidence": "INFERRED"}
              ],
              "contradictions": []
            }

            Rules:
            - ALL confidence values MUST be "INFERRED" — never "STATED"
            - Only add information you are confident about from well-known facts
            - Create relationships between entities where appropriate
            - Use the schema fields listed for each type to guide which properties to fill
            - Include existing entities by name when creating relationships to them
            """;

    private final MindMapStore store;
    private final MindMapExtractor extractor;
    private final InformationGapDetector gapDetector;
    private final TypeRegistry typeRegistry;
    private final double gapIntensityThreshold;
    private final int maxPerPass;
    private final int concurrency;
    private SessionPipeline sessionPipeline;

    public KnowledgeEnrichmentPhase(
            MindMapStore store,
            MindMapExtractor extractor,
            InformationGapDetector gapDetector,
            TypeRegistry typeRegistry,
            double gapIntensityThreshold,
            int maxPerPass,
            int concurrency) {
        this.store = store;
        this.extractor = extractor;
        this.gapDetector = gapDetector;
        this.typeRegistry = typeRegistry;
        this.gapIntensityThreshold = gapIntensityThreshold;
        this.maxPerPass = maxPerPass;
        this.concurrency = concurrency;
    }

    @Override
    public String name() {
        return "knowledge-enrichment";
    }

    @Override
    public void setSessionPipeline(SessionPipeline pipeline) {
        this.sessionPipeline = pipeline;
    }

    @Override
    public void run(String tenantId, List<String> subgraphPriority) {
        if (sessionPipeline == null) {
            LOG.info("Knowledge enrichment skipped — no SessionPipeline");
            return;
        }
        if (extractor == null) {
            LOG.info("Knowledge enrichment skipped — no MindMapExtractor");
            return;
        }

        List<InformationGapScore> allGaps = gapDetector.detectGaps(tenantId, Set.of());
        List<InformationGapScore> gaps = allGaps.stream()
                .filter(g -> g.gapIntensity() >= gapIntensityThreshold)
                .limit(maxPerPass)
                .toList();

        if (gaps.isEmpty()) {
            LOG.info("Knowledge enrichment skipped — no gaps above threshold "
                    + gapIntensityThreshold);
            return;
        }

        LOG.info("Knowledge enrichment: " + gaps.size() + " gaps to fill "
                + "(threshold=" + gapIntensityThreshold + ", max=" + maxPerPass + ")");

        Map<String, List<InformationGapScore>> byType = gaps.stream()
                .collect(Collectors.groupingBy(InformationGapScore::subgraphType));

        for (var entry : byType.entrySet()) {
            String type = entry.getKey();
            List<InformationGapScore> typeGaps = entry.getValue();

            try {
                enrichTypeGroup(type, typeGaps, tenantId);
            } catch (Exception e) {
                LOG.log(Level.WARNING,
                        "Knowledge enrichment failed for type " + type + " (non-fatal)", e);
            }
        }
    }

    private void enrichTypeGroup(String type, List<InformationGapScore> gaps,
                                 String tenantId) {
        String prompt = buildEnrichmentPrompt(type, gaps, tenantId);
        List<String> existingNames = gaps.stream()
                .map(InformationGapScore::nodeName)
                .toList();

        var parsed = extractor.parse(prompt, tenantId, existingNames);
        if (parsed == null) return;

        var result = extractor.apply(parsed, tenantId);
        LOG.info("  " + type + ": " + result.entities().size() + " entities, "
                + result.relationships().size() + " relationships");

        for (var entity : result.entities()) {
            if (entity.created()) {
                store.updateNode(entity.nodeId(),
                        new io.casehub.neocortex.mindmap.NodeUpdate(
                                null, null, null, null, null, null, null, null,
                                null, null, null,
                                Map.of("source", "llm-enrichment"), null),
                        tenantId);
            }
        }
    }

    String buildEnrichmentPrompt(String subgraphType,
                                 List<InformationGapScore> gaps,
                                 String tenantId) {
        var sb = new StringBuilder();
        sb.append("Entity type: ").append(subgraphType).append("\n\n");

        Map<String, SchemaField> schema = typeRegistry.schemaFor(subgraphType, tenantId);
        if (!schema.isEmpty()) {
            sb.append("Expected properties for this type:\n");
            for (var field : schema.values()) {
                sb.append("  - ").append(field.name()).append(": ").append(field.type());
                if (field.required()) sb.append(" (required)");
                if (field.description() != null) sb.append(" — ").append(field.description());
                sb.append("\n");
            }
            sb.append("\n");
        }

        sb.append("Entities with incomplete knowledge:\n\n");
        for (InformationGapScore gap : gaps) {
            sb.append("Entity: ").append(gap.nodeName()).append("\n");
            sb.append("  Gap type: ").append(gap.gapType()).append("\n");
            sb.append("  Completeness: ").append(Math.round(gap.completeness() * 100))
              .append("%\n");
            sb.append("  Unanswered fields: ").append(gap.unanswered()).append("\n");

            MindMapNode node = store.getNode(gap.nodeId(), tenantId);
            if (node != null && !node.properties().isEmpty()) {
                sb.append("  Existing properties:\n");
                for (var prop : node.properties().entrySet()) {
                    sb.append("    ").append(prop.getKey()).append("=")
                      .append(prop.getValue()).append("\n");
                }
            }

            List<MindMapEdge> neighbors = store.neighbors(gap.nodeId(), tenantId);
            if (!neighbors.isEmpty()) {
                sb.append("  Known connections:\n");
                for (MindMapEdge edge : neighbors) {
                    String otherId = edge.sourceId().equals(gap.nodeId())
                            ? edge.targetId() : edge.sourceId();
                    MindMapNode other = store.getNode(otherId, tenantId);
                    String otherName = other != null ? other.name() : otherId;
                    sb.append("    —[").append(edge.type()).append("]→ ")
                      .append(otherName).append("\n");
                }
            }
            sb.append("\n");
        }

        return sb.toString();
    }
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=KnowledgeEnrichmentPhaseTest`
Expected: 4 tests PASS

- [ ] **Step 5: Commit**

```bash
git add mindmap-intelligence/
git commit -m "feat(consolidation): KnowledgeEnrichmentPhase scaffold + prompt builder

Consolidation phase that detects information gaps via InformationGapDetector,
groups by subgraph type, and builds schema-guided enrichment prompts.
No-op when SessionPipeline is null.

Refs #1361"
```

---

## Batch 2: Integration — LLM wiring, provenance, factory entry

### Task 2: InceptionConsolidationFactory entry + GenerationPipeline integration

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/InceptionConsolidationFactory.java`
- Modify: `generation-pipeline/src/main/java/io/casehub/neocortex/generation/GenerationPipeline.java`
- Test: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/KnowledgeEnrichmentPhaseTest.java` (extend)

**Interfaces:**
- Consumes: `KnowledgeEnrichmentPhase(MindMapStore, MindMapExtractor, InformationGapDetector, TypeRegistry, double, int, int)`, `GenerationPipeline.runGestation()` phase list
- Produces: `InceptionConsolidationFactory.knowledgeEnrichment(MindMapStore store, MindMapExtractor extractor) → KnowledgeEnrichmentPhase`

- [ ] **Step 1: Write failing test for factory method**

Add to `KnowledgeEnrichmentPhaseTest.java`:

```java
@Test
void factoryCreatesPhase() {
    var phase = InceptionConsolidationFactory.knowledgeEnrichment(store, null);
    assertThat(phase).isNotNull();
    assertThat(phase.name()).isEqualTo("knowledge-enrichment");
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=KnowledgeEnrichmentPhaseTest#factoryCreatesPhase`
Expected: FAIL — `knowledgeEnrichment` method doesn't exist

- [ ] **Step 3: Add factory method to InceptionConsolidationFactory**

Use `ide_insert_member` after `contradictionResolution`:

```java
public static KnowledgeEnrichmentPhase knowledgeEnrichment(
        MindMapStore store, MindMapExtractor extractor) {
    var gapDetector = new io.casehub.neocortex.mindmap.intelligence.InformationGapDetector(store);
    var typeRegistry = new io.casehub.neocortex.mindmap.intelligence.TypeRegistry(store);
    return new KnowledgeEnrichmentPhase(store, extractor, gapDetector,
            typeRegistry, 0.3, 20, 3);
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=KnowledgeEnrichmentPhaseTest`
Expected: 5 tests PASS

- [ ] **Step 5: Add enrichment to GenerationPipeline gestation phases**

In `GenerationPipeline.runGestation()`, add `knowledgeEnrichment` after `contradictionResolution` in the phase list. Use `ide_replace_member` on `runGestation`:

```java
private int runGestation(String tenantId) {
    var retokenise = InceptionConsolidationFactory.retokenisation(memory, mindMap);
    var accessFrequency = InceptionConsolidationFactory.accessFrequency(mindMap);
    var surfacing = InceptionConsolidationFactory.surfacingAggregation(mindMap, memory);
    var experience = InceptionConsolidationFactory.experienceConsolidation(memory, mindMap);
    var subThought = InceptionConsolidationFactory.subThoughtConsolidation(memory, mindMap);
    var behavioural = new BehavioralSynthesisPhase(mindMap, caps, classifier, 50);
    var merge = InceptionConsolidationFactory.mergeDetection(mindMap);
    var recurring = InceptionConsolidationFactory.recurringThought(memory, mindMap);
    var schema = InceptionConsolidationFactory.schemaDiscovery(mindMap);
    var contradiction = InceptionConsolidationFactory.contradictionResolution(mindMap);
    var enrichment = InceptionConsolidationFactory.knowledgeEnrichment(mindMap, extractor);
    var goalResolution = InceptionConsolidationFactory.goalResolution(mindMap);
    var goalAffect = InceptionConsolidationFactory.goalAffect(mindMap);
    var goalPriority = InceptionConsolidationFactory.goalPrioritization(mindMap);

    List<ConsolidationPhase> phases = List.of(
            accessFrequency, surfacing, retokenise,
            experience, subThought, behavioural,
            merge, recurring, schema, contradiction, enrichment,
            goalResolution, goalAffect, goalPriority);

    for (int pass = 0; pass < config.consolidationPasses(); pass++) {
        for (var phase : phases) {
            phase.beginTick();
            phase.run(tenantId, List.of());
        }
    }

    return 0;
}
```

- [ ] **Step 6: Run all tests to verify no regressions**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence,generation-pipeline`
Expected: All tests PASS

- [ ] **Step 7: Commit**

```bash
git add mindmap-intelligence/ generation-pipeline/
git commit -m "feat(consolidation): wire KnowledgeEnrichmentPhase into factory + pipeline

InceptionConsolidationFactory.knowledgeEnrichment() factory method.
GenerationPipeline includes enrichment after contradiction resolution
in gestation phase list.

Refs #1361"
```

---

## References

- `docs/specs/issue-1361-knowledge-enrichment-phase/2026-12-12-knowledge-enrichment-phase-design.md` — design spec
- `InformationGapDetector.java:87` — detectGaps API
- `InformationGapScore.java` — gap score record
- `MindMapExtractor.java:190` — parse method
- `MindMapExtractor.java:423` — applyExtraction with confidence handling
- `SelfStandardDerivationPhase.java:70` — SessionPipeline injection pattern
- `ContradictionResolutionPhase.java:250` — ParallelLlmExecutor usage
- `InceptionConsolidationFactory.java` — phase factory
- `GenerationPipeline.java` — gestation phase wiring (#1363)
- `TypeRegistry.java:94` — schemaFor method
- `NodeUpdate` — property update record
- GitHub #1361, Epic #1353
