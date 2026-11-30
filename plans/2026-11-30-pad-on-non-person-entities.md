# PAD on Non-Person Entities Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #548 — PAD on non-person entities — places, activities, concepts
**Issue group:** #548

**Goal:** Extend the MindMap extraction pipeline to extract and store PAD (pleasure/arousal/dominance) values on all entity types, not just persons.

**Architecture:** Add optional PAD fields to `ParsedEntity`, extend the LLM extraction prompt to request PAD when affect is inferable, and pass PAD values through `applyExtraction()` to `NodeInput` (new entities) and `NodeUpdate` (existing entities). The data model and downstream consumers already support PAD on any entity type.

**Tech Stack:** Java 21, Quarkus 3.32.2, JUnit 5, AssertJ, Mockito

## Global Constraints

- Java 21 source (Java 26 JVM)
- Build: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn clean install`
- Use `mvn` not `./mvnw`
- All commits reference #548

---

## Batch 1: ParsedEntity PAD + JSON Parser + Prompt + Apply

### Task 1: Add PAD fields to ParsedEntity and update ExtractionJsonParser

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/ParsedEntity.java`
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/ExtractionJsonParser.java:105-111`
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/ExtractionJsonParserTest.java`

**Interfaces:**
- Produces: `ParsedEntity(String name, String type, Map<String, String> properties, ConfidenceOrigin origin, Double pleasure, Double arousal, Double dominance)` — three new nullable fields

- [ ] **Step 1: Write a failing test for PAD extraction from JSON**

Add to `ExtractionJsonParserTest.java`:

```java
@Test
void parseEntityWithPad() {
    String json = """
        {
          "entities": [
            {"name": "La Casa Azul", "type": "PLACE", "properties": {},
             "confidence": "STATED",
             "pad": {"pleasure": 0.8, "arousal": 0.3, "dominance": 0.6}}
          ],
          "relationships": [], "contradictions": []
        }
        """;
    ParsedExtraction result = ExtractionJsonParser.parse(json);
    assertThat(result).isNotNull();
    assertThat(result.entities()).hasSize(1);
    var entity = result.entities().get(0);
    assertThat(entity.name()).isEqualTo("La Casa Azul");
    assertThat(entity.pleasure()).isEqualTo(0.8);
    assertThat(entity.arousal()).isEqualTo(0.3);
    assertThat(entity.dominance()).isEqualTo(0.6);
}

@Test
void parseEntityWithoutPad() {
    String json = """
        {
          "entities": [
            {"name": "Store", "type": "PLACE", "properties": {},
             "confidence": "STATED"}
          ],
          "relationships": [], "contradictions": []
        }
        """;
    ParsedExtraction result = ExtractionJsonParser.parse(json);
    assertThat(result).isNotNull();
    var entity = result.entities().get(0);
    assertThat(entity.pleasure()).isNull();
    assertThat(entity.arousal()).isNull();
    assertThat(entity.dominance()).isNull();
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=ExtractionJsonParserTest#parseEntityWithPad -Dsurefire.failIfNoSpecifiedTests=false`
Expected: Compilation failure — `ParsedEntity` doesn't have `pleasure()`/`arousal()`/`dominance()` accessors.

- [ ] **Step 3: Extend ParsedEntity with PAD fields**

Replace the entire `ParsedEntity.java`:

```java
package io.casehub.neocortex.mindmap.intelligence;

import io.casehub.neocortex.cognitive.ConfidenceOrigin;
import org.jspecify.annotations.Nullable;

import java.util.Map;

public record ParsedEntity(
    String name,
    String type,
    Map<String, String> properties,
    ConfidenceOrigin origin,
    @Nullable Double pleasure,
    @Nullable Double arousal,
    @Nullable Double dominance
) {}
```

- [ ] **Step 4: Fix all existing ParsedEntity construction sites**

Every existing call to `new ParsedEntity(name, type, props, origin)` now needs three extra `null` arguments. Find them:

1. `ExtractionJsonParser.parseEntity()` (line 105-111) — will be updated in step 5
2. Any test files that construct `ParsedEntity` directly — add `, null, null, null`

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn compile -pl mindmap-intelligence` to find all compilation errors and fix them.

- [ ] **Step 5: Add PAD extraction to ExtractionJsonParser.parseEntity()**

Add a helper method `extractDoubleFromObject` to `ExtractionJsonParser` that extracts a numeric value from a nested JSON object:

```java
static @Nullable Double extractDoubleFromObject(String obj, String objectKey, String fieldKey) {
    String search = "\"" + objectKey + "\"";
    int keyIdx = obj.indexOf(search);
    if (keyIdx < 0) return null;
    int colonIdx = obj.indexOf(':', keyIdx + search.length());
    if (colonIdx < 0) return null;
    int braceIdx = obj.indexOf('{', colonIdx);
    if (braceIdx < 0) return null;
    int depth = 0;
    int end = -1;
    boolean inStr = false;
    boolean esc = false;
    for (int i = braceIdx; i < obj.length(); i++) {
        char c = obj.charAt(i);
        if (esc) { esc = false; continue; }
        if (c == '\\' && inStr) { esc = true; continue; }
        if (c == '"') { inStr = !inStr; continue; }
        if (inStr) continue;
        if (c == '{') depth++;
        else if (c == '}') { depth--; if (depth == 0) { end = i; break; } }
    }
    if (end < 0) return null;
    String inner = obj.substring(braceIdx, end + 1);
    String value = extractString(inner, fieldKey);
    if (value == null) return null;
    try { return Double.parseDouble(value); }
    catch (NumberFormatException e) { return null; }
}
```

Update `parseEntity()`:

```java
private static ParsedEntity parseEntity(String obj) {
    String name = extractString(obj, "name");
    String type = extractString(obj, "type");
    ConfidenceOrigin confidence = parseConfidence(extractString(obj, "confidence"));
    Map<String, String> props = extractStringMap(obj, "properties");
    Double pleasure  = extractDoubleFromObject(obj, "pad", "pleasure");
    Double arousal   = extractDoubleFromObject(obj, "pad", "arousal");
    Double dominance = extractDoubleFromObject(obj, "pad", "dominance");
    return new ParsedEntity(name, type, props, confidence, pleasure, arousal, dominance);
}
```

- [ ] **Step 6: Run all ExtractionJsonParser tests**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=ExtractionJsonParserTest`
Expected: All tests PASS, including the two new PAD tests and all existing tests.

- [ ] **Step 7: Commit**

```bash
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/ParsedEntity.java \
        mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/ExtractionJsonParser.java \
        mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/ExtractionJsonParserTest.java
git commit -m "$(cat <<'EOF'
feat(mindmap-intelligence): add PAD fields to ParsedEntity and parser

ParsedEntity gains optional pleasure/arousal/dominance fields.
ExtractionJsonParser extracts the optional "pad" nested object
from entity JSON.

Refs #548

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
EOF
)"
```

### Task 2: Update extraction prompt and applyExtraction to pass PAD through

**Files:**
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/MindMapExtractor.java:51-89` (SYSTEM_PROMPT)
- Modify: `mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/MindMapExtractor.java:395-420` (applyExtraction)
- Modify: `mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/MindMapExtractorTest.java`

**Interfaces:**
- Consumes: `ParsedEntity.pleasure()`, `ParsedEntity.arousal()`, `ParsedEntity.dominance()` from Task 1
- Produces: PAD values on `NodeInput` for new entities and `NodeUpdate` for existing entities

- [ ] **Step 1: Write a failing test for PAD on new entity creation**

Add to `MindMapExtractorTest.java`. The test should construct a `ParsedExtraction` with a `ParsedEntity` that has PAD values, call `apply()`, then verify the created node has PAD values.

Look at how existing `MindMapExtractorTest` tests call `apply()` — follow the same pattern. The key assertion: after `apply()`, call `store.getNode(nodeId, tenantId)` and check `node.pleasure()`, `node.arousal()`, `node.dominance()`.

```java
@Test
void applySetsPadOnNewEntity() {
    var entity = new ParsedEntity("La Casa Azul", "PLACE", Map.of(),
                                   ConfidenceOrigin.STATED, 0.8, 0.3, 0.6);
    var extraction = new ParsedExtraction(List.of(entity), List.of(), List.of(), List.of());
    var result = extractor.apply(extraction, TENANT);

    assertThat(result.entities()).hasSize(1);
    var node = store.getNode(result.entities().get(0).nodeId(), TENANT);
    assertThat(node.pleasure()).isEqualTo(0.8);
    assertThat(node.arousal()).isEqualTo(0.3);
    assertThat(node.dominance()).isEqualTo(0.6);
}
```

- [ ] **Step 2: Write a failing test for PAD update on existing entity**

```java
@Test
void applyUpdatesPadOnExistingEntity() {
    // Create an entity without PAD first
    var initial = new ParsedEntity("Hospital", "PLACE", Map.of(),
                                    ConfidenceOrigin.STATED, null, null, null);
    extractor.apply(new ParsedExtraction(List.of(initial), List.of(), List.of(), List.of()), TENANT);

    // Re-mention with PAD
    var withPad = new ParsedEntity("Hospital", "PLACE", Map.of(),
                                    ConfidenceOrigin.STATED, -0.7, 0.6, -0.5);
    extractor.apply(new ParsedExtraction(List.of(withPad), List.of(), List.of(), List.of()), TENANT);

    var node = store.resolveNode("Hospital", null, TENANT);
    assertThat(node.pleasure()).isEqualTo(-0.7);
    assertThat(node.arousal()).isEqualTo(0.6);
    assertThat(node.dominance()).isEqualTo(-0.5);
}
```

- [ ] **Step 3: Write a failing test for null PAD not overwriting existing**

```java
@Test
void applyDoesNotOverwritePadWithNull() {
    // Create with PAD
    var initial = new ParsedEntity("Studio", "PLACE", Map.of(),
                                    ConfidenceOrigin.STATED, 0.9, 0.2, 0.7);
    extractor.apply(new ParsedExtraction(List.of(initial), List.of(), List.of(), List.of()), TENANT);

    // Re-mention without PAD (neutral context)
    var neutral = new ParsedEntity("Studio", "PLACE", Map.of(),
                                    ConfidenceOrigin.STATED, null, null, null);
    extractor.apply(new ParsedExtraction(List.of(neutral), List.of(), List.of(), List.of()), TENANT);

    var node = store.resolveNode("Studio", null, TENANT);
    assertThat(node.pleasure()).isEqualTo(0.9);
    assertThat(node.arousal()).isEqualTo(0.2);
    assertThat(node.dominance()).isEqualTo(0.7);
}
```

- [ ] **Step 4: Run tests to verify they fail**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=MindMapExtractorTest`
Expected: FAIL — PAD values are null because `applyExtraction` passes null to `NodeInput`.

- [ ] **Step 5: Update SYSTEM_PROMPT**

In `MindMapExtractor.java`, update the `SYSTEM_PROMPT` string. Add `pad` to the entity schema and add a rule.

In the entity schema section (around line 58), change:
```
"properties": {"key": "value"}, "confidence": "STATED|INFERRED|SPECULATED"}
```
to:
```
"properties": {"key": "value"}, "confidence": "STATED|INFERRED|SPECULATED", \
"pad": {"pleasure": 0.0, "arousal": 0.0, "dominance": 0.0}}
```

Add a new rule (before the final "Respond with valid JSON only" line, around line 88):
```
- For each entity, if the text conveys how the subject feels about it \
(affection, fear, admiration, discomfort, etc.), include "pad" with pleasure, \
arousal, and dominance in [-1, 1]. Omit "pad" for neutral mentions where \
no affect is expressed.
```

- [ ] **Step 6: Update applyExtraction — new entities**

In `MindMapExtractor.applyExtraction()`, change the `NodeInput` construction for new entities (around line 412-417):

```java
newNodeInputs.add(new NodeInput(
        pe.name(), sgId,
        biasedConfidence(pe.origin(), nodeBias, now),
        "llm-extraction", null, null, null, null,
        pe.pleasure(), pe.arousal(), pe.dominance(),
        nodeProps, principalId, null));
```

The only change: replace the three `null` values at positions 9-11 with `pe.pleasure()`, `pe.arousal()`, `pe.dominance()`.

- [ ] **Step 7: Update applyExtraction — existing entities**

In the existing entity branch (around line 403-409), update the `NodeUpdate` to include PAD:

```java
store.updateNode(existing.id(),
                 new NodeUpdate(null, null,
                                null, null, null, null, null, null,
                                pe.pleasure(), pe.arousal(), pe.dominance(),
                                updateProps, null), tenantId);
```

The only change: replace the three `null` values at positions 9-11 (which were `null, null, null` for pleasure/arousal/dominance) with `pe.pleasure()`, `pe.arousal()`, `pe.dominance()`. When `ParsedEntity` has null PAD (neutral mention), this passes null to `NodeUpdate`, which means "don't change."

- [ ] **Step 8: Run all MindMapExtractor tests**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence -Dtest=MindMapExtractorTest`
Expected: All tests PASS.

- [ ] **Step 9: Run full mindmap-intelligence test suite**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl mindmap-intelligence`
Expected: All tests PASS.

- [ ] **Step 10: Commit**

```bash
git add mindmap-intelligence/src/main/java/io/casehub/neocortex/mindmap/intelligence/MindMapExtractor.java \
        mindmap-intelligence/src/test/java/io/casehub/neocortex/mindmap/intelligence/MindMapExtractorTest.java
git commit -m "$(cat <<'EOF'
feat(mindmap-intelligence): extract and store PAD on all entity types

Extend extraction prompt to request optional PAD when affect is
inferable from text. applyExtraction passes PAD to NodeInput (new
entities) and NodeUpdate (existing entities). Null PAD (neutral
mentions) does not overwrite existing values.

Closes #548

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

## References

- [2026-11-30-pad-on-non-person-entities-design.md] — design spec this plan implements
- `ParsedEntity.java:7-12` — current record (no PAD)
- `ExtractionJsonParser.java:105-111` — parseEntity method
- `ExtractionJsonParser.java:202-221` — extractString helper (pattern for new extractor)
- `ExtractionJsonParser.java:252-305` — extractStringMap (pattern for nested object extraction)
- `MindMapExtractor.java:51-89` — SYSTEM_PROMPT
- `MindMapExtractor.java:412-417` — new entity NodeInput creation
- `MindMapExtractor.java:397-409` — existing entity NodeUpdate
- `NodeInput.java:19-21` — PAD fields already present
- `NodeUpdate.java:18-20` — PAD fields already present
- GitHub #548 — focal issue
- GitHub #538 — parent epic
