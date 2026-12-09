# Inception Quality Scoring Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** `docs/specs/issue-1343-inception-quality-scoring/2026-12-09-inception-quality-scoring-design.md`
**Focal issue:** #1343 — Inception quality scoring + cross-subject comparison
**Issue group:** #1343

**Goal:** Build a mechanical quality scorer for inception connectomes that
scores 15 cognitive richness dimensions from live store instances and
supports cross-subject comparison across all 14 biographies.

**Architecture:** `ConnectomeScorer` holds 15 `ConnectomeDimension`
implementations, each querying `StoreContext` (MindMapStore +
CaseMemoryStore + CapsEngine) to count evidence and grade as
RICH/ADEQUATE/THIN/NONE. `ConnectomeComparison` orchestrates
inception + scoring across multiple subjects to produce a
`ComparisonMatrix`. All code lives in `cognition/world/scoring/`.

**Tech Stack:** Java 21, plain Java (no CDI), in-memory stores for tests

## Global Constraints

- Java 21 source, Java 26 JVM
- No CDI annotations — plain Java classes
- Reuse existing `StoreContext` from `cognition/world/review/`
- Memory attributes use kebab-case keys (e.g., `occ-emotions`, `sec-relevance`, `drive-impact`)
- PAD values are first-class fields on `Memory` (`pleasure()`, `arousal()`, `dominance()`)
- Sub-thought attributes use `SubThoughtAttributeKeys` constants
- All test classes use in-memory stores: `InMemoryMindMapStore`, `InMemoryMemoryStore`, `InMemoryCapsEngine`
- Commits reference `Refs #1343`

---

## Batch 1: Foundation — types, SPI, and first 5 dimensions

### Task 1: RichnessGrade enum + DimensionScore + ConnectomeReport + ConnectomeDimension SPI

**Files:**
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/RichnessGrade.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/DimensionScore.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ReportSummary.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ConnectomeReport.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ConnectomeDimension.java`
- Test: `cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/DimensionScoreTest.java`

**Interfaces:**
- Produces: `RichnessGrade { RICH, ADEQUATE, THIN, NONE }`, `DimensionScore(String dimension, RichnessGrade grade, int evidenceCount, int totalApplicable, double coveragePct, String detail)`, `ReportSummary(int rich, int adequate, int thin, int none, int total)`, `ConnectomeReport(String subject, int totalMemories, int totalNodes, int totalEdges, List<DimensionScore> dimensions, ReportSummary summary)`, `ConnectomeDimension { DimensionScore score(StoreContext ctx); }`

- [ ] **Step 1: Write failing test for DimensionScore record**

```java
package io.casehub.neocortex.cognition.world.scoring;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class DimensionScoreTest {

    @Test
    void dimensionScoreHoldsAllFields() {
        var score = new DimensionScore("affect", RichnessGrade.RICH, 80, 100, 0.80, "80/100 have PAD");
        assertEquals("affect", score.dimension());
        assertEquals(RichnessGrade.RICH, score.grade());
        assertEquals(80, score.evidenceCount());
        assertEquals(100, score.totalApplicable());
        assertEquals(0.80, score.coveragePct(), 0.001);
        assertEquals("80/100 have PAD", score.detail());
    }

    @Test
    void reportSummaryCountsGrades() {
        var summary = new ReportSummary(5, 4, 3, 2, 14);
        assertEquals(5, summary.rich());
        assertEquals(4, summary.adequate());
        assertEquals(3, summary.thin());
        assertEquals(2, summary.none());
        assertEquals(14, summary.total());
    }

    @Test
    void richnessGradeHasFourValues() {
        assertEquals(4, RichnessGrade.values().length);
        assertNotNull(RichnessGrade.RICH);
        assertNotNull(RichnessGrade.ADEQUATE);
        assertNotNull(RichnessGrade.THIN);
        assertNotNull(RichnessGrade.NONE);
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=DimensionScoreTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: compilation failure — classes don't exist

- [ ] **Step 3: Implement all foundation types**

`RichnessGrade.java`:
```java
package io.casehub.neocortex.cognition.world.scoring;

public enum RichnessGrade {
    RICH, ADEQUATE, THIN, NONE
}
```

`DimensionScore.java`:
```java
package io.casehub.neocortex.cognition.world.scoring;

public record DimensionScore(
    String dimension,
    RichnessGrade grade,
    int evidenceCount,
    int totalApplicable,
    double coveragePct,
    String detail
) {}
```

`ReportSummary.java`:
```java
package io.casehub.neocortex.cognition.world.scoring;

public record ReportSummary(int rich, int adequate, int thin, int none, int total) {}
```

`ConnectomeReport.java`:
```java
package io.casehub.neocortex.cognition.world.scoring;

import java.util.List;

public record ConnectomeReport(
    String subject,
    int totalMemories,
    int totalNodes,
    int totalEdges,
    List<DimensionScore> dimensions,
    ReportSummary summary
) {
    public ConnectomeReport {
        dimensions = List.copyOf(dimensions);
    }
}
```

`ConnectomeDimension.java`:
```java
package io.casehub.neocortex.cognition.world.scoring;

import io.casehub.neocortex.cognition.world.review.StoreContext;

@FunctionalInterface
public interface ConnectomeDimension {
    DimensionScore score(StoreContext ctx);
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=DimensionScoreTest`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/
git commit -m "feat(scoring): add foundation types — RichnessGrade, DimensionScore, ConnectomeReport, ConnectomeDimension SPI

Refs #1343

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 2: ScoringHelper utility + AffectDimension + OccEmotionsDimension + SecAppraisalDimension

**Files:**
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ScoringHelper.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/AffectDimension.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/OccEmotionsDimension.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/SecAppraisalDimension.java`
- Test: `cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/AffectDimensionsTest.java`

**Interfaces:**
- Consumes: `ConnectomeDimension`, `DimensionScore`, `RichnessGrade`, `StoreContext`
- Produces: `ScoringHelper.experienceMemories(StoreContext) → List<Memory>`, `ScoringHelper.grade(double pct, double richThresh, double adequateThresh) → RichnessGrade`, `ScoringHelper.gradeOrNone(int evidenceCount, double pct, double richThresh, double adequateThresh) → RichnessGrade`, `AffectDimension implements ConnectomeDimension`, `OccEmotionsDimension implements ConnectomeDimension`, `SecAppraisalDimension implements ConnectomeDimension`

- [ ] **Step 1: Write failing tests for all three dimensions**

```java
package io.casehub.neocortex.cognition.world.scoring;

import io.casehub.neocortex.caps.testing.InMemoryCapsEngine;
import io.casehub.neocortex.cognitive.Confidence;
import io.casehub.neocortex.cognitive.ConfidenceOrigin;
import io.casehub.neocortex.cognitive.index.CognitiveDefaultsRegistry;
import io.casehub.neocortex.cognition.world.review.StoreContext;
import io.casehub.neocortex.memory.CaseMemoryStore;
import io.casehub.neocortex.memory.MemoryDomain;
import io.casehub.neocortex.memory.MemoryInput;
import io.casehub.neocortex.memory.Subject;
import io.casehub.neocortex.memory.inmem.InMemoryMemoryStore;
import io.casehub.neocortex.mindmap.inmem.InMemoryMindMapStore;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;

class AffectDimensionsTest {

    private static final String TENANT = "test-tenant";
    private static final Subject SUBJECT = new Subject("agent", "test-agent");
    private static final MemoryDomain EXPERIENCE = new MemoryDomain("experience");

    private InMemoryMemoryStore memoryStore;
    private StoreContext ctx;

    @BeforeEach
    void setUp() {
        memoryStore = new InMemoryMemoryStore();
        var mindMapStore = new InMemoryMindMapStore();
        var capsEngine = new InMemoryCapsEngine();
        ctx = new StoreContext(mindMapStore, memoryStore, capsEngine,
                new CognitiveDefaultsRegistry(), TENANT);
    }

    private void storeExperience(String text, Map<String, String> attrs, Double pleasure,
                                  Double arousal, Double dominance) {
        var input = MemoryInput.of(SUBJECT, EXPERIENCE, TENANT, text)
                .withAttributes(attrs);
        if (pleasure != null) {
            input = input.withPad(pleasure, arousal, dominance);
        }
        memoryStore.store(input);
    }

    // --- Affect ---

    @Test
    void affectNoneWhenNoMemories() {
        var score = new AffectDimension().score(ctx);
        assertEquals(RichnessGrade.NONE, score.grade());
        assertEquals(0, score.evidenceCount());
    }

    @Test
    void affectRichWhenHighCoverage() {
        for (int i = 0; i < 10; i++) {
            storeExperience("memory " + i, Map.of(), 0.5, 0.3, 0.2);
        }
        var score = new AffectDimension().score(ctx);
        assertEquals(RichnessGrade.RICH, score.grade());
        assertEquals(10, score.evidenceCount());
    }

    @Test
    void affectThinWhenLowCoverage() {
        storeExperience("with PAD", Map.of(), 0.5, 0.3, 0.2);
        for (int i = 0; i < 9; i++) {
            storeExperience("no PAD " + i, Map.of(), 0.0, 0.0, 0.0);
        }
        var score = new AffectDimension().score(ctx);
        assertEquals(RichnessGrade.THIN, score.grade());
    }

    // --- OCC ---

    @Test
    void occNoneWhenNoAnnotations() {
        storeExperience("plain memory", Map.of(), 0.1, 0.0, 0.0);
        var score = new OccEmotionsDimension().score(ctx);
        assertEquals(RichnessGrade.NONE, score.grade());
    }

    @Test
    void occRichWhenManyTypes() {
        String[] types = {"joy", "distress", "hope", "fear", "pride", "shame",
                          "gratitude", "anger", "satisfaction", "disappointment"};
        for (int i = 0; i < 20; i++) {
            String occ = types[i % types.length] + ":0.80";
            storeExperience("memory " + i, Map.of("occ-emotions", occ), 0.1, 0.0, 0.0);
        }
        var score = new OccEmotionsDimension().score(ctx);
        assertEquals(RichnessGrade.RICH, score.grade());
    }

    // --- SEC ---

    @Test
    void secNoneWhenNoAnnotations() {
        storeExperience("plain memory", Map.of(), 0.1, 0.0, 0.0);
        var score = new SecAppraisalDimension().score(ctx);
        assertEquals(RichnessGrade.NONE, score.grade());
    }

    @Test
    void secRichWhenHighCoverage() {
        for (int i = 0; i < 10; i++) {
            storeExperience("memory " + i, Map.of(
                    "sec-relevance", "0.80",
                    "sec-novelty", "0.60",
                    "sec-urgency", "0.40"
            ), 0.1, 0.0, 0.0);
        }
        var score = new SecAppraisalDimension().score(ctx);
        assertEquals(RichnessGrade.RICH, score.grade());
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=AffectDimensionsTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: compilation failure

- [ ] **Step 3: Implement ScoringHelper + three dimensions**

`ScoringHelper.java` — shared utility for all dimensions:
```java
package io.casehub.neocortex.cognition.world.scoring;

import io.casehub.neocortex.cognition.world.review.StoreContext;
import io.casehub.neocortex.memory.Memory;
import io.casehub.neocortex.memory.MemoryScanRequest;

import java.util.ArrayList;
import java.util.List;

final class ScoringHelper {

    private ScoringHelper() {}

    static List<Memory> experienceMemories(StoreContext ctx) {
        var all = new ArrayList<Memory>();
        String cursor = null;
        int pageSize = 500;
        while (true) {
            var request = new MemoryScanRequest(ctx.tenantId(), "experience",
                    null, null, pageSize, cursor);
            var page = ctx.memory().scan(request);
            if (page.isEmpty()) break;
            all.addAll(page);
            cursor = page.getLast().memoryId();
            if (page.size() < pageSize) break;
        }
        return all;
    }

    static RichnessGrade grade(double pct, double richThresh, double adequateThresh) {
        if (pct >= richThresh) return RichnessGrade.RICH;
        if (pct >= adequateThresh) return RichnessGrade.ADEQUATE;
        return RichnessGrade.THIN;
    }

    static RichnessGrade gradeOrNone(int evidenceCount, double pct,
                                      double richThresh, double adequateThresh) {
        if (evidenceCount == 0) return RichnessGrade.NONE;
        return grade(pct, richThresh, adequateThresh);
    }
}
```

`AffectDimension.java`:
```java
package io.casehub.neocortex.cognition.world.scoring;

import io.casehub.neocortex.cognition.world.review.StoreContext;
import io.casehub.neocortex.memory.Memory;

final class AffectDimension implements ConnectomeDimension {

    @Override
    public DimensionScore score(StoreContext ctx) {
        var mems = ScoringHelper.experienceMemories(ctx);
        int total = mems.size();
        if (total == 0) {
            return new DimensionScore("affect", RichnessGrade.NONE, 0, 0, 0.0,
                    "No experience memories");
        }
        int count = 0;
        for (Memory m : mems) {
            double p = m.pleasure() != null ? Math.abs(m.pleasure()) : 0;
            double a = m.arousal() != null ? Math.abs(m.arousal()) : 0;
            double d = m.dominance() != null ? Math.abs(m.dominance()) : 0;
            if (p > 0.1 || a > 0.1 || d > 0.1) count++;
        }
        double pct = (double) count / total;
        return new DimensionScore("affect", ScoringHelper.gradeOrNone(count, pct, 0.60, 0.30),
                count, total, pct,
                count + "/" + total + " experience memories have non-trivial PAD");
    }
}
```

`OccEmotionsDimension.java`:
```java
package io.casehub.neocortex.cognition.world.scoring;

import io.casehub.neocortex.cognition.world.review.StoreContext;
import io.casehub.neocortex.memory.Memory;

import java.util.HashSet;

final class OccEmotionsDimension implements ConnectomeDimension {

    @Override
    public DimensionScore score(StoreContext ctx) {
        var mems = ScoringHelper.experienceMemories(ctx);
        int total = mems.size();
        if (total == 0) {
            return new DimensionScore("occ_emotions", RichnessGrade.NONE, 0, 0, 0.0,
                    "No experience memories");
        }
        var typesSeen = new HashSet<String>();
        int memsWithOcc = 0;
        for (Memory m : mems) {
            String occ = m.attributes().get("occ-emotions");
            if (occ != null && !occ.isBlank()) {
                memsWithOcc++;
                for (String entry : occ.split(",")) {
                    String type = entry.contains(":") ? entry.substring(0, entry.indexOf(':')) : entry;
                    if (!type.isBlank()) typesSeen.add(type.strip());
                }
            }
        }
        int typeCount = typesSeen.size();
        double coverage = (double) memsWithOcc / total;
        RichnessGrade grade;
        if (memsWithOcc == 0) {
            grade = RichnessGrade.NONE;
        } else if (typeCount >= 10 && coverage >= 0.50) {
            grade = RichnessGrade.RICH;
        } else if (typeCount >= 5 && coverage >= 0.25) {
            grade = RichnessGrade.ADEQUATE;
        } else {
            grade = RichnessGrade.THIN;
        }
        return new DimensionScore("occ_emotions", grade, typeCount, total, coverage,
                typeCount + " distinct OCC types across " + memsWithOcc + "/" + total + " memories");
    }
}
```

`SecAppraisalDimension.java`:
```java
package io.casehub.neocortex.cognition.world.scoring;

import io.casehub.neocortex.cognition.world.review.StoreContext;
import io.casehub.neocortex.memory.Memory;

final class SecAppraisalDimension implements ConnectomeDimension {

    @Override
    public DimensionScore score(StoreContext ctx) {
        var mems = ScoringHelper.experienceMemories(ctx);
        int total = mems.size();
        if (total == 0) {
            return new DimensionScore("sec_appraisal", RichnessGrade.NONE, 0, 0, 0.0,
                    "No experience memories");
        }
        int count = 0;
        for (Memory m : mems) {
            int secFields = 0;
            for (String key : m.attributes().keySet()) {
                if (key.startsWith("sec-")) secFields++;
            }
            if (secFields >= 3) count++;
        }
        double pct = (double) count / total;
        return new DimensionScore("sec_appraisal", ScoringHelper.gradeOrNone(count, pct, 0.60, 0.30),
                count, total, pct,
                count + "/" + total + " experience memories have SEC appraisal");
    }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=AffectDimensionsTest`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/
git commit -m "feat(scoring): add ScoringHelper + affect, OCC, SEC dimensions

Refs #1343

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 3: ActionTendenciesDimension + DriveImpactDimension

**Files:**
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ActionTendenciesDimension.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/DriveImpactDimension.java`
- Test: `cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/MotivationDimensionsTest.java`

**Interfaces:**
- Consumes: `ConnectomeDimension`, `ScoringHelper`, `StoreContext`
- Produces: `ActionTendenciesDimension implements ConnectomeDimension`, `DriveImpactDimension implements ConnectomeDimension`

- [ ] **Step 1: Write failing tests**

```java
package io.casehub.neocortex.cognition.world.scoring;

import io.casehub.neocortex.caps.testing.InMemoryCapsEngine;
import io.casehub.neocortex.cognitive.index.CognitiveDefaultsRegistry;
import io.casehub.neocortex.cognition.world.review.StoreContext;
import io.casehub.neocortex.memory.MemoryDomain;
import io.casehub.neocortex.memory.MemoryInput;
import io.casehub.neocortex.memory.Subject;
import io.casehub.neocortex.memory.inmem.InMemoryMemoryStore;
import io.casehub.neocortex.mindmap.inmem.InMemoryMindMapStore;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;

class MotivationDimensionsTest {

    private static final String TENANT = "test-tenant";
    private static final Subject SUBJECT = new Subject("agent", "test-agent");
    private static final MemoryDomain EXPERIENCE = new MemoryDomain("experience");

    private InMemoryMemoryStore memoryStore;
    private StoreContext ctx;

    @BeforeEach
    void setUp() {
        memoryStore = new InMemoryMemoryStore();
        ctx = new StoreContext(new InMemoryMindMapStore(), memoryStore,
                new InMemoryCapsEngine(), new CognitiveDefaultsRegistry(), TENANT);
    }

    @Test
    void actionTendenciesNoneWhenNoAnnotations() {
        memoryStore.store(MemoryInput.of(SUBJECT, EXPERIENCE, TENANT, "plain").withPad(0.1, 0.0, 0.0));
        assertEquals(RichnessGrade.NONE, new ActionTendenciesDimension().score(ctx).grade());
    }

    @Test
    void actionTendenciesRichWhenHighCoverage() {
        String[] types = {"approach", "avoidance", "agonistic", "being-with"};
        for (int i = 0; i < 10; i++) {
            String tendencies = types[i % types.length] + ":0.50," + types[(i + 1) % types.length] + ":0.30";
            memoryStore.store(MemoryInput.of(SUBJECT, EXPERIENCE, TENANT, "mem " + i)
                    .withAttributes(Map.of("action-tendencies", tendencies)).withPad(0.1, 0.0, 0.0));
        }
        var score = new ActionTendenciesDimension().score(ctx);
        assertEquals(RichnessGrade.RICH, score.grade());
    }

    @Test
    void driveImpactNoneWhenNoAnnotations() {
        memoryStore.store(MemoryInput.of(SUBJECT, EXPERIENCE, TENANT, "plain").withPad(0.1, 0.0, 0.0));
        assertEquals(RichnessGrade.NONE, new DriveImpactDimension().score(ctx).grade());
    }

    @Test
    void driveImpactRichWhenHighCoverage() {
        for (int i = 0; i < 10; i++) {
            memoryStore.store(MemoryInput.of(SUBJECT, EXPERIENCE, TENANT, "mem " + i)
                    .withAttributes(Map.of("drive-impact", "curiosity:0.50,competence:0.30,affiliation:0.20"))
                    .withPad(0.1, 0.0, 0.0));
        }
        var score = new DriveImpactDimension().score(ctx);
        assertEquals(RichnessGrade.RICH, score.grade());
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=MotivationDimensionsTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: compilation failure

- [ ] **Step 3: Implement ActionTendenciesDimension and DriveImpactDimension**

`ActionTendenciesDimension.java` — parses `action-tendencies` attribute (comma-separated `type:intensity`), counts memories with any intensity > 0.2 and collects distinct types. RICH: ≥60% + ≥4 types, ADEQUATE: ≥30% + ≥2 types.

`DriveImpactDimension.java` — parses `drive-impact` attribute (comma-separated `axis:value`), counts memories with ≥3 axes where abs(value) > 0.1. RICH: ≥60%, ADEQUATE: ≥30%.

Both follow the same pattern as the Python scorers, adapted to parse the comma-separated attribute format from `MemoryImportPhase.buildActionTendencies()` and `buildDriveImpact()`.

- [ ] **Step 4: Run test to verify it passes**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=MotivationDimensionsTest`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/
git commit -m "feat(scoring): add action tendencies + drive impact dimensions

Refs #1343

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## Batch 2: Remaining 10 dimensions

### Task 4: CapsInputsDimension + GoalSystemDimension + RelationshipsDimension

**Files:**
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/CapsInputsDimension.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/GoalSystemDimension.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/RelationshipsDimension.java`
- Test: `cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/StructuralDimensionsTest.java`

**Interfaces:**
- Consumes: `ConnectomeDimension`, `ScoringHelper`, `StoreContext`, `MindMapQuery`, `SubgraphTypes`
- Produces: `CapsInputsDimension implements ConnectomeDimension`, `GoalSystemDimension implements ConnectomeDimension`, `RelationshipsDimension implements ConnectomeDimension`

- [ ] **Step 1: Write failing tests**

Tests follow the same pattern as Task 2. Each dimension is tested at NONE, RICH, and boundary levels.

`CapsInputsDimension` — parses `caps-inputs` attribute, counts memories with ≥3 active fields > 0.3, collects distinct field names. RICH: ≥50% + ≥5 fields, ADEQUATE: ≥25% + ≥3 fields.

`GoalSystemDimension` — queries MindMap for GOAL subgraph nodes via `MindMapQuery.of(tenantId, 1000).withType("goal")`, counts goals. Checks memories for `goal-impacts` attribute. RICH: ≥15 goals + ≥50% memory coverage + ≥2 distinct statuses, ADEQUATE: ≥5 goals + ≥25%.

`RelationshipsDimension` — queries MindMap for PERSON subgraph nodes, queries memory store for relationship-domain memories via `MemoryScanRequest(tenantId, "relationship", ...)`, checks entity enrichments for BDI data via reflection-domain memories with `relationship_bdi` attribute. RICH: ≥5 persons + ≥10 rel mems + ≥3 BDI.

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=StructuralDimensionsTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: compilation failure

- [ ] **Step 3: Implement three dimensions**

Each follows the pattern from the Python scorer, querying MindMapStore for node counts (via `MindMapQuery`) and CaseMemoryStore for memory attributes (via `MemoryScanRequest`).

- [ ] **Step 4: Run test to verify it passes**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=StructuralDimensionsTest`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/
git commit -m "feat(scoring): add CAPS inputs, goal system, relationships dimensions

Refs #1343

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 5: CognitiveDistortionsDimension + SubThoughtsDimension + HabituationDimension

**Files:**
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/CognitiveDistortionsDimension.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/SubThoughtsDimension.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/HabituationDimension.java`
- Test: `cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/CognitiveDimensionsTest.java`

**Interfaces:**
- Consumes: `ConnectomeDimension`, `ScoringHelper`, `StoreContext`, `SubThoughtAttributeKeys`
- Produces: `CognitiveDistortionsDimension implements ConnectomeDimension`, `SubThoughtsDimension implements ConnectomeDimension`, `HabituationDimension implements ConnectomeDimension`

- [ ] **Step 1: Write failing tests**

`CognitiveDistortionsDimension` — parses `cognitive-distortions` attribute (comma-separated types, optionally with `:strength`). Skips `none_present`. RICH: ≥5 types + ≥30%, ADEQUATE: ≥3 types + ≥15%.

`SubThoughtsDimension` — uses `SubThoughtAttributeKeys.COUNT` and `SubThoughtAttributeKeys.type(i)` to read sub-thought data. Counts memories with ≥3 distinct sub-thought types. RICH: ≥60% + ≥5 types, ADEQUATE: ≥30% + ≥3 types.

`HabituationDimension` — reads `habituation-novelty` attribute. Counts novel/familiar/habituated. RICH: trajectory + variety + ≥50%, ADEQUATE: (≥1 habituated or ≥3 familiar) + ≥30%.

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=CognitiveDimensionsTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: compilation failure

- [ ] **Step 3: Implement three dimensions**

- [ ] **Step 4: Run test to verify it passes**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=CognitiveDimensionsTest`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/
git commit -m "feat(scoring): add cognitive distortions, sub-thoughts, habituation dimensions

Refs #1343

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 6: MoralReasoningDimension + DefenseMechanismsDimension + TheoryOfMindDimension + CulturalContextDimension

**Files:**
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/MoralReasoningDimension.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/DefenseMechanismsDimension.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/TheoryOfMindDimension.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/CulturalContextDimension.java`
- Test: `cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/TextDimensionsTest.java`

**Interfaces:**
- Consumes: `ConnectomeDimension`, `ScoringHelper`, `StoreContext`, `MindMapQuery`
- Produces: `MoralReasoningDimension implements ConnectomeDimension`, `DefenseMechanismsDimension implements ConnectomeDimension`, `TheoryOfMindDimension implements ConnectomeDimension`, `CulturalContextDimension implements ConnectomeDimension`

- [ ] **Step 1: Write failing tests**

These four dimensions combine structured attribute checks with keyword detection in memory text. The keyword lists are ported verbatim from the Python scorer (`_MORAL_KEYWORDS`, `_DEFENSE_KEYWORDS`, `_TOM_KEYWORDS`, `_CULTURAL_KEYWORDS`).

`MoralReasoningDimension` — checks `moral-reasoning` attribute (JSON string) for structured data, counts foundations. Falls back to keyword search in memory text. RICH: ≥8 structured + ≥3 foundations, or ≥10 hits + ≥15%. ADEQUATE: ≥3 structured + ≥2 foundations, or ≥4 hits.

`DefenseMechanismsDimension` — checks `defense-mechanisms` attribute (JSON string). Also searches memory text and sub-thought text for defense keywords. RICH: ≥5 structured + ≥3 types, or ≥8 hits. ADEQUATE: ≥2 structured + ≥2 types, or ≥3 hits.

`TheoryOfMindDimension` — checks `theory_of_mind` structured memories + reflection-domain memories with BDI data + keyword hits. RICH: ≥8 structured + ≥3 targets, or ≥5 entities + ≥5 BDI. ADEQUATE: ≥3 structured, or ≥2 entities, or ≥3 BDI, or ≥5 keywords.

`CulturalContextDimension` — checks `cultural-context` attribute + keyword hits + concept/organisation nodes from MindMap. RICH: ≥10 structured + ≥3 stances, or ≥15 keywords + ≥5 nodes. ADEQUATE: ≥4 structured + ≥2 stances, or ≥5 keywords + ≥2 nodes.

Add a `ScoringHelper.keywordCount(List<String> texts, List<String> keywords)` method — port of Python's `_keyword_count()`.

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=TextDimensionsTest -Dsurefire.failIfNoSpecifiedTests=false`

- [ ] **Step 3: Implement four dimensions + keywordCount helper**

- [ ] **Step 4: Run test to verify it passes**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=TextDimensionsTest`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/
git commit -m "feat(scoring): add moral, defense, ToM, cultural dimensions with keyword search

Refs #1343

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## Batch 3: ConnectomeScorer + comparison + integration test

### Task 7: ConnectomeScorer composition root

**Files:**
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ConnectomeScorer.java`
- Test: `cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/ConnectomeScorerTest.java`

**Interfaces:**
- Consumes: All 15 `ConnectomeDimension` implementations, `StoreContext`, `MindMapQuery`
- Produces: `ConnectomeScorer { ConnectomeReport score(StoreContext ctx) }`

- [ ] **Step 1: Write failing test**

```java
package io.casehub.neocortex.cognition.world.scoring;

import io.casehub.neocortex.caps.testing.InMemoryCapsEngine;
import io.casehub.neocortex.cognitive.index.CognitiveDefaultsRegistry;
import io.casehub.neocortex.cognition.world.review.StoreContext;
import io.casehub.neocortex.memory.MemoryDomain;
import io.casehub.neocortex.memory.MemoryInput;
import io.casehub.neocortex.memory.Subject;
import io.casehub.neocortex.memory.inmem.InMemoryMemoryStore;
import io.casehub.neocortex.mindmap.inmem.InMemoryMindMapStore;
import org.junit.jupiter.api.Test;

import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;

class ConnectomeScorerTest {

    private static final String TENANT = "test-tenant";
    private static final Subject SUBJECT = new Subject("agent", "test-agent");

    @Test
    void scorerReturnsReportWith15Dimensions() {
        var memoryStore = new InMemoryMemoryStore();
        var mindMapStore = new InMemoryMindMapStore();
        var ctx = new StoreContext(mindMapStore, memoryStore, new InMemoryCapsEngine(),
                new CognitiveDefaultsRegistry(), TENANT);

        memoryStore.store(MemoryInput.of(SUBJECT, new MemoryDomain("experience"), TENANT, "test memory")
                .withPad(0.5, 0.3, 0.2).withAttributes(Map.of("occ-emotions", "joy:0.80")));

        var scorer = new ConnectomeScorer();
        var report = scorer.score(ctx);

        assertEquals(15, report.dimensions().size());
        assertNotNull(report.summary());
        assertEquals(15, report.summary().total());
        assertEquals(1, report.totalMemories());
    }

    @Test
    void emptyStoresAllNone() {
        var ctx = new StoreContext(new InMemoryMindMapStore(), new InMemoryMemoryStore(),
                new InMemoryCapsEngine(), new CognitiveDefaultsRegistry(), TENANT);
        var report = new ConnectomeScorer().score(ctx);
        assertEquals(15, report.summary().none());
        assertEquals(0, report.summary().rich());
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=ConnectomeScorerTest -Dsurefire.failIfNoSpecifiedTests=false`

- [ ] **Step 3: Implement ConnectomeScorer**

```java
package io.casehub.neocortex.cognition.world.scoring;

import io.casehub.neocortex.cognition.world.review.StoreContext;
import io.casehub.neocortex.memory.MemoryScanRequest;
import io.casehub.neocortex.mindmap.MindMapQuery;

import java.util.List;

public final class ConnectomeScorer {

    private static final List<ConnectomeDimension> DIMENSIONS = List.of(
            new AffectDimension(),
            new OccEmotionsDimension(),
            new SecAppraisalDimension(),
            new ActionTendenciesDimension(),
            new DriveImpactDimension(),
            new CapsInputsDimension(),
            new GoalSystemDimension(),
            new RelationshipsDimension(),
            new CognitiveDistortionsDimension(),
            new MoralReasoningDimension(),
            new DefenseMechanismsDimension(),
            new TheoryOfMindDimension(),
            new CulturalContextDimension(),
            new SubThoughtsDimension(),
            new HabituationDimension()
    );

    public ConnectomeReport score(StoreContext ctx) {
        int totalMemories = ctx.memory().scan(
                new MemoryScanRequest(ctx.tenantId(), null, null, null, Integer.MAX_VALUE, null)).size();
        int totalNodes = ctx.mindMap().search(MindMapQuery.of(ctx.tenantId(), Integer.MAX_VALUE)).size();
        int totalEdges = 0;
        for (var node : ctx.mindMap().search(MindMapQuery.of(ctx.tenantId(), Integer.MAX_VALUE))) {
            totalEdges += ctx.mindMap().getEdges(node.id(), ctx.tenantId()).size();
        }
        totalEdges /= 2; // each edge counted from both endpoints

        var scores = DIMENSIONS.stream().map(d -> d.score(ctx)).toList();

        int rich = 0, adequate = 0, thin = 0, none = 0;
        for (var s : scores) {
            switch (s.grade()) {
                case RICH -> rich++;
                case ADEQUATE -> adequate++;
                case THIN -> thin++;
                case NONE -> none++;
            }
        }

        String subject = "unknown";
        return new ConnectomeReport(subject, totalMemories, totalNodes, totalEdges,
                scores, new ReportSummary(rich, adequate, thin, none, scores.size()));
    }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=ConnectomeScorerTest`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/
git commit -m "feat(scoring): add ConnectomeScorer composition root with 15 dimensions

Refs #1343

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 8: ConnectomeComparison + ComparisonMatrix + integration test

**Files:**
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ComparisonMatrix.java`
- Create: `cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ConnectomeComparison.java`
- Test: `cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/ConnectomeComparisonTest.java`

**Interfaces:**
- Consumes: `ConnectomeScorer`, `InceptionPipeline`, `ConnectomeReport`, `StoreContext`, `InMemoryMindMapStore`, `InMemoryMemoryStore`, `InMemoryCapsEngine`, `CognitiveDefaultsRegistry`, `ImportConfig`
- Produces: `ComparisonMatrix(List<String> subjects, List<String> dimensions, Map<String, ConnectomeReport> reports, List<String> noneColumns, List<String> thinColumns, Map<String, ReportSummary> perSubjectSummary)`, `ConnectomeComparison { ComparisonMatrix compare(List<Path> engramPaths, CognitiveDefaultsRegistry registry) }`

- [ ] **Step 1: Write failing test**

```java
package io.casehub.neocortex.cognition.world.scoring;

import io.casehub.neocortex.cognitive.index.CognitiveDefaultsRegistry;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.condition.EnabledIfSystemProperty;

import java.nio.file.Files;
import java.nio.file.Path;
import java.util.stream.Stream;

import static org.junit.jupiter.api.Assertions.*;

class ConnectomeComparisonTest {

    @Test
    @EnabledIfSystemProperty(named = "biographies.dir", matches = ".+")
    void compareAllSubjects() throws Exception {
        var bioDir = Path.of(System.getProperty("biographies.dir"));
        var engramPaths = new java.util.ArrayList<Path>();
        try (Stream<Path> dirs = Files.list(bioDir)) {
            dirs.filter(Files::isDirectory)
                    .map(d -> d.resolve("engram.json"))
                    .filter(Files::exists)
                    .sorted()
                    .forEach(engramPaths::add);
        }

        assertFalse(engramPaths.isEmpty(), "No engrams found in " + bioDir);

        var registry = new CognitiveDefaultsRegistry();
        var matrix = ConnectomeComparison.compare(engramPaths, registry);

        assertEquals(engramPaths.size(), matrix.subjects().size());
        assertEquals(15, matrix.dimensions().size());

        // Print matrix for visibility
        ConnectomeComparison.printMatrix(matrix);

        // No corpus-wide NONE columns expected
        assertTrue(matrix.noneColumns().isEmpty(),
                "Corpus-wide NONE columns: " + matrix.noneColumns());
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=ConnectomeComparisonTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: compilation failure

- [ ] **Step 3: Implement ComparisonMatrix and ConnectomeComparison**

`ComparisonMatrix.java`:
```java
package io.casehub.neocortex.cognition.world.scoring;

import java.util.List;
import java.util.Map;

public record ComparisonMatrix(
    List<String> subjects,
    List<String> dimensions,
    Map<String, ConnectomeReport> reports,
    List<String> noneColumns,
    List<String> thinColumns,
    Map<String, ReportSummary> perSubjectSummary
) {
    public ComparisonMatrix {
        subjects = List.copyOf(subjects);
        dimensions = List.copyOf(dimensions);
        reports = Map.copyOf(reports);
        noneColumns = List.copyOf(noneColumns);
        thinColumns = List.copyOf(thinColumns);
        perSubjectSummary = Map.copyOf(perSubjectSummary);
    }
}
```

`ConnectomeComparison.java` — for each engram: creates fresh in-memory stores, runs `InceptionPipeline.incept()`, runs `ConnectomeScorer.score()`, collects into matrix. Includes `printMatrix(ComparisonMatrix)` for console output matching the Python format. Computes `noneColumns` (dimensions NONE for all subjects) and `thinColumns` (dimensions THIN or worse for all subjects).

- [ ] **Step 4: Run unit test (non-integration)**

Create a small unit test that uses a synthetic engram to verify `ConnectomeComparison` wiring without real biographies:

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=ConnectomeComparisonTest`
Expected: PASS (the `@EnabledIfSystemProperty` test is skipped without the property)

- [ ] **Step 5: Run full integration test with all 14 subjects**

Run: `JAVA_HOME=$(/usr/libexec/java_home -v 26) mvn test -pl cognition -Dtest=ConnectomeComparisonTest -Dbiographies.dir=/Users/mdproctor/claude/casehub/slots/230/neocortex/biographies`

This runs all 14 engrams through inception + scoring and prints the comparison matrix. Verify no corpus-wide NONE columns.

- [ ] **Step 6: Commit**

```bash
git add cognition/src/main/java/io/casehub/neocortex/cognition/world/scoring/ cognition/src/test/java/io/casehub/neocortex/cognition/world/scoring/
git commit -m "feat(scoring): add ConnectomeComparison with cross-subject matrix

Refs #1343

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 9: Create follow-up issue for Python NONE grade parity

**Files:** None — GitHub issue only

**Interfaces:** None

- [ ] **Step 1: Create GitHub issue**

```bash
gh issue create --repo casehubio/neocortex --title "Add NONE grade to dimensional_richness.py for Java/Python parity" --body "$(cat <<'BODY'
## Summary

Add `NONE` grade to the Python dimensional richness scorer to match the
Java ConnectomeScorer's four-tier scale (RICH/ADEQUATE/THIN/NONE).

## What to change

- `biographies/scripts/dimensional_richness.py`: add NONE_THRESHOLD constant,
  update `_grade()` and each scorer to return NONE when evidence count is 0
- Update `RichnessReport`, `corpus_matrix()`, `print_matrix()` to handle NONE
- Update `compare_reports()` for 4-tier GRADE_ORDER
- Regenerate existing richness-report.json files
- Update `test_dimensional_richness.py` with NONE boundary tests

## Parent

Child of #1338 (Inception pipeline epic).

## Acceptance criteria

- [ ] NONE grade returned when a dimension has zero evidence
- [ ] Corpus matrix distinguishes NONE from THIN
- [ ] All existing tests still pass
- [ ] Java and Python scorers produce identical grades for the same data
BODY
)" --label "scale: XS" --label "complexity: Low"
```

- [ ] **Step 2: Commit** (nothing to commit — issue only)

## References

- `docs/specs/issue-1343-inception-quality-scoring/2026-12-09-inception-quality-scoring-design.md` — design spec
- `biographies/scripts/dimensional_richness.py` — Python scorer being ported
- `memory-seeding/src/main/java/io/casehub/neocortex/memory/seeding/engram/MemoryImportPhase.java` — attribute storage format
- `cognition/src/main/java/io/casehub/neocortex/cognition/world/review/StoreContext.java` — store context record
- `cognition/src/main/java/io/casehub/neocortex/cognition/world/InceptionPipeline.java` — inception pipeline
- `memory-api/src/main/java/io/casehub/neocortex/memory/Memory.java` — Memory record (PAD fields + attributes)
- `memory-api/src/main/java/io/casehub/neocortex/memory/MemoryScanRequest.java` — scan API for iterating memories
- `mindmap-api/src/main/java/io/casehub/neocortex/mindmap/MindMapQuery.java` — query API for node search
- casehubio/neocortex#1338 — parent epic
- casehubio/neocortex#1342 — AAJ review (complementary)
