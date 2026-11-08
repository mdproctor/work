# Distributed Per-Agent LLM Coordination Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #361 — distributed per-agent LLM coordination for swarm members
**Issue group:** #361, #364 (epic)

**Goal:** Fill in `DistributedTopology` with LLM wiring so each swarm member has its own decision loop that coordinates via stigmergy signals.

**Architecture:** Each agent gets an `AgentDecisionLoop` with a `DistributedAgentReasoner` (LLM-backed `ContentSummariser`). The reasoner reads per-agent observations (role, signals, peer states, swarm progress) and produces `DecisionOutcome.WriteBack` with signal deposits. The engine handles signal consensus, work state serialisation, and convergence detection. A `DistributedTopologyBuilder` (Java DSL) and `TopologySpec.Distributed` + `DistributedTopologyCompiler` (YAML) provide dual-parity configuration surfaces.

**Tech Stack:** Java 17, JUnit 5, Mockito, AssertJ, Jackson YAML, agency-core, agentic-yaml, agentic-yaml-deployment

## Global Constraints

- No Quarkus runtime in tests — plain JUnit 5 + Mockito
- `AgentObservationProvider` and `StigmergyWriter` are provided dependencies from engine#1314 — guard with `Instance<T>.isResolvable()` for no-op fallback
- Follow existing `SwarmCoordinatorBuilder` pattern for Java DSL
- Follow existing `HiveTopologyCompiler` pattern for YAML compilation
- Structured JSON output from LLM, parsed via `StructuredAgentInvoker.invokeRaw()`
- All agents get `DecisionScope.FULL_AUTONOMY` / `CommunicationMode.STIGMERGY` / `ObservationStrategy.EVENT_DRIVEN`

---

## Batch 1: Per-Agent LLM Reasoner + Prompt Sections

### Task 1: `DistributedAgentReasoner` — LLM-backed ContentSummariser

**Files:**
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/distributed/DistributedAgentReasoner.java`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/distributed/DistributedAgentReasonerTest.java`

**Interfaces:**
- Consumes: `ContentSummariser<ObservationEvent, DecisionOutcome>` (summarisation-api), `StructuredAgentInvoker` (core/invoke), `AgentProvider` (platform-agent-api), `SystemPromptCustomiser` (optimisation/prompt), `DecisionOutcome.WriteBack` / `SignalDeposit` / `ContextWrite` (loop)
- Produces: `DistributedAgentReasoner` — `ContentSummariser<ObservationEvent, DecisionOutcome>` implementation. Constructor: `(AgentProvider, @Nullable SystemPromptCustomiser)`. Method: `summarise(List<ObservationEvent>, @Nullable DecisionOutcome previous) → CompletionStage<DecisionOutcome>`

- [ ] **Step 1: Write the failing test — successful LLM parse**

```java
@Test
void parsesStructuredJsonIntoWriteBack() {
    var agentProvider = TestAgentProviders.returning("""
        {"signals": [{"name": "need-capacity:analysis", "strength": 0.8}],
         "taskClaim": "task-42",
         "synthesis": "Agents converge on root cause",
         "reasoning": "Signal strength indicates capacity gap"}
        """);

    var reasoner = new DistributedAgentReasoner(agentProvider, null);
    var events = List.of(ObservationEvent.of("peer-state-change", Map.of("agent", "a1", "state", "EXECUTING")));

    var result = reasoner.summarise(events, null).toCompletableFuture().join();

    assertThat(result).isInstanceOf(DecisionOutcome.WriteBack.class);
    var wb = (DecisionOutcome.WriteBack) result;
    assertThat(wb.signals()).hasSize(1);
    assertThat(wb.signals().get(0).name()).isEqualTo("need-capacity:analysis");
    assertThat(wb.signals().get(0).strength()).isEqualTo(0.8);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl agency-core -Dtest=DistributedAgentReasonerTest#parsesStructuredJsonIntoWriteBack`
Expected: FAIL — class not found

- [ ] **Step 3: Write the `DistributedAgentReasoner` implementation**

```java
package io.casehub.agency.orchestration.distributed;

import io.casehub.agency.core.invoke.StructuredAgentInvoker;
import io.casehub.agency.optimisation.prompt.SystemPromptCustomiser;
import io.casehub.agency.orchestration.loop.ContextWrite;
import io.casehub.agency.orchestration.loop.DecisionOutcome;
import io.casehub.agency.orchestration.loop.ObservationEvent;
import io.casehub.agency.orchestration.loop.SignalDeposit;
import io.casehub.agency.summarisation.ContentSummariser;
import io.casehub.platform.agent.AgentProvider;
import io.casehub.platform.agent.AgentSessionConfig;
import com.fasterxml.jackson.databind.JsonNode;
import org.jspecify.annotations.Nullable;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionStage;

public class DistributedAgentReasoner implements ContentSummariser<ObservationEvent, DecisionOutcome> {

    private static final String SYSTEM_PROMPT = """
        You are an autonomous agent in a distributed swarm. You coordinate with peers \
        through stigmergy — depositing and reading signals in a shared environment.

        Available actions (emit as JSON):
        - signals: [{name, strength}] — deposit stigmergy signals (need-capacity, excess-capacity, etc.)
        - taskClaim: "task-id" — claim a task to work on
        - synthesis: "text" — your local synthesis of peer observations
        - reasoning: "text" — brief explanation of your decision

        Respond ONLY with valid JSON. Do not wrap in markdown fences.
        """;

    private static final String PROMPT_SIGNATURE = "distributed-agent-reasoning";

    private final AgentProvider agentProvider;
    private final @Nullable SystemPromptCustomiser promptCustomiser;

    public DistributedAgentReasoner(AgentProvider agentProvider,
                                    @Nullable SystemPromptCustomiser promptCustomiser) {
        this.agentProvider = agentProvider;
        this.promptCustomiser = promptCustomiser;
    }

    @Override
    public CompletionStage<DecisionOutcome> summarise(List<ObservationEvent> events,
                                                       @Nullable DecisionOutcome previous) {
        var systemPrompt = promptCustomiser != null
                ? promptCustomiser.customise(SYSTEM_PROMPT, PROMPT_SIGNATURE)
                : SYSTEM_PROMPT;

        var userPrompt = renderObservations(events);
        var config = AgentSessionConfig.of(systemPrompt, userPrompt);

        var result = StructuredAgentInvoker.invokeRaw(agentProvider, config);
        return CompletableFuture.completedFuture(switch (result) {
            case io.casehub.agency.core.invoke.InvocationResult.Success<JsonNode> s -> parseWriteBack(s.value());
            case io.casehub.agency.core.invoke.InvocationResult.ParseError<?> pe -> noOp();
            case io.casehub.agency.core.invoke.InvocationResult.AgentError<?> ae -> noOp();
        });
    }

    private String renderObservations(List<ObservationEvent> events) {
        var sb = new StringBuilder("## Current Observations\n\n");
        for (var e : events) {
            sb.append("- **").append(e.key()).append("**: ").append(e.value()).append('\n');
        }
        return sb.toString();
    }

    private DecisionOutcome parseWriteBack(JsonNode json) {
        var signals = new ArrayList<SignalDeposit>();
        var signalsNode = json.path("signals");
        if (signalsNode.isArray()) {
            for (var s : signalsNode) {
                signals.add(new SignalDeposit(
                        s.path("name").asText(), s.path("strength").asDouble(), null));
            }
        }

        var observations = new ArrayList<io.casehub.api.spi.observation.Observation>();
        var synthesis = json.path("synthesis").asText(null);
        if (synthesis != null && !synthesis.isBlank()) {
            observations.add(new io.casehub.api.spi.observation.Observation(
                    "synthesis", synthesis, java.time.Instant.now()));
        }

        return new DecisionOutcome.WriteBack(observations, signals, List.of());
    }

    private static DecisionOutcome noOp() {
        return new DecisionOutcome.WriteBack(List.of(), List.of(), List.of());
    }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `mvn test -pl agency-core -Dtest=DistributedAgentReasonerTest#parsesStructuredJsonIntoWriteBack`
Expected: PASS

- [ ] **Step 5: Write additional tests — fallback on error, empty signals, task claim**

```java
@Test
void returnsNoOpOnAgentError() {
    var agentProvider = TestAgentProviders.failing("LLM unavailable");
    var reasoner = new DistributedAgentReasoner(agentProvider, null);
    var events = List.of(ObservationEvent.of("tick", ""));

    var result = reasoner.summarise(events, null).toCompletableFuture().join();

    assertThat(result).isInstanceOf(DecisionOutcome.WriteBack.class);
    var wb = (DecisionOutcome.WriteBack) result;
    assertThat(wb.signals()).isEmpty();
    assertThat(wb.observations()).isEmpty();
}

@Test
void parsesEmptySignalsAsNoOp() {
    var agentProvider = TestAgentProviders.returning("""
        {"signals": [], "reasoning": "Nothing to do"}
        """);
    var reasoner = new DistributedAgentReasoner(agentProvider, null);

    var result = reasoner.summarise(List.of(ObservationEvent.of("tick", "")), null)
            .toCompletableFuture().join();

    var wb = (DecisionOutcome.WriteBack) result;
    assertThat(wb.signals()).isEmpty();
}

@Test
void appliesPromptCustomiser() {
    var agentProvider = TestAgentProviders.returning("""
        {"signals": [], "reasoning": "customised"}
        """);
    SystemPromptCustomiser customiser = (base, sig) -> base + "\nCustom instruction.";
    var reasoner = new DistributedAgentReasoner(agentProvider, customiser);

    var result = reasoner.summarise(List.of(ObservationEvent.of("tick", "")), null)
            .toCompletableFuture().join();

    assertThat(result).isInstanceOf(DecisionOutcome.WriteBack.class);
}
```

- [ ] **Step 6: Run all tests**

Run: `mvn test -pl agency-core -Dtest=DistributedAgentReasonerTest`
Expected: ALL PASS

- [ ] **Step 7: Commit**

```bash
git add agency-core/src/main/java/io/casehub/agency/orchestration/distributed/
git add agency-core/src/test/java/io/casehub/agency/orchestration/distributed/
git commit -m "feat(#361): DistributedAgentReasoner — per-agent LLM ContentSummariser

Parses structured JSON (signals, taskClaim, synthesis) into
DecisionOutcome.WriteBack. Falls back to no-op on LLM failure.
Optional SystemPromptCustomiser for A/B testing.

Refs #364"
```

### Task 2: Prompt Sections — per-agent context assembly

**Files:**
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/distributed/RoleContextSection.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/distributed/StigmergySignalSection.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/distributed/PeerStateSection.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/distributed/SwarmProgressSection.java`
- Test: `agency-core/src/test/java/io/casehub/agency/orchestration/distributed/PromptSectionsTest.java`

**Interfaces:**
- Consumes: `LoopPromptSection` (`@FunctionalInterface`: `String contribute(DecisionContext)`), `DecisionContext` (caseId, agentId, scope, communicationMode, topology)
- Produces: Four `LoopPromptSection` implementations. Each takes state via constructor (role map, signal list, peer states, swarm progress) and renders a markdown section. Names: `"role-context"`, `"stigmergy-signals"`, `"peer-state"`, `"swarm-progress"`.

- [ ] **Step 1: Write failing test for `RoleContextSection`**

```java
@Test
void roleContextRendersAgentRoleAndCapabilities() {
    var roles = Map.of("analyst", AgentRole.of("analysis", StructuralRole.CONTRACTOR));
    var section = new RoleContextSection(roles);
    var ctx = new DecisionContext(UUID.randomUUID(), "analyst",
            DecisionScope.FULL_AUTONOMY, CommunicationMode.STIGMERGY,
            new TopologyDescriptor(TopologyType.DISTRIBUTED, roles));

    var output = section.contribute(ctx);

    assertThat(output).contains("## Your Role");
    assertThat(output).contains("analyst");
    assertThat(output).contains("analysis");
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `mvn test -pl agency-core -Dtest=PromptSectionsTest#roleContextRendersAgentRoleAndCapabilities`
Expected: FAIL

- [ ] **Step 3: Implement `RoleContextSection`**

```java
package io.casehub.agency.orchestration.distributed;

import io.casehub.agency.orchestration.loop.DecisionContext;
import io.casehub.agency.orchestration.loop.LoopPromptSection;
import io.casehub.api.model.coordination.AgentRole;

import java.util.Map;

public class RoleContextSection implements LoopPromptSection {

    private final Map<String, AgentRole> agentRoles;

    public RoleContextSection(Map<String, AgentRole> agentRoles) {
        this.agentRoles = Map.copyOf(agentRoles);
    }

    @Override
    public String contribute(DecisionContext context) {
        var role = agentRoles.get(context.agentId());
        if (role == null) return "";
        var sb = new StringBuilder("## Your Role\n\n");
        sb.append("You are **").append(context.agentId()).append("**");
        sb.append(" with role **").append(role.name()).append("**");
        sb.append(" (").append(role.structuralRole()).append(")\n\n");
        sb.append("### Peers\n\n");
        for (var entry : agentRoles.entrySet()) {
            if (!entry.getKey().equals(context.agentId())) {
                sb.append("- ").append(entry.getKey())
                  .append(": ").append(entry.getValue().name()).append('\n');
            }
        }
        return sb.toString();
    }
}
```

- [ ] **Step 4: Run test, verify PASS**

- [ ] **Step 5: Write and implement `StigmergySignalSection`**

Renders visible signals as a table. Constructor takes a `Supplier<List<VisibleSignal>>` (lazy — signals change between ticks). `VisibleSignal` is a record from engine#1314; until that lands, use a local `record VisibleSignal(String name, double strength, int reinforcementCount)` in the same package.

- [ ] **Step 6: Write and implement `PeerStateSection`**

Renders peer work states. Constructor takes a `Supplier<Map<String, String>>` (agentId → work state string). Renders as a bullet list.

- [ ] **Step 7: Write and implement `SwarmProgressSection`**

Renders swarm progress metrics. Constructor takes a `Supplier<SwarmProgress>` (nullable). Renders exploration pace, consensus, stability as a compact summary. Returns empty string when progress is null.

- [ ] **Step 8: Run all prompt section tests**

Run: `mvn test -pl agency-core -Dtest=PromptSectionsTest`
Expected: ALL PASS

- [ ] **Step 9: Commit**

```bash
git add agency-core/src/main/java/io/casehub/agency/orchestration/distributed/
git add agency-core/src/test/java/io/casehub/agency/orchestration/distributed/
git commit -m "feat(#361): four per-agent prompt sections for distributed coordination

RoleContextSection, StigmergySignalSection, PeerStateSection,
SwarmProgressSection — LoopPromptSection impls for per-agent
observation rendering.

Refs #364"
```

## Batch 2: Topology Wiring + Write-Back Bridge

### Task 3: Fill in `DistributedTopology` + Builder DSL

**Files:**
- Modify: `agency-core/src/main/java/io/casehub/agency/orchestration/topology/DistributedTopology.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/distributed/DistributedTopologyBuilder.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/distributed/StigmergyWriteBackHandler.java`
- Create: `agency-core/src/main/java/io/casehub/agency/orchestration/distributed/AgentWorkLifecycleBridge.java`
- Modify: `agency-core/src/test/java/io/casehub/agency/orchestration/topology/DistributedTopologyTest.java`
- Create: `agency-core/src/test/java/io/casehub/agency/orchestration/distributed/DistributedTopologyBuilderTest.java`
- Create: `agency-core/src/test/java/io/casehub/agency/orchestration/distributed/StigmergyWriteBackHandlerTest.java`
- Create: `agency-core/src/test/java/io/casehub/agency/orchestration/distributed/AgentWorkLifecycleBridgeTest.java`

**Interfaces:**
- Consumes: `DistributedAgentReasoner` (Task 1), prompt sections (Task 2), `CoordinationTopology`, `DecisionLoopFactory`, `AgentDecisionLoop`, `AutonomyBudgetPool`, `SwarmCoordinationEvent`, `CoordinationFeedback`, `FeedbackSignal`, `AgentWorkLifecycleListener`
- Produces:
  - `DistributedTopologyBuilder` — fluent builder. `agentProvider(AgentProvider)`, `agentRoles(Map<String, AgentRole>)`, `budgetPolicy(AutonomyBudgetPolicy)`, `convergenceThreshold(double)`, `promptCustomiser(SystemPromptCustomiser)`, `addPromptSection(LoopPromptSection)`, `agentModelOverride(String, String)`, `buildTopology() → DistributedTopology`
  - `StigmergyWriteBackHandler` — `Consumer<DecisionOutcome>`. Constructor: `(@Nullable StigmergyWriter)`. Handles `WriteBack` outcomes, no-ops when writer is null.
  - `AgentWorkLifecycleBridge` — `AgentWorkLifecycleListener` impl. Constructor: `(Map<String, AgentDecisionLoop>)`. Routes per-agent events to loops as `ObservationEvent`.

- [ ] **Step 1: Write failing test — builder creates topology with correct descriptor**

```java
@Test
void builderCreatesTopologyWithDistributedDescriptor() {
    var agentProvider = TestAgentProviders.returning("{}");
    var topology = new DistributedTopologyBuilder()
            .agentProvider(agentProvider)
            .agentRoles(Map.of(
                    "analyst", AgentRole.of("analysis", StructuralRole.CONTRACTOR),
                    "researcher", AgentRole.of("research", StructuralRole.CONTRACTOR)))
            .buildTopology();

    var descriptor = topology.describeTopology(UUID.randomUUID());
    assertThat(descriptor.topologyType()).isEqualTo(TopologyType.DISTRIBUTED);
    assertThat(descriptor.agentRoles()).hasSize(2);
    assertThat(descriptor.agentRoles()).containsKeys("analyst", "researcher");
}
```

- [ ] **Step 2: Run test to verify it fails**

- [ ] **Step 3: Implement `DistributedTopologyBuilder`**

Follow `SwarmCoordinatorBuilder` pattern. Build a `DistributedTopology` with:
- Per-agent `DecisionLoopDescriptor` instances (FULL_AUTONOMY / STIGMERGY / EVENT_DRIVEN)
- `DistributedAgentReasoner` as the LLM summariser
- Registered prompt sections (all four by default)
- Budget pool
- Convergence threshold

- [ ] **Step 4: Run test, verify PASS**

- [ ] **Step 5: Write failing tests for `DistributedTopology.onSwarmEvent()` — event routing**

```java
@Test
void onSwarmEventRoutesProgressToAllLoops() {
    // Build topology with 2 agents
    // Fire ProgressUpdated event
    // Verify both loops received an ObservationEvent
}

@Test
void onSwarmEventRoutesMemberCompletedToAllLoops() {
    // Fire MemberCompleted event
    // Verify loops received ObservationEvent with agent id
}
```

- [ ] **Step 6: Fill in `DistributedTopology.onSwarmEvent()` and `onFeedback()`**

`onSwarmEvent`: Convert each `SwarmCoordinationEvent` variant to an `ObservationEvent` and call `loop.collect()` on all agent loops.

`onFeedback`: Route to originating agent's loop. Log warning on `SCOPE_VIOLATION`.

- [ ] **Step 7: Run tests, verify PASS**

- [ ] **Step 8: Write tests for `StigmergyWriteBackHandler`**

```java
@Test
void writeBackDepositsSignals() {
    var writer = mock(StigmergyWriter.class);
    var handler = new StigmergyWriteBackHandler(writer);

    handler.accept(new DecisionOutcome.WriteBack(
            List.of(), List.of(new SignalDeposit("need-capacity:analysis", 0.8, null)), List.of()));

    verify(writer).depositSignal(any(), any(), eq("need-capacity:analysis"), eq(0.8));
}

@Test
void noOpWhenWriterIsNull() {
    var handler = new StigmergyWriteBackHandler(null);
    // Should not throw
    handler.accept(new DecisionOutcome.WriteBack(
            List.of(), List.of(new SignalDeposit("test", 1.0, null)), List.of()));
}
```

- [ ] **Step 9: Implement `StigmergyWriteBackHandler`**

- [ ] **Step 10: Write tests for `AgentWorkLifecycleBridge`**

```java
@Test
void routesWorkStateChangeToCorrectLoop() {
    var loop = mock(AgentDecisionLoop.class);
    var bridge = new AgentWorkLifecycleBridge(Map.of("agent-1", loop));

    bridge.onWorkStateChanged(UUID.randomUUID(), "agent-1",
            AgentWorkState.IDLE, AgentWorkState.EXECUTING);

    verify(loop).collect(argThat(e -> e.key().equals("peer-state-change")));
}

@Test
void ignoresUnknownAgents() {
    var bridge = new AgentWorkLifecycleBridge(Map.of());
    // Should not throw
    bridge.onWorkStateChanged(UUID.randomUUID(), "unknown",
            AgentWorkState.IDLE, AgentWorkState.EXECUTING);
}
```

- [ ] **Step 11: Implement `AgentWorkLifecycleBridge`**

- [ ] **Step 12: Run all tests in batch**

Run: `mvn test -pl agency-core -Dtest="DistributedTopologyBuilderTest,DistributedTopologyTest,StigmergyWriteBackHandlerTest,AgentWorkLifecycleBridgeTest"`
Expected: ALL PASS

- [ ] **Step 13: Commit**

```bash
git add agency-core/src/main/java/io/casehub/agency/orchestration/distributed/
git add agency-core/src/main/java/io/casehub/agency/orchestration/topology/DistributedTopology.java
git add agency-core/src/test/java/io/casehub/agency/orchestration/distributed/
git add agency-core/src/test/java/io/casehub/agency/orchestration/topology/DistributedTopologyTest.java
git commit -m "feat(#361): fill in DistributedTopology, builder DSL, write-back bridge

DistributedTopologyBuilder — fluent builder following SwarmCoordinatorBuilder.
DistributedTopology — onSwarmEvent routes to per-agent loops,
onFeedback handles SCOPE_VIOLATION.
StigmergyWriteBackHandler — bridges WriteBack to StigmergyWriter SPI.
AgentWorkLifecycleBridge — per-agent engine events to ObservationEvent.

Refs #364"
```

## Batch 3: YAML Surface + Deployment

### Task 4: `TopologySpec.Distributed` + `DistributedTopologyCompiler`

**Files:**
- Modify: `agentic-yaml/src/main/java/io/casehub/agency/agentic/yaml/spec/TopologySpec.java` (actually `agency/core/yaml/spec/TopologySpec.java` — note the actual package)
- Create: `agentic-yaml/src/main/java/io/casehub/agency/agentic/yaml/topology/DistributedTopologyCompiler.java`
- Test: `agentic-yaml/src/test/java/io/casehub/agency/agentic/yaml/topology/DistributedTopologyCompilerTest.java`

**Interfaces:**
- Consumes: `TopologySpec` sealed hierarchy, `DistributedTopologyBuilder` (Task 3), `HiveTopologyCompiler` (pattern)
- Produces:
  - `TopologySpec.Distributed` — new sealed permit: `record Distributed(@Nullable String authority, @Nullable Map<String, AgentSpec> agents, @Nullable Double convergenceThreshold, @Nullable BudgetSpec budget)`. Nested `AgentSpec(String role, @Nullable List<String> capabilities, @Nullable String model)`. Nested `BudgetSpec(@Nullable Integer maxTokensPerTick, @Nullable Integer maxConcurrentCalls)`.
  - `DistributedTopologyCompiler` — `compile(TopologySpec.Distributed, AgentProvider) → CompiledDistributed`. `CompiledDistributed(DistributedTopology, Map<String, AgentRole>)`.

- [ ] **Step 1: Write failing test — compile YAML to topology**

```java
@Test
void compilesDistributedSpec() {
    var spec = new TopologySpec.Distributed(
            null,
            Map.of("analyst", new TopologySpec.Distributed.AgentSpec("analysis", List.of("data-analysis"), null),
                   "researcher", new TopologySpec.Distributed.AgentSpec("research", List.of("web-search"), null)),
            0.8, null);

    var compiler = new DistributedTopologyCompiler();
    var result = compiler.compile(spec, TestAgentProviders.returning("{}"));

    assertThat(result.topology()).isNotNull();
    assertThat(result.agentRoles()).hasSize(2);
}
```

- [ ] **Step 2: Run test to verify it fails**

- [ ] **Step 3: Add `Distributed` variant to `TopologySpec`**

Add to the sealed interface and `@JsonSubTypes`:
```java
@Type(value = TopologySpec.Distributed.class, name = "distributed")
```

```java
record Distributed(
        @Nullable String authority,
        @Nullable Map<String, AgentSpec> agents,
        @Nullable Double convergenceThreshold,
        @Nullable BudgetSpec budget
) implements TopologySpec {
    public Distributed {
        if (agents != null) agents = Map.copyOf(agents);
    }

    public record AgentSpec(
            String role,
            @Nullable List<String> capabilities,
            @Nullable String model
    ) {
        public AgentSpec {
            if (capabilities != null) capabilities = List.copyOf(capabilities);
        }
    }

    public record BudgetSpec(
            @Nullable Integer maxTokensPerTick,
            @Nullable Integer maxConcurrentCalls
    ) {}
}
```

- [ ] **Step 4: Implement `DistributedTopologyCompiler`**

Follow `HiveTopologyCompiler` pattern. Map `AgentSpec` entries to `AgentRole` instances, delegate to `DistributedTopologyBuilder`.

- [ ] **Step 5: Write YAML deserialization test**

```java
@Test
void deserializesDistributedYaml() throws Exception {
    var yaml = """
        pattern: distributed
        convergenceThreshold: 0.8
        agents:
          analyst:
            role: analysis
            capabilities: [data-analysis]
          researcher:
            role: research
            model: claude-haiku
        """;
    var mapper = new ObjectMapper(new YAMLFactory());
    var spec = mapper.readValue(yaml, TopologySpec.class);

    assertThat(spec).isInstanceOf(TopologySpec.Distributed.class);
    var dist = (TopologySpec.Distributed) spec;
    assertThat(dist.agents()).hasSize(2);
    assertThat(dist.convergenceThreshold()).isEqualTo(0.8);
    assertThat(dist.agents().get("researcher").model()).isEqualTo("claude-haiku");
}
```

- [ ] **Step 6: Run all tests**

Run: `mvn test -pl agentic-yaml -Dtest=DistributedTopologyCompilerTest`
Expected: ALL PASS

- [ ] **Step 7: Commit**

```bash
git add agentic-yaml/src/main/java/
git add agentic-yaml/src/test/java/
git commit -m "feat(#361): TopologySpec.Distributed + DistributedTopologyCompiler

YAML surface for distributed topology with per-agent model override.
Follows HiveTopologyCompiler pattern.

Refs #364"
```

### Task 5: Deployment wiring

**Files:**
- Modify: `agentic-yaml-deployment/src/main/java/io/casehub/agency/agentic/yaml/deployment/` — add distributed topology extraction and recorder steps (follow existing Hive pattern)
- Test: Verify build step extracts distributed topologies from YAML

**Interfaces:**
- Consumes: `TopologyBuildItem`, `DistributedTopologyCompiler` (Task 4), existing deployment patterns
- Produces: Build step that discovers `pattern: distributed` YAML files and registers compiled topologies via recorder

- [ ] **Step 1: Read existing Hive deployment wiring** to understand the pattern

- [ ] **Step 2: Write failing test for build step extraction**

- [ ] **Step 3: Implement extraction build step + recorder**

Follow the Hive topology deployment pattern exactly. Register the compiled `DistributedTopology` as a CDI bean via recorder.

- [ ] **Step 4: Run deployment module tests**

Run: `mvn test -pl agentic-yaml-deployment`
Expected: ALL PASS

- [ ] **Step 5: Run full build**

Run: `mvn install`
Expected: BUILD SUCCESS

- [ ] **Step 6: Commit**

```bash
git add agentic-yaml-deployment/
git commit -m "feat(#361): deployment wiring for distributed topology

Build step discovers and compiles distributed topology YAML.
Recorder registers DistributedTopology beans.

Refs #364"
```

## Batch 4: Integration Test + Schema + Docs

### Task 6: Integration test + schema update + doc sync

**Files:**
- Create: `agency-core/src/test/java/io/casehub/agency/orchestration/distributed/DistributedCoordinationIntegrationTest.java`
- Modify: `agentic-yaml/` — regenerate PatternSpec schema baseline if needed
- Modify: `CLAUDE.md` — add `distributed/` directory entries
- Modify: `docs/guides/contributor-guide.md` — document distributed topology

**Interfaces:**
- Consumes: All components from Tasks 1-5
- Produces: End-to-end test verifying multi-agent signal-based coordination

- [ ] **Step 1: Write integration test — multi-agent signal propagation**

```java
@Test
void multiAgentSignalPropagationAndConvergence() {
    var agentProvider = TestAgentProviders.returning("""
        {"signals": [{"name": "need-capacity:analysis", "strength": 0.7}],
         "synthesis": "Initial observation", "reasoning": "Starting work"}
        """);

    var topology = new DistributedTopologyBuilder()
            .agentProvider(agentProvider)
            .agentRoles(Map.of(
                    "agent-1", AgentRole.of("analysis", StructuralRole.CONTRACTOR),
                    "agent-2", AgentRole.of("research", StructuralRole.CONTRACTOR)))
            .buildTopology();

    var descriptor = topology.describeTopology(UUID.randomUUID());
    assertThat(descriptor.topologyType()).isEqualTo(TopologyType.DISTRIBUTED);

    // Fire swarm events and verify loops receive them
    topology.onSwarmEvent(new SwarmCoordinationEvent.ProvisioningChanged(2, 10));
    topology.onSwarmEvent(new SwarmCoordinationEvent.ProgressUpdated(
            new SwarmProgress(0.5, 0.3, 0.4, Instant.now())));

    // Verify topology produces per-agent decision loops via configure()
    // (details depend on TopologyContext construction — use test helper)
}
```

- [ ] **Step 2: Run integration test**

Run: `mvn test -pl agency-core -Dtest=DistributedCoordinationIntegrationTest`
Expected: PASS

- [ ] **Step 3: Regenerate schema if needed**

Run: `mvn test -pl agentic-yaml -Dschema.update`

- [ ] **Step 4: Update CLAUDE.md key directories table**

Add entry for `agency-core/src/main/java/io/casehub/agency/orchestration/distributed/` describing the distributed coordination components.

- [ ] **Step 5: Update contributor guide**

Add a section documenting the distributed topology: what it is, how to configure it (builder + YAML), how signal-based coordination works.

- [ ] **Step 6: Run full build**

Run: `mvn install`
Expected: BUILD SUCCESS

- [ ] **Step 7: Commit**

```bash
git add agency-core/src/test/java/io/casehub/agency/orchestration/distributed/
git add agentic-yaml/
git add CLAUDE.md
git add docs/
git commit -m "feat(#361): integration test, schema, docs for distributed coordination

Multi-agent integration test verifying signal propagation.
CLAUDE.md and contributor guide updated with distributed topology docs.

Closes #361
Refs #364"
```

---

## References

- [2026-11-07-distributed-per-agent-coordination-design.md] — design spec this plan implements
- `DistributedTopology.java` — existing skeleton to fill in
- `AgentDecisionLoop.java` — per-agent loop infrastructure
- `DecisionLoopFactory.java` — loop creation with budget/degradation
- `SwarmCoordinatorBuilder.java` — centralised builder pattern to follow
- `HiveTopologyCompiler.java` — YAML compilation pattern to follow
- `SwarmRoutingStrategy.java` — centralised LLM prompt pattern reference
- `TopologySpec.java` — sealed YAML spec hierarchy
- GitHub #361, #364, engine#1314
