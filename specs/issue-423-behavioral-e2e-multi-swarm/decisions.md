## D1: Test organization

**Choice:** Single test class `MultiSwarmBehavioralTest` with `@Nested` groups
**Alternatives:**
- Separate test classes per scenario — more isolated, but duplicates setup and fragments a cohesive API surface
**Rationale:** Scenarios share a common consumer preamble (builder → register → go). Matches existing codebase pattern (TieredCoordinationIntegrationTest, BjtPipelineIntegrationTest). @Nested gives logical separation without file proliferation.
**Trade-offs:** Larger single file, but scenarios are facets of one API, not independent systems
**Sources:** TieredCoordinationIntegrationTest.java, BjtPipelineIntegrationTest.java
**Exploration:** quick
**Status:** captured

## D2: Timing strategy for async signal processing

**Choice:** CountDownLatch + Awaitility for deterministic async assertions
**Alternatives:**
- Thread.sleep — simple but flaky, fails on slow CI or drags on fast machines
- Synchronous test bus — eliminates timing but changes execution model, defeating behavioral test purpose
**Rationale:** Behavioral tests should exercise real async behavior (virtual thread dispatch via CoordinationBus) but assert deterministically. Awaitility is already a test dependency.
**Trade-offs:** Slightly more verbose test code than Thread.sleep
**Sources:** CoordinationBus.java (virtual thread dispatch), pom.xml (awaitility dependency)
**Exploration:** quick
**Status:** captured

## D3: YAML round-trip scope

**Choice:** Test existing YAML surface only — deserialize, compile, verify produced topology works
**Alternatives:**
- Add `scoringStrategy` field to MultiSwarmCoordinationSpec for BJT-via-YAML — feature addition out of scope for a test issue
**Rationale:** Issue is about testing existing behavior, not adding features. YAML round-trip proves the full parse → compile → working topology pipeline.
**Trade-offs:** BJT scoring strategy not exercised via YAML path (requires separate issue)
**Sources:** MultiSwarmTopologyCompiler.java, MultiSwarmCoordinationSpec.java
**Exploration:** quick
**Status:** captured

## D4: Test helpers

**Choice:** Reuse `TestMultiSwarmRegistry`, add `RecordingConvergenceEvaluator` as inner class
**Alternatives:**
- Create `MultiSwarmTestFixture` builder — reduces boilerplate but hides the API the tests are meant to exercise
**Rationale:** The test's purpose is to exercise builder + registration API explicitly. Hiding setup behind a fixture defeats the consumer-reference purpose.
**Trade-offs:** Some setup repetition in @BeforeEach, but that IS the consumer experience
**Sources:** TestMultiSwarmRegistry.java, CrossSwarmConvergenceEvaluator (functional interface)
**Exploration:** quick
**Status:** captured

## D5: Module placement

**Choice:** Two test classes in their natural modules — `MultiSwarmBehavioralTest` in agency-core (scenarios 1-5, 7), `MultiSwarmYamlBehavioralTest` in agentic-yaml (scenario 6)
**Alternatives:**
- All 7 in agentic-yaml — inverts the layering; YAML is a layer over Java, not the source of Java API tests
- All 7 in agency-core — impossible; agency-core doesn't have the YAML compiler dependency
**Rationale:** Two different consumer surfaces (Java API vs. YAML) each tested in the module that owns that surface. YAML test proves the YAML surface correctly delegates to the Java API. Java tests prove the Java API works. The YAML layer depends on the Java layer — correct layering preserved.
**Trade-offs:** Scenario 6 is physically separate from 1-5/7, but it tests a genuinely different consumer experience
**Sources:** pom.xml module ordering (agency-core → agency → agentic-yaml), MultiSwarmTopologyCompiler.java
**Exploration:** quick
**Status:** captured
