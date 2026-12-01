# Transcript Provenance Links Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #761 — Provenance links from memory nodes to transcript ZIP coordinates
**Issue group:** #761

**Goal:** Add backlinks from derived memory layers (memories and graduated MindMap nodes) to their source transcript ZIP entries, enabling audit trails, reconstructive recall, and selective re-derivation.

**Architecture:** New `TranscriptRef` utility class in mindmap-api (following SubThoughtRef/OverlayRef pattern) creates NodeRef instances with scheme `"transcript"`. Two new attribute keys in memory-api link memories to transcript paths. ConversationBridge and both consolidation phases propagate the refs through the pipeline.

**Tech Stack:** Java 21, JUnit 5, AssertJ

## Global Constraints

- Java 21 source (running on Java 26 JVM)
- Zero new dependencies — all types use existing NodeRef/attribute mechanisms
- Backward compatible — null/absent transcript refs are valid (pre-existing memories/nodes)
- Build: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn clean install`

---

## Batch 1: Foundation types

### Task 1: TranscriptRef utility class and ExperienceAttributeKeys constants

**Files:**
- Create: `mindmap-api/src/main/java/io/casehub/neocortex/mindmap/TranscriptRef.java`
- Create: `mindmap-api/src/test/java/io/casehub/neocortex/mindmap/TranscriptRefTest.java`
- Modify: `memory-api/src/main/java/io/casehub/neocortex/memory/experience/ExperienceAttributeKeys.java:14`

**Interfaces:**
- Consumes: `NodeRef(String scheme, String id, String qualifier)` from mindmap-api, `MindMapNode.refs()` from mindmap-api
- Produces: `TranscriptRef.SCHEME = "transcript"`, `TranscriptRef.of(String entryPath) → NodeRef`, `TranscriptRef.ofRange(String startPath, String endPath) → NodeRef`, `TranscriptRef.entryPath(MindMapNode) → Optional<String>`, `TranscriptRef.endPath(MindMapNode) → Optional<String>`, `TranscriptRef.isRange(MindMapNode) → boolean`, `ExperienceAttributeKeys.TRANSCRIPT_REF = "transcript-ref"`, `ExperienceAttributeKeys.TRANSCRIPT_REF_END = "transcript-ref-end"`

- [ ] **Step 1: Write TranscriptRefTest**

```java
package io.casehub.neocortex.mindmap;

import io.casehub.neocortex.cognitive.Confidence;
import io.casehub.platform.api.identity.PrincipalId;
import org.junit.jupiter.api.Test;

import java.time.Instant;
import java.util.Map;
import java.util.Optional;
import java.util.Set;

import static org.assertj.core.api.Assertions.assertThat;

class TranscriptRefTest {

    @Test
    void ofCreatesNodeRefWithTranscriptScheme() {
        NodeRef ref = TranscriptRef.of("ticks/agent-1/tick-42.json");
        assertThat(ref.scheme()).isEqualTo("transcript");
        assertThat(ref.id()).isEqualTo("ticks/agent-1/tick-42.json");
        assertThat(ref.qualifier()).isNull();
    }

    @Test
    void ofRangeCreatesNodeRefWithEndPath() {
        NodeRef ref = TranscriptRef.ofRange("ticks/agent-1/tick-42.json", "ticks/agent-1/tick-78.json");
        assertThat(ref.scheme()).isEqualTo("transcript");
        assertThat(ref.id()).isEqualTo("ticks/agent-1/tick-42.json");
        assertThat(ref.qualifier()).isEqualTo("ticks/agent-1/tick-78.json");
    }

    @Test
    void entryPathExtractsFromNode() {
        var node = stubNode(Set.of(TranscriptRef.of("ticks/agent-1/tick-42.json")));
        assertThat(TranscriptRef.entryPath(node)).isEqualTo(Optional.of("ticks/agent-1/tick-42.json"));
    }

    @Test
    void endPathExtractsFromRangeNode() {
        var node = stubNode(Set.of(TranscriptRef.ofRange("ticks/agent-1/tick-42.json", "ticks/agent-1/tick-78.json")));
        assertThat(TranscriptRef.endPath(node)).isEqualTo(Optional.of("ticks/agent-1/tick-78.json"));
    }

    @Test
    void endPathEmptyForSingleRef() {
        var node = stubNode(Set.of(TranscriptRef.of("ticks/agent-1/tick-42.json")));
        assertThat(TranscriptRef.endPath(node)).isEmpty();
    }

    @Test
    void isRangeTrueForRangeRef() {
        var node = stubNode(Set.of(TranscriptRef.ofRange("start.json", "end.json")));
        assertThat(TranscriptRef.isRange(node)).isTrue();
    }

    @Test
    void isRangeFalseForSingleRef() {
        var node = stubNode(Set.of(TranscriptRef.of("single.json")));
        assertThat(TranscriptRef.isRange(node)).isFalse();
    }

    @Test
    void emptyWhenNoTranscriptRef() {
        var node = stubNode(Set.of(new NodeRef("other", "id", null)));
        assertThat(TranscriptRef.entryPath(node)).isEmpty();
        assertThat(TranscriptRef.endPath(node)).isEmpty();
        assertThat(TranscriptRef.isRange(node)).isFalse();
    }

    @Test
    void coexistsWithOtherRefSchemes() {
        var node = stubNode(Set.of(
            SubThoughtRef.of("mem-1", 0),
            TranscriptRef.of("ticks/agent-1/tick-42.json")));
        assertThat(TranscriptRef.entryPath(node)).isEqualTo(Optional.of("ticks/agent-1/tick-42.json"));
        assertThat(SubThoughtRef.memoryId(node)).isEqualTo(Optional.of("mem-1"));
    }

    private MindMapNode stubNode(Set<NodeRef> refs) {
        return new MindMapNode() {
            @Override public String subgraphType() { return "cognitive"; }
            @Override public String id() { return "n1"; }
            @Override public String name() { return "test"; }
            @Override public String subgraphId() { return "sg1"; }
            @Override public Confidence confidence() { return null; }
            @Override public String provenance() { return null; }
            @Override public Instant createdAt() { return null; }
            @Override public Instant updatedAt() { return null; }
            @Override public Instant validFrom() { return null; }
            @Override public Instant validUntil() { return null; }
            @Override public Set<String> traits() { return Set.of(); }
            @Override public Set<NodeRef> refs() { return refs; }
            @Override public Double pleasure() { return null; }
            @Override public Double arousal() { return null; }
            @Override public Double dominance() { return null; }
            @Override public Optional<String> property(String key) { return Optional.empty(); }
            @Override public Map<String, String> properties() { return Map.of(); }
            @Override public PrincipalId principalId() { return null; }
            @Override public Set<String> sharedWith() { return Set.of(); }
        };
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-api -Dtest=TranscriptRefTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: Compilation failure — `TranscriptRef` does not exist.

- [ ] **Step 3: Create TranscriptRef implementation**

```java
package io.casehub.neocortex.mindmap;

import java.util.Optional;

public final class TranscriptRef {

    public static final String SCHEME = "transcript";

    public static NodeRef of(String entryPath) {
        return new NodeRef(SCHEME, entryPath, null);
    }

    public static NodeRef ofRange(String startPath, String endPath) {
        return new NodeRef(SCHEME, startPath, endPath);
    }

    public static Optional<String> entryPath(MindMapNode node) {
        return node.refs().stream()
            .filter(r -> SCHEME.equals(r.scheme()))
            .map(NodeRef::id)
            .findFirst();
    }

    public static Optional<String> endPath(MindMapNode node) {
        return node.refs().stream()
            .filter(r -> SCHEME.equals(r.scheme()))
            .filter(r -> r.qualifier() != null)
            .map(NodeRef::qualifier)
            .findFirst();
    }

    public static boolean isRange(MindMapNode node) {
        return node.refs().stream()
            .filter(r -> SCHEME.equals(r.scheme()))
            .anyMatch(r -> r.qualifier() != null);
    }

    private TranscriptRef() {}
}
```

- [ ] **Step 4: Add ExperienceAttributeKeys constants**

In `memory-api/src/main/java/io/casehub/neocortex/memory/experience/ExperienceAttributeKeys.java`, add after line 14 (`OUTCOME_STATUS`):

```java
    public static final String TRANSCRIPT_REF = "transcript-ref";
    public static final String TRANSCRIPT_REF_END = "transcript-ref-end";
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-api -Dtest=TranscriptRefTest`
Expected: All 9 tests PASS.

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn compile -pl memory-api`
Expected: Compilation succeeds.

- [ ] **Step 6: Commit**

```bash
git add mindmap-api/src/main/java/io/casehub/neocortex/mindmap/TranscriptRef.java \
        mindmap-api/src/test/java/io/casehub/neocortex/mindmap/TranscriptRefTest.java \
        memory-api/src/main/java/io/casehub/neocortex/memory/experience/ExperienceAttributeKeys.java
git commit -m "$(cat <<'EOF'
feat(mindmap-api,memory-api): add TranscriptRef and transcript attribute keys

TranscriptRef utility class creates NodeRef instances with scheme
"transcript" for linking MindMap nodes to transcript ZIP entries.
Two new ExperienceAttributeKeys constants (transcript-ref,
transcript-ref-end) link memories to their source transcript paths.

Refs #761

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

## Batch 2: Pipeline wiring

### Task 2: ConversationBridge — accept transcript ref parameter

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/ConversationBridge.java:68-96`
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/ConversationBridgeTest.java`

**Interfaces:**
- Consumes: `TranscriptRef.of(String entryPath) → NodeRef` from Task 1
- Produces: `ConversationBridge.process(String cleanedText, String tenantId, List<String> recentEntityNames, PrincipalId principalId, ConfidenceOrigin confidenceOrigin, String transcriptRef) → SegmentationResult`

- [ ] **Step 1: Write failing test for transcript ref on created nodes**

Add to `ConversationBridgeTest.java`:

```java
    @Test
    void process_withTranscriptRef_addsTranscriptRefToNodes() {
        var result = bridge.process(
            "Alice works on AI.", "t1", List.of(), null, null,
            "ticks/agent-1/tick-42.json");
        assertThat(result.createdNodeIds()).isNotEmpty();
        MindMapNode node = store.getNode(result.createdNodeIds().getFirst(), "t1");
        assertThat(TranscriptRef.entryPath(node))
            .isEqualTo(Optional.of("ticks/agent-1/tick-42.json"));
    }

    @Test
    void process_nullTranscriptRef_noTranscriptRefOnNodes() {
        var result = bridge.process(
            "Alice works on AI.", "t1", List.of(), null, null, null);
        MindMapNode node = store.getNode(result.createdNodeIds().getFirst(), "t1");
        assertThat(TranscriptRef.entryPath(node)).isEmpty();
    }
```

Add import: `import io.casehub.neocortex.mindmap.TranscriptRef;` and `import java.util.Optional;`

- [ ] **Step 2: Run tests to verify they fail**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=ConversationBridgeTest#process_withTranscriptRef_addsTranscriptRefToNodes`
Expected: Compilation failure — `process()` has 5 parameters, not 6.

- [ ] **Step 3: Add transcriptRef parameter to ConversationBridge.process()**

In `ConversationBridge.java`, change the `process()` method signature (line 68) from:

```java
    public SegmentationResult process(String cleanedText, String tenantId,
                                      List<String> recentEntityNames,
                                      PrincipalId principalId,
                                      ConfidenceOrigin confidenceOrigin) {
```

to:

```java
    public SegmentationResult process(String cleanedText, String tenantId,
                                      List<String> recentEntityNames,
                                      PrincipalId principalId,
                                      ConfidenceOrigin confidenceOrigin,
                                      String transcriptRef) {
```

Then in the node creation loop (lines 88-96), change from:

```java
                String nodeId = store.addNode(
                        NodeInput.of(seg.title(), subgraphId)
                                 .withConfidence(MindMapConfidenceDefaults.forOrigin(origin, clock.instant()))
                                 .withProvenance("conversation-bridge")
                                 .withPrincipalId(principalId)
                                 .withProperties(Map.of(
                                         "body", seg.body(),
                                         "topic", seg.topic())),
                        tenantId);
```

to:

```java
                NodeInput nodeInput = NodeInput.of(seg.title(), subgraphId)
                                 .withConfidence(MindMapConfidenceDefaults.forOrigin(origin, clock.instant()))
                                 .withProvenance("conversation-bridge")
                                 .withPrincipalId(principalId)
                                 .withProperties(Map.of(
                                         "body", seg.body(),
                                         "topic", seg.topic()));
                if (transcriptRef != null) {
                    nodeInput = nodeInput.withRefs(java.util.Set.of(TranscriptRef.of(transcriptRef)));
                }
                String nodeId = store.addNode(nodeInput, tenantId);
```

Add import: `import io.casehub.neocortex.mindmap.TranscriptRef;`

- [ ] **Step 4: Update existing tests to pass 6th parameter**

All existing calls to `bridge.process(...)` in `ConversationBridgeTest.java` have 5 arguments. Add `null` as the 6th argument to each call. The calls are at lines: 34, 40, 54, 63, 69, 86, 94, 102, 112, 121, 143, 153.

Each call like `bridge.process("text", "t1", List.of(), null, null)` becomes `bridge.process("text", "t1", List.of(), null, null, null)`.

Also update any external callers — search for other files that call `ConversationBridge.process()`. These are in agency/wacky-manor (not in neocortex), but check for any internal callers within neocortex:

Search: `ConversationBridge.process` across neocortex source (excluding tests). If found, add `null` as the 6th argument.

- [ ] **Step 5: Run all ConversationBridge tests**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=ConversationBridgeTest`
Expected: All tests PASS including the 2 new ones.

- [ ] **Step 6: Commit**

```bash
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/ConversationBridge.java \
        mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/ConversationBridgeTest.java
git commit -m "$(cat <<'EOF'
feat(mindmap-intelligence): ConversationBridge accepts transcript ref

Adds optional transcriptRef parameter to process(). When non-null,
each created node gets a TranscriptRef NodeRef linking it to its
source transcript ZIP entry.

Refs #761

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
EOF
)"
```

### Task 3: ExperienceConsolidationPhase — propagate transcript refs to graduated nodes

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ExperienceConsolidationPhase.java:523-567`
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ExperienceConsolidationPhaseTest.java`

**Interfaces:**
- Consumes: `TranscriptRef.of(String)`, `TranscriptRef.ofRange(String, String)` from Task 1, `ExperienceAttributeKeys.TRANSCRIPT_REF`, `ExperienceAttributeKeys.TRANSCRIPT_REF_END` from Task 1
- Produces: Graduated MindMap nodes now carry `TranscriptRef` NodeRefs when their source memories have `transcript-ref` attributes

- [ ] **Step 1: Write failing test for transcript ref propagation**

Add to `ExperienceConsolidationPhaseTest.java`:

```java
    @Test
    void graduatedNode_propagatesTranscriptRefFromSeedMemory() {
        storeExperience("a1", "observation", "Bob looks worried",
            Map.of("subject", "Bob",
                   ExperienceAttributeKeys.TRANSCRIPT_REF, "ticks/a1/tick-42.json"),
            0.8);

        phase.run(TENANT, List.of());

        var nodes = cognitiveNodes();
        assertEquals(1, nodes.size());
        assertThat(TranscriptRef.entryPath(nodes.get(0)))
            .isEqualTo(Optional.of("ticks/a1/tick-42.json"));
        assertThat(TranscriptRef.isRange(nodes.get(0))).isFalse();
    }

    @Test
    void graduatedNode_computesRangeFromMultipleSources() {
        storeExperience("a1", "observation", "Bob looks worried",
            Map.of("subject", "Bob",
                   ExperienceAttributeKeys.TRANSCRIPT_REF, "ticks/a1/tick-42.json",
                   ExperienceAttributeKeys.TIMESTAMP, "2026-01-01T10:00:00Z"),
            0.8);
        storeExperience("a1", "observation", "Bob looks worried again",
            Map.of("subject", "Bob",
                   ExperienceAttributeKeys.TRANSCRIPT_REF, "ticks/a1/tick-78.json",
                   ExperienceAttributeKeys.TIMESTAMP, "2026-01-01T11:00:00Z"),
            0.8);

        phase.run(TENANT, List.of());

        var nodes = cognitiveNodes();
        assertEquals(1, nodes.size());
        assertThat(TranscriptRef.entryPath(nodes.get(0)))
            .isEqualTo(Optional.of("ticks/a1/tick-42.json"));
        assertThat(TranscriptRef.endPath(nodes.get(0)))
            .isEqualTo(Optional.of("ticks/a1/tick-78.json"));
    }

    @Test
    void graduatedNode_noTranscriptRef_noRefAdded() {
        storeExperience("a1", "observation", "Bob looks worried",
            Map.of("subject", "Bob"), 0.8);

        phase.run(TENANT, List.of());

        var nodes = cognitiveNodes();
        assertEquals(1, nodes.size());
        assertThat(TranscriptRef.entryPath(nodes.get(0))).isEmpty();
    }
```

Add imports: `import io.casehub.neocortex.mindmap.TranscriptRef;`, `import java.util.Optional;`, `import static org.assertj.core.api.Assertions.assertThat;`

- [ ] **Step 2: Run tests to verify they fail**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=ExperienceConsolidationPhaseTest#graduatedNode_propagatesTranscriptRefFromSeedMemory`
Expected: FAIL — `TranscriptRef.entryPath()` returns empty because no ref is added yet.

- [ ] **Step 3: Add transcript ref propagation to graduatedNode()**

In `ExperienceConsolidationPhase.java`, in the `graduatedNode()` method (line 523), after the NodeInput is built (around line 561, after `.withProperties(properties)`), add transcript ref computation and application:

After line 561 (`.withProperties(properties);`) and before the PAD conditionals (line 563), insert:

```java
        // Propagate transcript refs from source memories
        Set<NodeRef> transcriptRefs = computeTranscriptRef(cluster.members());
        if (!transcriptRefs.isEmpty()) {
            nodeInput = nodeInput.withRefs(transcriptRefs);
        }
```

Add a new private method after `graduatedNode()`:

```java
    private static Set<NodeRef> computeTranscriptRef(List<Memory> members) {
        String earliest = null;
        String latest = null;
        Instant earliestTime = null;
        Instant latestTime = null;

        for (Memory m : members) {
            String ref = m.attributes().get(ExperienceAttributeKeys.TRANSCRIPT_REF);
            if (ref == null || ref.isBlank()) continue;
            Instant ts = parseTimestamp(m.attributes().get(ExperienceAttributeKeys.TIMESTAMP));
            if (earliest == null || (ts != null && earliestTime != null && ts.isBefore(earliestTime))
                    || (ts == null && earliest == null)) {
                earliest = ref;
                earliestTime = ts;
            }
            String refEnd = m.attributes().get(ExperienceAttributeKeys.TRANSCRIPT_REF_END);
            String candidateEnd = refEnd != null ? refEnd : ref;
            if (latest == null || (ts != null && latestTime != null && ts.isAfter(latestTime))
                    || (ts == null && latest == null)) {
                latest = candidateEnd;
                latestTime = ts;
            }
        }

        if (earliest == null) return Set.of();
        if (earliest.equals(latest) || latest == null) {
            return Set.of(TranscriptRef.of(earliest));
        }
        return Set.of(TranscriptRef.ofRange(earliest, latest));
    }

    private static Instant parseTimestamp(String value) {
        if (value == null || value.isBlank()) return null;
        try { return Instant.parse(value); } catch (Exception e) { return null; }
    }
```

Add import: `import io.casehub.neocortex.mindmap.TranscriptRef;`

- [ ] **Step 4: Run tests to verify they pass**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=ExperienceConsolidationPhaseTest`
Expected: All tests PASS including the 3 new ones.

- [ ] **Step 5: Commit**

```bash
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ExperienceConsolidationPhase.java \
        mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ExperienceConsolidationPhaseTest.java
git commit -m "$(cat <<'EOF'
feat(mindmap-intelligence): propagate transcript refs in experience consolidation

ExperienceConsolidationPhase.graduatedNode() reads transcript-ref
attributes from source memories and adds a TranscriptRef NodeRef
to the graduated node. When multiple sources span different
transcript entries, the range (earliest start, latest end by
timestamp) is computed.

Refs #761

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
EOF
)"
```

### Task 4: SubThoughtConsolidationPhase — propagate transcript refs

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/SubThoughtConsolidationPhase.java:233-267`
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/SubThoughtConsolidationPhaseTest.java`

**Interfaces:**
- Consumes: `TranscriptRef.of(String)` from Task 1, `ExperienceAttributeKeys.TRANSCRIPT_REF` from Task 1, `SubThoughtRef.memoryId(MindMapNode)` from mindmap-api
- Produces: Graduated sub-thought MindMap nodes now carry `TranscriptRef` NodeRefs when their source memories have `transcript-ref` attributes

- [ ] **Step 1: Write failing test for transcript ref propagation**

Add to `SubThoughtConsolidationPhaseTest.java`. The existing test helpers are:
- `subThoughtAttrs(type, text, entity)` — builds sub-thought attribute HashMap
- `storeMemoryWithAttrs(desc, attrs)` — stores a memory with the given attrs

Create a new helper and test:

```java
    @Test
    void graduatedSubThought_propagatesTranscriptRef() {
        for (int i = 0; i < 3; i++) {
            var attrs = subThoughtAttrs(SubThoughtTypes.CAUSAL_INFERENCE,
                "Inference " + i, "Sarah");
            attrs.put(ExperienceAttributeKeys.TRANSCRIPT_REF,
                "ticks/a1/tick-" + (42 + i) + ".json");
            storeMemoryWithAttrs("Experience about Sarah", attrs);
        }

        phase.run(TENANT, List.of(SubgraphTypes.COGNITIVE));

        var nodes = mindMapStore.search(
            MindMapQuery.of(TENANT, 100).withTraits(Set.of(ConsolidationTraits.GRADUATED_SUB_THOUGHT)));
        assertThat(nodes).hasSize(1);
        assertThat(TranscriptRef.entryPath(nodes.getFirst())).isPresent();
    }

    @Test
    void graduatedSubThought_noTranscriptRef_noRefAdded() {
        for (int i = 0; i < 3; i++) {
            storeMemoryWithSubThought(SubThoughtTypes.CAUSAL_INFERENCE,
                "Inference " + i, "Tom");
        }

        phase.run(TENANT, List.of(SubgraphTypes.COGNITIVE));

        var nodes = mindMapStore.search(
            MindMapQuery.of(TENANT, 100).withTraits(Set.of(ConsolidationTraits.GRADUATED_SUB_THOUGHT)));
        assertThat(nodes).hasSize(1);
        assertThat(TranscriptRef.entryPath(nodes.getFirst())).isEmpty();
    }
```

Add imports: `import io.casehub.neocortex.mindmap.TranscriptRef;`, `import io.casehub.neocortex.memory.experience.ExperienceAttributeKeys;`

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=SubThoughtConsolidationPhaseTest#graduatedSubThought_propagatesTranscriptRef`
Expected: FAIL — TranscriptRef.entryPath() returns empty.

- [ ] **Step 3: Add transcript ref propagation to graduateSubThought()**

Two changes needed:

**Change 1 — in `run()` (line 105):** Build a transcript ref map from the scanned memories and pass it to `graduateSubThought()`. After the memories are scanned (line 110) and before the main loop, add:

```java
        Map<String, String> transcriptRefs = new HashMap<>();
        for (Memory m : memories) {
            String ref = m.attributes().get(ExperienceAttributeKeys.TRANSCRIPT_REF);
            if (ref != null && !ref.isBlank()) {
                transcriptRefs.put(m.memoryId(), ref);
            }
        }
```

Then change the `graduateSubThought()` call sites (find all calls to `graduateSubThought(pair, sources, tenantId)` in `run()`) to pass the map: `graduateSubThought(pair, sources, tenantId, transcriptRefs)`.

**Change 2 — in `graduateSubThought()` (line 233):** Add the map parameter and use it to add a TranscriptRef to the refs set.

Change method signature from:
```java
    private String graduateSubThought(EntityTypePair pair, List<SubThoughtSource> sources,
                                       String tenantId) {
```
to:
```java
    private String graduateSubThought(EntityTypePair pair, List<SubThoughtSource> sources,
                                       String tenantId, Map<String, String> transcriptRefs) {
```

After the existing refs loop (line 243, after the SubThoughtRef for-loop), add:

```java
        for (var source : sources) {
            if (PERSISTED_SOURCE.equals(source.memoryId())) continue;
            String tRef = transcriptRefs.get(source.memoryId());
            if (tRef != null) {
                refs.add(TranscriptRef.of(tRef));
                break;
            }
        }
```

Add imports: `import io.casehub.neocortex.mindmap.TranscriptRef;`, `import io.casehub.neocortex.memory.experience.ExperienceAttributeKeys;`

- [ ] **Step 4: Run tests to verify they pass**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=SubThoughtConsolidationPhaseTest`
Expected: All tests PASS including the new one.

- [ ] **Step 5: Run full module build to verify no regressions**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-api,memory-api,mindmap-intelligence`
Expected: All tests PASS.

- [ ] **Step 6: Commit**

```bash
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/SubThoughtConsolidationPhase.java \
        mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/consolidation/SubThoughtConsolidationPhaseTest.java
git commit -m "$(cat <<'EOF'
feat(mindmap-intelligence): propagate transcript refs in sub-thought consolidation

SubThoughtConsolidationPhase.graduateSubThought() reads transcript-ref
from source memories and adds a TranscriptRef NodeRef alongside the
existing SubThoughtRef NodeRefs on the graduated node.

Closes #761

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

## References

- `docs/specs/issue-761-provenance-links-memory/2026-12-01-transcript-provenance-links-design.md` — design spec this plan implements
- `mindmap-api/src/main/java/io/casehub/neocortex/mindmap/SubThoughtRef.java` — template pattern for TranscriptRef
- `mindmap-api/src/main/java/io/casehub/neocortex/mindmap/NodeRef.java` — the reference record
- `mindmap-api/src/main/java/io/casehub/neocortex/mindmap/NodeInput.java:61` — `withRefs(Set<NodeRef>)` builder method
- `mindmap-api/src/test/java/io/casehub/neocortex/mindmap/SubThoughtRefTest.java` — test pattern template
- `memory-api/src/main/java/io/casehub/neocortex/memory/experience/ExperienceAttributeKeys.java` — existing attribute keys
- `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/ConversationBridge.java:68-96` — process() method
- `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/ExperienceConsolidationPhase.java:523-567` — graduatedNode() method
- `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/consolidation/SubThoughtConsolidationPhase.java:233-267` — graduateSubThought() method
- `docs/research/tiered-memory-architecture-research-2026-10-31.md` — gap analysis and TranscriptRef concept
- casehubio/neocortex#761 — focal issue
- casehubio/neocortex#737 — three-layer memory architecture
