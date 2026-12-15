# BioML Spike Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** `docs/specs/issue-1391-bioml/2026-12-15-bioml-design.md`
**Focal issue:** #1391 — BioML: structured markup language for LLM-consumed biography representation
**Issue group:** #1391, #1388

**Goal:** Prove that BioML (structured markup) produces equivalent or better connectome quality than prose-extracted pipelines, with deterministic compilation and cross-validation.

**Architecture:** New `bioml` package in `generation-pipeline` module. BioML parser reads the indentation-based DSL into a Java record model. BioML compiler maps the model to MindMap nodes/edges and experience memories via the existing store APIs (`MindMapStore`, `CaseMemoryStore`). LLM generation test produces BioML from the Darwin inventory and compares against the prose-extracted baseline.

**Tech Stack:** Java 21, generation-pipeline module, MindMap API (`NodeInput`, `EdgeInput`, `SubgraphInput`), Memory API (`MemoryInput`), Jackson (for inventory JSON), JUnit 5

## Global Constraints

- `generation-pipeline` depends on `mindmap-api`, `mindmap-intelligence`, `memory-api`, `cognitive-api`, `caps-api` — no new module dependencies needed
- BioML parser has zero external dependencies — pure Java string parsing
- LLM tests tagged `@Tag("llm-eval")` and guarded by `assumeTrue` on credentials
- All file paths under `io.casehub.neocortex.generation.bioml`
- Indentation: 2 spaces per level in BioML format

---

## Batch 1: BioML Data Model and Parser

### Task 1: BioML data model — Java records

**Files:**
- Create: `generation-pipeline/src/main/java/io/casehub/neocortex/generation/bioml/BiomlDocument.java`
- Create: `generation-pipeline/src/main/java/io/casehub/neocortex/generation/bioml/BiomlBlock.java`
- Test: `generation-pipeline/src/test/java/io/casehub/neocortex/generation/bioml/BiomlDocumentTest.java`

**Interfaces:**
- Consumes: nothing (foundation)
- Produces: `BiomlDocument` record with `header()`, `entities()`, `periods()`, `cognitiveEntries()`. `BiomlBlock` sealed interface with permits: `Entity`, `Event`, `Period`, `Participant`, `Personality`, `Cognitive`, `Psych`, `Computed`, `Relationship`. Each variant is a record with typed fields.

- [ ] **Step 1: Write the failing test**

```java
package io.casehub.neocortex.generation.bioml;

import org.junit.jupiter.api.Test;
import java.util.List;
import java.util.Map;
import static org.junit.jupiter.api.Assertions.*;

class BiomlDocumentTest {

    @Test
    void documentHoldsHeaderAndEntities() {
        var header = new BiomlDocument.Header(1, "charles-darwin",
                "Charles Robert Darwin", List.of("darwin-autobiography"));
        var entity = new BiomlBlock.Entity("sulivan", "person",
                "Bartholomew James Sulivan",
                List.of("Sulivan", "B.J. Sulivan"),
                "stated", List.of("beagle-diary"),
                List.of(), List.of(), List.of());
        var doc = new BiomlDocument(header, List.of(entity),
                List.of(), List.of(), null);

        assertEquals("charles-darwin", doc.header().subject());
        assertEquals(1, doc.entities().size());
        assertEquals("sulivan", doc.entities().getFirst().id());
        assertEquals("person", doc.entities().getFirst().type());
    }

    @Test
    void entityHoldsPeriodsAndRelationships() {
        var rel = new BiomlBlock.Relationship("friend-of", "darwin", Map.of());
        var psych = new BiomlBlock.Psych(
                List.of("respected", "relaxed"),
                List.of("secure-attachment"),
                List.of("practical-competence → mutual-respect"),
                List.of("candid", "unguarded"),
                List.of(), List.of("shared-physical-work"),
                null);
        var period = new BiomlBlock.Period("beagle-voyage", "1831-1836",
                "Five-year circumnavigation",
                List.of(), List.of(), List.of(rel), List.of(psych));
        var entity = new BiomlBlock.Entity("sulivan", "person",
                "Bartholomew James Sulivan",
                List.of("Sulivan"), "stated", List.of("beagle-diary"),
                List.of(period), List.of(), List.of());

        assertEquals(1, entity.periods().size());
        assertEquals("beagle-voyage", entity.periods().getFirst().id());
        assertEquals(1, entity.periods().getFirst().relationships().size());
        assertEquals("friend-of",
                entity.periods().getFirst().relationships().getFirst().type());
    }

    @Test
    void eventHoldsParticipantsWithPsych() {
        var psych = new BiomlBlock.Psych(
                List.of("outraged", "morally-certain"),
                List.of("conflict-avoidance-override"),
                List.of("moral-conviction → rare-confrontation"),
                List.of(), List.of(), List.of("witnessing-human-cruelty"),
                null);
        var participant = new BiomlBlock.Participant("darwin",
                "challenger", List.of(psych));
        var event = new BiomlBlock.Event("slavery-argument", "1833",
                "bahia", "darwin-autobiography", "stated",
                "Darwin challenged FitzRoy's defence of slavery.",
                List.of("wedgwood-abolitionism"),
                List.of(participant), List.of("darwin(conflict-avoidant)"),
                null);

        assertEquals("slavery-argument", event.id());
        assertEquals(1, event.participants().size());
        assertEquals("darwin", event.participants().getFirst().entityRef());
        assertEquals("challenger", event.participants().getFirst().role());
    }

    @Test
    void psychHoldsComputedOverlay() {
        var computed = new BiomlBlock.Computed(
                Map.of("conduciveness", 0.7, "control", 0.6),
                Map.of("admiration", 0.6, "liking", 0.7),
                List.of("low-threat", "social-reward"),
                "declared");
        var psych = new BiomlBlock.Psych(
                List.of("respected"), List.of("secure-attachment"),
                List.of(), List.of(), List.of(), List.of(),
                computed);

        assertNotNull(psych.computed());
        assertEquals(0.7, psych.computed().appraisal().get("conduciveness"));
        assertEquals("declared", psych.computed().evidenceWeight());
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl generation-pipeline -Dtest=BiomlDocumentTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: compilation failure — classes don't exist yet

- [ ] **Step 3: Write the data model**

Create `BiomlDocument.java`:

```java
package io.casehub.neocortex.generation.bioml;

import java.util.List;

public record BiomlDocument(
    Header header,
    List<BiomlBlock.Entity> entities,
    List<BiomlBlock.Period> periods,
    List<BiomlBlock.Cognitive> cognitiveEntries,
    BiomlBlock.Personality personality
) {
    public record Header(
        int version,
        String subject,
        String subjectName,
        List<String> sources
    ) {}
}
```

Create `BiomlBlock.java`:

```java
package io.casehub.neocortex.generation.bioml;

import java.util.List;
import java.util.Map;

public sealed interface BiomlBlock {

    record Entity(
        String id,
        String type,
        String canonical,
        List<String> aliases,
        String confidence,
        List<String> sources,
        List<Period> periods,
        List<Relationship> relationships,
        List<Psych> psychBlocks
    ) implements BiomlBlock {}

    record Period(
        String id,
        String dateRange,
        String description,
        List<Period> subPeriods,
        List<Event> events,
        List<Relationship> relationships,
        List<Psych> psychBlocks
    ) implements BiomlBlock {}

    record Event(
        String id,
        String when,
        String where,
        String source,
        String confidence,
        String description,
        List<String> relates,
        List<Participant> participants,
        List<String> grounds,
        String expand
    ) implements BiomlBlock {}

    record Participant(
        String entityRef,
        String role,
        List<Psych> psychBlocks
    ) implements BiomlBlock {}

    record Psych(
        List<String> felt,
        List<String> patterns,
        List<String> mechanisms,
        List<String> behavioral,
        List<String> contrasts,
        List<String> triggers,
        Computed computed
    ) implements BiomlBlock {}

    record Computed(
        Map<String, Double> appraisal,
        Map<String, Double> emotions,
        List<String> capsInputs,
        String evidenceWeight
    ) implements BiomlBlock {}

    record Relationship(
        String type,
        String target,
        Map<String, String> metadata
    ) implements BiomlBlock {}

    record Personality(
        String entityRef,
        Map<String, String> disposition,
        Map<String, String> attachment,
        Map<String, Integer> facets
    ) implements BiomlBlock {}

    record Cognitive(
        String kind,
        String id,
        String content,
        String holder,
        String confidence,
        String evidenceWeight,
        List<String> sources,
        List<Period> periods
    ) implements BiomlBlock {}
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `mvn test -pl generation-pipeline -Dtest=BiomlDocumentTest`
Expected: all 4 tests PASS

- [ ] **Step 5: Commit**

```bash
git add generation-pipeline/src/main/java/io/casehub/neocortex/generation/bioml/
git add generation-pipeline/src/test/java/io/casehub/neocortex/generation/bioml/
git commit -m "feat(bioml): data model — records for BioML document structure Refs #1391"
```

### Task 2: BioML parser — indentation-based DSL to data model

**Files:**
- Create: `generation-pipeline/src/main/java/io/casehub/neocortex/generation/bioml/BiomlParser.java`
- Test: `generation-pipeline/src/test/java/io/casehub/neocortex/generation/bioml/BiomlParserTest.java`
- Create: `generation-pipeline/src/test/resources/bioml/sulivan-minimal.bioml` (test fixture)

**Interfaces:**
- Consumes: `BiomlDocument`, `BiomlBlock` (from Task 1)
- Produces: `BiomlParser.parse(String bioml) → BiomlDocument`. Throws `BiomlParseException` on malformed input.

- [ ] **Step 1: Create test fixture**

Write `generation-pipeline/src/test/resources/bioml/sulivan-minimal.bioml`:

```
@bioml
  version: 1
  subject: charles-darwin
  subject-name: "Charles Robert Darwin"
  sources: darwin-autobiography, beagle-diary

@entity sulivan
  type: person
  canonical: "Bartholomew James Sulivan"
  aliases: [Sulivan, "B.J. Sulivan"]
  confidence: stated
  source: beagle-diary

  @period beagle-voyage (1831-1836)
    role: second lieutenant, HMS Beagle

    > friend-of darwin
    > colleague-of darwin

    psych
      felt: respected, relaxed, safe
      pattern: secure-attachment, low-threat-bond
      mechanism: practical-competence → mutual-respect
      behavioral: candid, unguarded
      trigger: shared-physical-work

      computed
        appraisal: conduciveness=0.7 control=0.6 norm-compat=0.8
        emotion: admiration(0.6) liking(0.7)
        caps-input: low-threat, social-reward
        evidence-weight: declared

@period beagle-south-america (1832-1835)

  @event slavery-argument
    when: 1833
    where: bahia
    source: darwin-autobiography
    confidence: stated
    relates: wedgwood-abolitionism
    expand: slavery-argument.supplement.md

    description:
      Darwin challenged FitzRoy's defence of slavery.
      FitzRoy banished him from the captain's table.
      Apologised within hours.

    @participant darwin
      role: challenger
      psych
        felt: outraged, morally-certain
        mechanism: moral-conviction → rare-confrontation
        pattern: conflict-avoidance-override
        trigger: witnessing-human-cruelty

    @participant fitzroy
      role: defender
      psych
        felt: challenged, explosive, contrite
        mechanism: authority-questioned → volcanic-anger

    grounds: darwin(conflict-avoidant), fitzroy(volatile)
```

- [ ] **Step 2: Write the failing test**

```java
package io.casehub.neocortex.generation.bioml;

import org.junit.jupiter.api.Test;
import java.nio.file.Files;
import java.nio.file.Path;
import static org.junit.jupiter.api.Assertions.*;

class BiomlParserTest {

    @Test
    void parsesHeader() throws Exception {
        String bioml = loadFixture("sulivan-minimal.bioml");
        BiomlDocument doc = BiomlParser.parse(bioml);

        assertEquals(1, doc.header().version());
        assertEquals("charles-darwin", doc.header().subject());
        assertEquals("Charles Robert Darwin", doc.header().subjectName());
        assertEquals(2, doc.header().sources().size());
    }

    @Test
    void parsesEntity() throws Exception {
        String bioml = loadFixture("sulivan-minimal.bioml");
        BiomlDocument doc = BiomlParser.parse(bioml);

        assertEquals(1, doc.entities().size());
        var sulivan = doc.entities().getFirst();
        assertEquals("sulivan", sulivan.id());
        assertEquals("person", sulivan.type());
        assertEquals("Bartholomew James Sulivan", sulivan.canonical());
        assertEquals(2, sulivan.aliases().size());
        assertEquals("stated", sulivan.confidence());
    }

    @Test
    void parsesPeriodWithinEntity() throws Exception {
        String bioml = loadFixture("sulivan-minimal.bioml");
        BiomlDocument doc = BiomlParser.parse(bioml);

        var sulivan = doc.entities().getFirst();
        assertEquals(1, sulivan.periods().size());
        var period = sulivan.periods().getFirst();
        assertEquals("beagle-voyage", period.id());
        assertEquals("1831-1836", period.dateRange());
    }

    @Test
    void parsesRelationshipsInPeriod() throws Exception {
        String bioml = loadFixture("sulivan-minimal.bioml");
        BiomlDocument doc = BiomlParser.parse(bioml);

        var period = doc.entities().getFirst().periods().getFirst();
        assertEquals(2, period.relationships().size());
        assertEquals("friend-of", period.relationships().get(0).type());
        assertEquals("darwin", period.relationships().get(0).target());
    }

    @Test
    void parsesPsychWithComputed() throws Exception {
        String bioml = loadFixture("sulivan-minimal.bioml");
        BiomlDocument doc = BiomlParser.parse(bioml);

        var period = doc.entities().getFirst().periods().getFirst();
        assertEquals(1, period.psychBlocks().size());
        var psych = period.psychBlocks().getFirst();
        assertTrue(psych.felt().contains("respected"));
        assertTrue(psych.patterns().contains("secure-attachment"));
        assertNotNull(psych.computed());
        assertEquals(0.7, psych.computed().appraisal().get("conduciveness"));
        assertEquals("declared", psych.computed().evidenceWeight());
    }

    @Test
    void parsesTopLevelPeriodWithEvents() throws Exception {
        String bioml = loadFixture("sulivan-minimal.bioml");
        BiomlDocument doc = BiomlParser.parse(bioml);

        assertEquals(1, doc.periods().size());
        var period = doc.periods().getFirst();
        assertEquals("beagle-south-america", period.id());
        assertEquals(1, period.events().size());
    }

    @Test
    void parsesEventWithParticipants() throws Exception {
        String bioml = loadFixture("sulivan-minimal.bioml");
        BiomlDocument doc = BiomlParser.parse(bioml);

        var event = doc.periods().getFirst().events().getFirst();
        assertEquals("slavery-argument", event.id());
        assertEquals("1833", event.when());
        assertEquals("bahia", event.where());
        assertTrue(event.description().contains("FitzRoy"));
        assertEquals(2, event.participants().size());
        assertEquals("darwin", event.participants().get(0).entityRef());
        assertEquals("challenger", event.participants().get(0).role());
    }

    @Test
    void parsesMultiLineDescription() throws Exception {
        String bioml = loadFixture("sulivan-minimal.bioml");
        BiomlDocument doc = BiomlParser.parse(bioml);

        var event = doc.periods().getFirst().events().getFirst();
        assertTrue(event.description().contains("Darwin challenged"));
        assertTrue(event.description().contains("Apologised within hours"));
    }

    private String loadFixture(String name) throws Exception {
        return Files.readString(Path.of("src/test/resources/bioml/" + name));
    }
}
```

- [ ] **Step 3: Run test to verify it fails**

Run: `mvn test -pl generation-pipeline -Dtest=BiomlParserTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: compilation failure — `BiomlParser` doesn't exist

- [ ] **Step 4: Implement the parser**

Create `BiomlParser.java`. The parser works in two passes:
1. Tokenise lines into (indent-level, content) pairs
2. Build the document tree by tracking indentation depth

The parser handles: `@` block markers, `key: value` pairs, `> relationship` lines, multi-line text (continuation at same indent), `[list]` values, `key=value` pairs within computed blocks.

```java
package io.casehub.neocortex.generation.bioml;

import java.util.*;
import java.util.regex.*;

public class BiomlParser {

    public static BiomlDocument parse(String input) {
        var lines = tokenise(input);
        var ctx = new ParseContext(lines);
        return parseDocument(ctx);
    }

    // ... implementation details follow the indentation-tracking
    // block parser pattern. Each @block type has a dedicated
    // parse method that consumes lines until the indent level
    // drops back to the block's parent level.
}
```

The full implementation is ~300-400 lines. Key methods:
- `tokenise(String)` — splits into `Line(int indent, String content)` records, skipping blank lines
- `parseDocument(ParseContext)` — dispatches top-level `@bioml`, `@entity`, `@period`, `@belief`/`@goal`/`@fear`
- `parseEntity(ParseContext, int parentIndent)` — reads entity fields, dispatches nested `@period`, `>` relationships, `psych`
- `parsePeriod(ParseContext, int parentIndent)` — reads period fields, dispatches nested `@period`, `@event`
- `parseEvent(ParseContext, int parentIndent)` — reads event fields, dispatches `@participant`
- `parsePsych(ParseContext, int parentIndent)` — reads psych fields, dispatches `computed`
- `parseValue(String)` — handles quoted strings, `[list]` syntax, comma-separated values
- `parseComputedAppraisal(String)` — handles `key=value key=value` pairs
- `parseComputedEmotions(String)` — handles `name(value) name(value)` pairs

- [ ] **Step 5: Run tests to verify they pass**

Run: `mvn test -pl generation-pipeline -Dtest=BiomlParserTest`
Expected: all 8 tests PASS

- [ ] **Step 6: Commit**

```bash
git add generation-pipeline/src/main/java/io/casehub/neocortex/generation/bioml/BiomlParser.java
git add generation-pipeline/src/test/java/io/casehub/neocortex/generation/bioml/BiomlParserTest.java
git add generation-pipeline/src/test/resources/bioml/
git commit -m "feat(bioml): parser — indentation-based DSL to data model Refs #1391"
```

---

## Batch 2: BioML Compiler

### Task 3: BioML compiler — data model to MindMap nodes, edges, and memories

**Files:**
- Create: `generation-pipeline/src/main/java/io/casehub/neocortex/generation/bioml/BiomlCompiler.java`
- Test: `generation-pipeline/src/test/java/io/casehub/neocortex/generation/bioml/BiomlCompilerTest.java`

**Interfaces:**
- Consumes: `BiomlDocument`, `BiomlBlock` (from Task 1). `MindMapStore` (`addNode`, `addEdge`, `createSubgraph`), `CaseMemoryStore` (`store`), `SubgraphInput`, `NodeInput`, `EdgeInput`, `MemoryInput`, `MemoryDomain`, `Subject`
- Produces: `BiomlCompiler.compile(BiomlDocument, MindMapStore, CaseMemoryStore, String tenantId) → CompileResult`. `CompileResult` record with `int nodes`, `int edges`, `int memories`, `Map<String, String> entityNodeIds` (BioML entity id → MindMap node id).

- [ ] **Step 1: Write the failing test**

```java
package io.casehub.neocortex.generation.bioml;

import io.casehub.neocortex.memory.CaseMemoryStore;
import io.casehub.neocortex.memory.InMemoryMemoryStore;
import io.casehub.neocortex.memory.MemoryDomain;
import io.casehub.neocortex.memory.Subject;
import io.casehub.neocortex.mindmap.InMemoryMindMapStore;
import io.casehub.neocortex.mindmap.MindMapQuery;
import io.casehub.neocortex.mindmap.MindMapStore;
import io.casehub.neocortex.mindmap.SubgraphTypes;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.nio.file.Files;
import java.nio.file.Path;

import static org.junit.jupiter.api.Assertions.*;

class BiomlCompilerTest {

    private MindMapStore mindMap;
    private CaseMemoryStore memory;
    private static final String TENANT = "test-tenant";

    @BeforeEach
    void setUp() {
        mindMap = new InMemoryMindMapStore();
        memory = new InMemoryMemoryStore();
    }

    @Test
    void compilesEntityToNode() throws Exception {
        var doc = BiomlParser.parse(loadFixture("sulivan-minimal.bioml"));
        var result = BiomlCompiler.compile(doc, mindMap, memory, TENANT);

        assertTrue(result.nodes() > 0);
        var node = mindMap.resolveNode("Bartholomew James Sulivan",
                null, TENANT);
        assertNotNull(node, "Entity node should exist");
    }

    @Test
    void compilesRelationshipToEdge() throws Exception {
        var doc = BiomlParser.parse(loadFixture("sulivan-minimal.bioml"));
        var result = BiomlCompiler.compile(doc, mindMap, memory, TENANT);

        assertTrue(result.edges() > 0);
    }

    @Test
    void compilesEventToExperienceMemory() throws Exception {
        var doc = BiomlParser.parse(loadFixture("sulivan-minimal.bioml"));
        var result = BiomlCompiler.compile(doc, mindMap, memory, TENANT);

        assertTrue(result.memories() > 0);
    }

    @Test
    void createsSubgraphs() throws Exception {
        var doc = BiomlParser.parse(loadFixture("sulivan-minimal.bioml"));
        BiomlCompiler.compile(doc, mindMap, memory, TENANT);

        var subgraphs = mindMap.listSubgraphs(TENANT);
        assertTrue(subgraphs.stream()
                .anyMatch(sg -> sg.type().equals(SubgraphTypes.PERSON)));
    }

    @Test
    void setsConfidenceOnNodes() throws Exception {
        var doc = BiomlParser.parse(loadFixture("sulivan-minimal.bioml"));
        BiomlCompiler.compile(doc, mindMap, memory, TENANT);

        var node = mindMap.resolveNode("Bartholomew James Sulivan",
                null, TENANT);
        assertNotNull(node);
        assertNotNull(node.confidence());
    }

    private String loadFixture(String name) throws Exception {
        return Files.readString(Path.of("src/test/resources/bioml/" + name));
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl generation-pipeline -Dtest=BiomlCompilerTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: compilation failure — `BiomlCompiler` doesn't exist

- [ ] **Step 3: Implement the compiler**

Create `BiomlCompiler.java`. The compiler walks the BiomlDocument tree and produces connectome entries:

```java
package io.casehub.neocortex.generation.bioml;

import io.casehub.neocortex.memory.CaseMemoryStore;
import io.casehub.neocortex.memory.MemoryDomain;
import io.casehub.neocortex.memory.MemoryInput;
import io.casehub.neocortex.memory.Subject;
import io.casehub.neocortex.mindmap.*;

import java.util.*;

public class BiomlCompiler {

    public record CompileResult(
        int nodes, int edges, int memories,
        Map<String, String> entityNodeIds
    ) {}

    public static CompileResult compile(
            BiomlDocument doc,
            MindMapStore mindMap,
            CaseMemoryStore memory,
            String tenantId) {
        // 1. Create subgraphs for each entity type
        // 2. Walk entities → create nodes with properties, PAD
        //    from computed overlay
        // 3. Walk relationships → create edges
        // 4. Walk events → create experience memories per
        //    participant with description as text
        // 5. Walk cognitive entries → create cognitive subgraph
        //    nodes with holds-X edges
        // Return counts and ID mapping
    }
}
```

Key mapping rules:
- `@entity` with `type: person` → node in PERSON subgraph, name = canonical
- `@entity` with `type: place` → node in PLACE subgraph
- `> friend-of darwin` → edge from source node to target node, type = `friend-of`
- `psych.computed.appraisal` → PAD values on the entity node (conduciveness maps to pleasure)
- `@event` → `MemoryInput` per participant, domain = `experience`, text = description + psych summary
- `@belief` → node in COGNITIVE subgraph, `cognitiveKind=belief`, `holds-belief` edge to holder
- `confidence: stated` → `Confidence.stated(1.0, Instant.now())`

- [ ] **Step 4: Run tests to verify they pass**

Run: `mvn test -pl generation-pipeline -Dtest=BiomlCompilerTest`
Expected: all 5 tests PASS

- [ ] **Step 5: Commit**

```bash
git add generation-pipeline/src/main/java/io/casehub/neocortex/generation/bioml/BiomlCompiler.java
git add generation-pipeline/src/test/java/io/casehub/neocortex/generation/bioml/BiomlCompilerTest.java
git commit -m "feat(bioml): compiler — BioML to MindMap nodes, edges, memories Refs #1391"
```

---

## Batch 3: LLM Generation Spike and Comparison

### Task 4: Generate BioML from Darwin inventory and compare with baselines

**Files:**
- Create: `generation-pipeline/src/test/java/io/casehub/neocortex/generation/bioml/DarwinBiomlSpikeTest.java`
- Create: `generation-pipeline/src/main/java/io/casehub/neocortex/generation/bioml/BiomlGenerator.java`

**Interfaces:**
- Consumes: `BiomlParser.parse()`, `BiomlCompiler.compile()`, `EntityFirstGenerator.INVENTORY_PROMPT`, `AgentProvider` for LLM invocation, `InMemoryMindMapStore`, `InMemoryMemoryStore`
- Produces: `BiomlGenerator.generateBioml(String inventoryJson, AgentProvider) → String` (raw BioML text). `DarwinBiomlSpikeTest` outputs comparison metrics to stdout and writes generated BioML to `biographies/darwin/darwin-beagle-sa.bioml`.

- [ ] **Step 1: Create BiomlGenerator with the generation prompt**

```java
package io.casehub.neocortex.generation.bioml;

import io.casehub.platform.agent.AgentEvent;
import io.casehub.platform.agent.AgentProvider;
import io.casehub.platform.agent.AgentSessionConfig;

import java.time.Duration;
import java.util.stream.Collectors;

public class BiomlGenerator {

    static final String BIOML_SYSTEM_PROMPT = """
            You are a cognitive model author. Given an entity inventory \
            (JSON) for a biographical subject, produce a BioML document \
            that captures entities, relationships, life events, and \
            psychological annotations.

            BioML format rules:
            - Indentation-based (2 spaces per level), no curly braces
            - @bioml header, @entity blocks, @period blocks, @event blocks
            - > for inline relationships (> friend-of target)
            - psych blocks with: felt, pattern, mechanism, behavioral, \
              contrast, trigger fields
            - @participant blocks within events for per-entity perspectives
            - Multi-line descriptions use continuation indentation
            - Focus on the specified period only
            - Every claim needs confidence: stated, inferred, or speculated
            - Include source: for provenance

            Respond with valid BioML only — no markdown fences, \
            no commentary.""";

    private final AgentProvider agentProvider;

    public BiomlGenerator(AgentProvider agentProvider) {
        this.agentProvider = agentProvider;
    }

    public String generateBioml(String inventoryJson, String period) {
        String userPrompt = "Generate BioML for the following entity "
                + "inventory, focusing on the " + period + " period.\n\n"
                + "Entity inventory:\n" + inventoryJson;
        // invoke LLM, return raw BioML text
    }
}
```

- [ ] **Step 2: Write the spike test**

```java
package io.casehub.neocortex.generation.bioml;

import com.fasterxml.jackson.databind.ObjectMapper;
import io.casehub.neocortex.memory.InMemoryMemoryStore;
import io.casehub.neocortex.mindmap.InMemoryMindMapStore;
import io.casehub.neocortex.mindmap.MindMapQuery;
import io.casehub.platform.agent.AgentProvider;
import io.casehub.platform.agent.claude.ClaudeAgentClient;
import io.casehub.platform.agent.claude.ClaudeAgentProperties;
import io.casehub.platform.agent.claude.ClaudeAgentProvider;
import org.junit.jupiter.api.Tag;
import org.junit.jupiter.api.Test;

import java.nio.file.Files;
import java.nio.file.Path;

import static org.junit.jupiter.api.Assumptions.assumeTrue;
import static org.junit.jupiter.api.Assertions.*;

@Tag("llm-eval")
class DarwinBiomlSpikeTest {

    @Test
    void generateAndCompileBioml() throws Exception {
        AgentProvider provider = createProviderOrSkip();
        assumeTrue(provider != null, "No Vertex credentials");

        // 1. Load Darwin inventory
        String inventory = Files.readString(
                Path.of("biographies/darwin/inventory-entity-focused.json"));

        // 2. Generate BioML
        var generator = new BiomlGenerator(provider);
        String bioml = generator.generateBioml(inventory,
                "Beagle South America (1832-1835)");
        assumeTrue(bioml != null, "LLM returned null");

        // 3. Save generated BioML
        Path biomlPath = Path.of(
                "biographies/darwin/darwin-beagle-sa.bioml");
        Files.writeString(biomlPath, bioml);

        // 4. Parse
        BiomlDocument doc = BiomlParser.parse(bioml);
        assertNotNull(doc.header());

        // 5. Compile
        var mindMap = new InMemoryMindMapStore();
        var memory = new InMemoryMemoryStore();
        var result = BiomlCompiler.compile(doc, mindMap, memory,
                "darwin-spike");

        // 6. Measure and compare
        System.out.println("\n=== BioML Spike Results ===");
        System.out.printf("Entities (BioML): %d%n", doc.entities().size());
        System.out.printf("Nodes compiled: %d%n", result.nodes());
        System.out.printf("Edges compiled: %d%n", result.edges());
        System.out.printf("Memories compiled: %d%n", result.memories());

        // 7. Load prose baseline for comparison
        Path baselinePath = Path.of(
                "biographies/darwin/quality-baseline.json");
        if (Files.exists(baselinePath)) {
            var baseline = new ObjectMapper().readTree(
                    Files.readString(baselinePath));
            int baselineNodes = baseline.has("totalNodes")
                    ? baseline.get("totalNodes").asInt() : 0;
            System.out.printf("Baseline nodes: %d%n", baselineNodes);
            System.out.printf("Coverage ratio: %.1f%%%n",
                    100.0 * result.nodes() / Math.max(1, baselineNodes));
        }

        // Assertions — BioML should produce meaningful output
        assertTrue(result.nodes() > 10,
                "Should compile at least 10 entity nodes");
        assertTrue(result.edges() > 5,
                "Should compile at least 5 relationship edges");
        assertTrue(result.memories() > 0,
                "Should compile at least 1 experience memory");
    }
}
```

- [ ] **Step 3: Run the spike** (requires Vertex credentials)

Run: `mvn test -pl generation-pipeline -Dtest=DarwinBiomlSpikeTest -Dgroups=llm-eval`
Expected: generates BioML, parses, compiles, prints comparison metrics

- [ ] **Step 4: Review the generated BioML file**

Read `biographies/darwin/darwin-beagle-sa.bioml` and verify:
- Format is valid (parser didn't error)
- Entities match the inventory
- Psych annotations are present and reasonable
- Events have participants with perspectives
- Cross-cutting `relates:` links exist

- [ ] **Step 5: Commit**

```bash
git add generation-pipeline/src/main/java/io/casehub/neocortex/generation/bioml/BiomlGenerator.java
git add generation-pipeline/src/test/java/io/casehub/neocortex/generation/bioml/DarwinBiomlSpikeTest.java
git add biographies/darwin/darwin-beagle-sa.bioml
git commit -m "spike(bioml): generate and compile BioML for Darwin Beagle SA Refs #1391"
```

---

## References

- `docs/specs/issue-1391-bioml/2026-12-15-bioml-design.md` — design spec
- `specs/issue-1388-entity-first-generation/decisions.md` — design decisions D1–D9
- `generation-pipeline/src/main/java/io/casehub/neocortex/generation/GenerationPipeline.java:30` — existing prose pipeline
- `generation-pipeline/src/main/java/io/casehub/neocortex/generation/EntityFirstGenerator.java:15` — inventory prompt
- `mindmap-api/src/main/java/io/casehub/neocortex/mindmap/NodeInput.java:10` — node creation record
- `mindmap-api/src/main/java/io/casehub/neocortex/mindmap/EdgeInput.java:10` — edge creation record
- `memory-api/src/main/java/io/casehub/neocortex/memory/MemoryInput.java:10` — memory creation record
- `biographies/darwin/inventory-entity-focused.json` — 330-entity inventory
- `biographies/darwin/quality-baseline.json` — engram quality baseline
- casehubio/neocortex#1391 — BioML issue
- casehubio/neocortex#1388 — entity-first generation
