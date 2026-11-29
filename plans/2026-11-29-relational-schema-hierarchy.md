# RelationalSchema Power-Asymmetry Dimension Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #1065 — RelationalSchema roles carry no hierarchy (superior / subordinate)

**Goal:** Add a `powerAsymmetry` dimension to `RelationalSchema` so the `social_hierarchical` situational frame can use persistent relational context as a gain, paralleling how `social_collaborative` and `social_competitive` use relational trust.

**Architecture:** Add `powerAsymmetry` field (double, [-1,1]) to `RelationalSchema` record. Extend `SituationalEvidence` with the new field. Fix `computeRelational()` in `SituationalDetector` to dispatch on the config's `field` value instead of hardcoding trust. Wire the YAML config. Add inference to `RelationalSchemaEvolutionPhase` from CAPS input history.

**Tech Stack:** Java 21, Quarkus 3.32.2, JUnit 5

## Global Constraints

- All numeric scales: `double` in `[-1,1]` or `[0,1]` consistent with existing pipeline
- Storage: overlay node properties with `rel.` prefix
- YAML config: `situational-personality.yaml` in `cognition/src/main/resources/`
- Backward compatibility: `fromProperties()` defaults absent `rel.power-asymmetry` to `0.0` (peer)

---

## Batch 1: Data model + wiring (RelationalSchema → SituationalDetector → YAML)

### Task 1: Add powerAsymmetry to RelationalSchema

**Files:**
- Modify: `cognitive-index/src/main/java/io/casehub/neocortex/cognitive/index/RelationalSchema.java`
- Modify: `cognitive-index/src/test/java/io/casehub/neocortex/cognitive/index/RelationalSchemaTest.java`

**Interfaces:**
- Produces: `RelationalSchema(targetId, role, trust, intimacy, utility, powerAsymmetry, description)` — 7th field, `double` in `[-1,1]`

- [ ] **Step 1: Write failing tests for powerAsymmetry on RelationalSchema**

Add three tests to `RelationalSchemaTest.java`:

```java
@Test
void powerAsymmetryRoundTrips() {
    var schema = new RelationalSchema("target-1", "ally", 0.5, 0.3, 0.2, 0.7, null);
    var props = schema.toProperties();
    var restored = RelationalSchema.fromProperties(props);
    assertEquals(0.7, restored.powerAsymmetry(), 1e-9);
}

@Test
void fromPropertiesDefaultsPowerAsymmetryToZero() {
    var props = Map.of("rel.target-id", "t1", "rel.role", "stranger", "rel.trust", "0.0",
                       "rel.intimacy", "0.0", "rel.utility", "0.0");
    var schema = RelationalSchema.fromProperties(props);
    assertEquals(0.0, schema.powerAsymmetry(), 1e-9);
}

@Test
void powerAsymmetryClampedToRange() {
    var props = Map.of("rel.target-id", "t1", "rel.role", "stranger", "rel.trust", "0.0",
                       "rel.intimacy", "0.0", "rel.utility", "0.0", "rel.power-asymmetry", "2.5");
    var schema = RelationalSchema.fromProperties(props);
    assertEquals(1.0, schema.powerAsymmetry(), 1e-9);
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognitive-index -Dtest=RelationalSchemaTest -Dsurefire.failIfNoSpecifiedTests=false`

Expected: compilation failure — `powerAsymmetry` field does not exist yet.

- [ ] **Step 3: Add powerAsymmetry field to RelationalSchema record**

Modify the record definition (line 6) to add the 7th field between `utility` and `description`:

```java
public record RelationalSchema(
        String targetId,
        String role,
        double trust,
        double intimacy,
        double utility,
        double powerAsymmetry,
        String description
) {
```

Add validation in the compact constructor (after line 22):

```java
if (powerAsymmetry < -1.0 || powerAsymmetry > 1.0)
    throw new IllegalArgumentException("powerAsymmetry must be in [-1,1], got " + powerAsymmetry);
```

Add to `toProperties()` (after line 31):

```java
props.put(PREFIX + "power-asymmetry", String.valueOf(powerAsymmetry));
```

Add to `fromProperties()` (between utility and description parsing):

```java
clamp(parseDouble(props.get(PREFIX + "power-asymmetry"), 0.0), -1.0, 1.0),
```

- [ ] **Step 4: Fix all compilation errors from the new field**

Every call site constructing `RelationalSchema` needs the 7th argument. Use `ide_find_references` on the `RelationalSchema` constructor to find all call sites. Add `0.0` for `powerAsymmetry` at each one:

Key call sites to fix:
- `RelationalSchemaEvolutionPhase.updateSchema()` line 198
- `RelationalSchemaWriter.write()` — the helper that constructs schemas
- `CognitionCore.writeRelationalSchema()` — delegates to writer
- Test files: `RelationalSchemaEvolutionPhaseTest.java`, any test helpers

For each call site, insert `0.0` as the 6th positional argument (before `description`).

- [ ] **Step 5: Run tests to verify they pass**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognitive-index -Dtest=RelationalSchemaTest`

Expected: all RelationalSchema tests pass including the 3 new ones.

- [ ] **Step 6: Run full cognitive-index tests to verify no regressions**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognitive-index`

Expected: all tests pass.

- [ ] **Step 7: Commit**

```bash
git add cognitive-index/
git commit -m "feat(cognitive-index): add powerAsymmetry field to RelationalSchema

Refs #1065

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 2: Extend SituationalEvidence and generalize computeRelational

**Files:**
- Modify: `cognition/src/main/java/io/casehub/neocortex/cognition/situational/SituationalEvidence.java`
- Modify: `cognition/src/main/java/io/casehub/neocortex/cognition/situational/SituationalDetector.java`
- Modify: `cognition/src/main/resources/situational-personality.yaml`
- Modify: `cognition/src/test/java/io/casehub/neocortex/cognition/situational/SituationalDetectorTest.java`

**Interfaces:**
- Consumes: `RelationalSchema.powerAsymmetry()` from Task 1
- Produces: `SituationalEvidence.relationalPowerAsymmetry()`, `computeRelational()` dispatches on config `field`

- [ ] **Step 1: Write failing test for computeRelational with powerAsymmetry field**

Add to `SituationalDetectorTest.java`:

```java
@Test
void hierarchicalModeUsesRelationalPowerAsymmetry() {
    var evidence = SituationalEvidence.builder()
            .situationInputs(Map.of("power_asymmetry", 0.6))
            .interlocutor(0.0, 0.8)  // trust=0, power=0.8 (other is superior)
            .build();

    var result = detector.detect(evidence, DetectionResult.initial(), 1.0);

    assertTrue(result.intensity(SituationalMode.SOCIAL_HIERARCHICAL) > 0,
            "hierarchical intensity should be positive with high power asymmetry");
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=SituationalDetectorTest#hierarchicalModeUsesRelationalPowerAsymmetry`

Expected: compilation failure — `interlocutor(double, double)` does not exist.

- [ ] **Step 3: Add relationalPowerAsymmetry to SituationalEvidence**

Add field to the record (between `relationalTrust` and `hasInterlocutor`):

```java
double relationalPowerAsymmetry,
```

Update `empty()` to return `Double.NaN` for the new field:

```java
return new SituationalEvidence(Map.of(), Map.of(), Map.of(), Map.of(),
        0, 0, 0, Double.NaN, Double.NaN, false);
```

Add `powerAsymmetry` field to `Builder`:

```java
private double powerAsymmetry = Double.NaN;
```

Add overloaded `interlocutor` method to Builder:

```java
public Builder interlocutor(double trust, double powerAsymmetry) {
    this.trust = trust;
    this.powerAsymmetry = powerAsymmetry;
    this.hasInterlocutor = true;
    return this;
}
```

Update existing `interlocutor(double trust)` to pass `Double.NaN` for power:

```java
public Builder interlocutor(double trust) {
    this.trust = trust;
    this.powerAsymmetry = Double.NaN;
    this.hasInterlocutor = true;
    return this;
}
```

Update `build()`:

```java
return new SituationalEvidence(situationInputs, capsMediating, capsRest, secDimensions,
        pleasure, arousal, dominance, trust, powerAsymmetry, hasInterlocutor);
```

- [ ] **Step 4: Generalize computeRelational in SituationalDetector**

Replace lines 94-100 of `SituationalDetector.java`:

```java
private double computeRelational(ModeDetectionConfig modeConfig, SituationalEvidence evidence) {
    if (modeConfig.relational() == null) return 0;
    if (!evidence.hasInterlocutor()) return 0;
    double value = switch (modeConfig.relational().field()) {
        case "trust" -> evidence.relationalTrust();
        case "powerAsymmetry" -> evidence.relationalPowerAsymmetry();
        default -> Double.NaN;
    };
    if (Double.isNaN(value)) return 0;
    return Math.max(0, Math.min(1, modeConfig.relational().transform().apply(value)));
}
```

- [ ] **Step 5: Update situational-personality.yaml**

Change the `social_hierarchical` relational config from `none` to:

```yaml
    relational: {field: powerAsymmetry, transform: positive_part}
```

- [ ] **Step 6: Fix compilation errors in SituationalEvidence callers**

Use `ide_find_references` on `SituationalEvidence` constructor. The main caller is `SituationalPersonalityParticipant.buildEvidence()` — update to pass the power value:

In `buildEvidence()` (line 220-225), update the interlocutor block:

```java
if (context.targetAgentId() != null) {
    double trust = trustAccessor != null
            ? trustAccessor.trust(agentId, context.targetAgentId(), tenantId)
            : 0.0;
    double power = readPowerAsymmetry(agentId, context.targetAgentId(), tenantId);
    builder.interlocutor(trust, power);
}
```

Add a private helper method to `SituationalPersonalityParticipant`:

```java
private double readPowerAsymmetry(String agentId, String targetAgentId, String tenantId) {
    var store = this.mindMapStore;
    if (store == null) return 0.0;
    var overlays = store.search(
        io.casehub.neocortex.mindmap.MindMapQuery.of(tenantId, 1)
            .withType(io.casehub.neocortex.mindmap.SubgraphTypes.PERSON)
            .withTraits(java.util.Set.of("overlay")));
    for (var overlay : overlays) {
        if (agentId.equals(overlay.properties().get("agentId"))
                && targetAgentId.equals(io.casehub.neocortex.mindmap.OverlayRef.sharedNodeId(overlay))) {
            var schema = io.casehub.neocortex.cognitive.index.RelationalSchema.fromProperties(overlay.properties());
            return schema != null ? schema.powerAsymmetry() : 0.0;
        }
    }
    return 0.0;
}
```

- [ ] **Step 7: Run tests to verify they pass**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=SituationalDetectorTest`

Expected: all tests pass including the new one.

- [ ] **Step 8: Commit**

```bash
git add cognition/
git commit -m "feat(cognition): wire powerAsymmetry into situational detection pipeline

Extend SituationalEvidence with relationalPowerAsymmetry.
Generalize computeRelational() to dispatch on config field name.
Wire social_hierarchical to {field: powerAsymmetry, transform: positive_part}.

Refs #1065

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## Batch 2: Inference + integration

### Task 3: Infer powerAsymmetry from CAPS input history in RelationalSchemaEvolutionPhase

**Files:**
- Modify: `cognition/src/main/java/io/casehub/neocortex/cognition/relationship/RelationalSchemaEvolutionPhase.java`
- Modify: `cognition/src/test/java/io/casehub/neocortex/cognition/relationship/RelationalSchemaEvolutionPhaseTest.java`

**Interfaces:**
- Consumes: `RelationalSchema(... powerAsymmetry ...)` from Task 1
- Produces: power-asymmetry inference during consolidation ticks

- [ ] **Step 1: Write failing tests for power-asymmetry inference**

Add to `RelationalSchemaEvolutionPhaseTest.java`:

```java
@Test
void highPowerAsymmetryInputsShiftPowerPositive() {
    // Seed overlay with existing schema at power=0.0
    seedOverlay("observer", "target", "stranger", 0.0, 0.0);
    // Seed experience memories with high power_asymmetry CAPS input
    seedExperienceMemory("observer", "target", Map.of(
        "caps.input.power_asymmetry", "0.8",
        "caps.input.submission", "0.1"));

    phase.run(TENANT, List.of());

    var schema = readSchema("observer", "target");
    assertTrue(schema.powerAsymmetry() > 0.0,
        "power should shift positive with high power_asymmetry input");
}

@Test
void highSubmissionInputsShiftPowerNegative() {
    seedOverlay("observer", "target", "stranger", 0.0, 0.0);
    seedExperienceMemory("observer", "target", Map.of(
        "caps.input.power_asymmetry", "0.1",
        "caps.input.submission", "0.8"));

    phase.run(TENANT, List.of());

    var schema = readSchema("observer", "target");
    assertTrue(schema.powerAsymmetry() < 0.0,
        "power should shift negative with high submission input");
}

@Test
void noPowerInputsLeavePowerUnchanged() {
    seedOverlay("observer", "target", "stranger", 0.0, 0.5);
    // Seed memory without power-related attributes
    seedExperienceMemory("observer", "target", Map.of());

    phase.run(TENANT, List.of());

    var schema = readSchema("observer", "target");
    assertEquals(0.5, schema.powerAsymmetry(), 1e-9,
        "power should remain unchanged when no CAPS power inputs present");
}
```

Note: `seedOverlay` and `seedExperienceMemory` are test helpers — adapt to the existing test infrastructure in `RelationalSchemaEvolutionPhaseTest`. The `seedOverlay` helper must include `rel.power-asymmetry` in the overlay properties.

- [ ] **Step 2: Run tests to verify they fail**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=RelationalSchemaEvolutionPhaseTest#highPowerAsymmetryInputsShiftPowerPositive`

Expected: test fails — no power inference logic yet.

- [ ] **Step 3: Add power-asymmetry inference to updateSchema()**

In `RelationalSchemaEvolutionPhase.updateSchema()`, after the trust/intimacy/role computation (around line 196), add power-asymmetry inference:

```java
// Power-asymmetry inference from CAPS input history
double currentPower = existingSchema != null ? existingSchema.powerAsymmetry() : 0.0;
double newPower = computePowerAsymmetry(memories, currentPower, trustFormationRate);
```

Add a private method:

```java
private static double computePowerAsymmetry(List<Memory> memories,
                                             double currentPower,
                                             double alpha) {
    double powerSum = 0;
    int count = 0;
    for (var memory : memories) {
        Double powerInput = parseAttribute(memory, "caps.input.power_asymmetry");
        Double submissionInput = parseAttribute(memory, "caps.input.submission");
        if (powerInput == null && submissionInput == null) continue;
        double p = powerInput != null ? powerInput : 0.0;
        double s = submissionInput != null ? submissionInput : 0.0;
        powerSum += (p - s);
        count++;
    }
    if (count == 0) return currentPower;
    double signal = clamp(powerSum / count, -1.0, 1.0);
    return clamp(alpha * signal + (1.0 - alpha) * currentPower, -1.0, 1.0);
}

private static Double parseAttribute(Memory memory, String key) {
    var attrs = memory.attributes();
    if (attrs == null) return null;
    var val = attrs.get(key);
    if (val == null || val.isBlank()) return null;
    try { return Double.parseDouble(val); }
    catch (NumberFormatException e) { return null; }
}
```

Update the `RelationalSchema` construction to use `newPower`:

```java
var newSchema = new RelationalSchema(
    targetAgentId, newRole, newTrust, newIntimacy, currentUtility, newPower, currentDescription);
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=RelationalSchemaEvolutionPhaseTest`

Expected: all tests pass including the 3 new power-inference tests.

- [ ] **Step 5: Commit**

```bash
git add cognition/
git commit -m "feat(cognition): infer powerAsymmetry from CAPS input history

RelationalSchemaEvolutionPhase computes power-asymmetry delta from
per-interlocutor power_asymmetry and submission CAPS input activations
stored in experience memories. EMA-smoothed using trustFormationRate.

Refs #1065

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 4: End-to-end integration test

**Files:**
- Create: `cognition/src/test/java/io/casehub/neocortex/cognition/situational/PowerAsymmetryIntegrationTest.java`

**Interfaces:**
- Consumes: All changes from Tasks 1-3

- [ ] **Step 1: Write the integration test**

```java
package io.casehub.neocortex.cognition.situational;

import io.casehub.neocortex.cognitive.index.RelationalSchema;
import org.junit.jupiter.api.Test;

import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;

class PowerAsymmetryIntegrationTest {

    @Test
    void hierarchicalGainAmplifiesDetectionWithPowerRelationship() {
        // Load the real YAML config
        var config = SituationalPersonalityConfigLoader.loadFromClasspath();
        var detector = new SituationalDetector(config);

        // Scenario 1: interaction with known superior (power = 0.8)
        var withPower = SituationalEvidence.builder()
                .situationInputs(Map.of("power_asymmetry", 0.5, "controlled", 0.3))
                .interlocutor(0.0, 0.8)
                .mood(0.0, 0.3, -0.2)
                .build();
        var resultWithPower = detector.detect(withPower, DetectionResult.initial(), 1.0);

        // Scenario 2: same interaction without power relationship (power = 0.0)
        var withoutPower = SituationalEvidence.builder()
                .situationInputs(Map.of("power_asymmetry", 0.5, "controlled", 0.3))
                .interlocutor(0.0, 0.0)
                .mood(0.0, 0.3, -0.2)
                .build();
        var resultWithoutPower = detector.detect(withoutPower, DetectionResult.initial(), 1.0);

        double intensityWith = resultWithPower.intensity(SituationalMode.SOCIAL_HIERARCHICAL);
        double intensityWithout = resultWithoutPower.intensity(SituationalMode.SOCIAL_HIERARCHICAL);

        assertTrue(intensityWith > intensityWithout,
            "hierarchical intensity should be higher with established power relationship: "
            + intensityWith + " vs " + intensityWithout);
    }

    @Test
    void collaborativeAndCompetitiveGainsUnchanged() {
        var config = SituationalPersonalityConfigLoader.loadFromClasspath();
        var detector = new SituationalDetector(config);

        var evidence = SituationalEvidence.builder()
                .situationInputs(Map.of("cooperation", 0.6, "shared_goal", 0.5))
                .interlocutor(0.7, 0.0)
                .mood(0.3, 0.3, 0.0)
                .build();

        var result = detector.detect(evidence, DetectionResult.initial(), 1.0);

        // Collaborative should still use trust (positive_part of 0.7)
        assertTrue(result.intensity(SituationalMode.SOCIAL_COLLABORATIVE) > 0,
            "collaborative mode should still work via trust gain");
    }
}
```

- [ ] **Step 2: Run the integration test**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=PowerAsymmetryIntegrationTest`

Expected: all tests pass.

- [ ] **Step 3: Run the full cognition module tests**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition`

Expected: all tests pass — no regressions.

- [ ] **Step 4: Commit**

```bash
git add cognition/
git commit -m "test(cognition): end-to-end integration test for powerAsymmetry pipeline

Verifies hierarchical gain amplifies with established power relationship.
Verifies collaborative/competitive gains unchanged.

Closes #1065

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## References

- [2026-11-29-relational-schema-hierarchy-design.md] — design spec this plan implements
- [RelationalSchema.java:6-58] — data model record
- [SituationalEvidence.java:5-46] — evidence record
- [SituationalDetector.java:94-100] — hardcoded trust in computeRelational()
- [SituationalPersonalityParticipant.java:207-227] — evidence builder
- [RelationalSchemaEvolutionPhase.java:118-203] — updateSchema() consolidation logic
- [SocialContextInputComputer.java:36-39] — computePowerAsymmetry()
- [situational-personality.yaml] — mode detection config
- [GitHub #1065] — focal issue
- [GitHub #477] — original relational schema design
- [GitHub #712] — situational personality system
