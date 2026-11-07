# Multi-Swarm Coordination — Design Spec

**Issue:** agency#363 (deferred from #285)
**Branch:** issue-364-swarm-coordination
**Date:** 2026-11-07

## Overview

Coordination across multiple swarm instances running within the same case or across cases. Two use cases for v1 — same-case specialisation and hierarchical composition — served by a single layered abstraction. Cross-case collaboration is designed-for at the SPI level (`allActive()`, cross-case `SwarmDescriptor`) but deferred from v1 implementation (no concrete use case yet).

The design follows two architectural principles:
1. **Tiered coordination** — each coordination concern uses the cheapest mechanism that can handle it, from zero-cost broadcast (L0) to expensive LLM mediation (L3).
2. **Mechanical base, LLM enhancement** — the core coordination works without LLMs using rules + Bayesian BJT. LLM features activate optionally for L3 judgment calls.

## Engine/Agency Boundary

Engine owns identity, lifecycle, and raw events. Agency owns coordination logic.

### Engine-api additions

**`SwarmDescriptor`** — identity record for a swarm instance:
```java
public record SwarmDescriptor(
    UUID swarmId,
    UUID caseId,
    TopologyType topologyType,
    Set<String> capabilities,
    Set<String> agentIds,
    @Nullable UUID parentSwarmId  // for hierarchical composition
) {}
```

**`MultiSwarmRegistry`** — SPI for lifecycle management:
```java
public interface MultiSwarmRegistry {
    void register(SwarmDescriptor descriptor);
    void deregister(UUID swarmId);
    void updateInterests(UUID swarmId, Set<String> capabilities);
    List<SwarmDescriptor> activeSwarms(UUID caseId);
    List<SwarmDescriptor> allActive();  // cross-case support (deferred from v1)
    List<SwarmDescriptor> children(UUID parentSwarmId);
}
```

**`SwarmCoordinationListener` extension** — add `swarmId` to all 7 callbacks:
```java
default void onSwarmInitialised(UUID caseId, UUID swarmId, SwarmProgress progress) {}
default void onRoleChanged(UUID caseId, UUID swarmId, List<DetectedRole> roles, SwarmProgress progress) {}
default void onTeamChanged(UUID caseId, UUID swarmId, List<DetectedTeam> teams, SwarmProgress progress) {}
default void onProgressUpdated(UUID caseId, UUID swarmId, SwarmProgress progress) {}
default void onMemberCompleted(UUID caseId, UUID swarmId, String agentId) {}
default void onProvisioningChanged(UUID caseId, UUID swarmId, int currentSize, int maxSize) {}
default void onTelemetrySnapshot(UUID caseId, UUID swarmId, List<SwarmTelemetry> telemetry) {}
```

**Migration path for `swarmId` addition:**
1. `SwarmProvisioner` (engine-runtime) generates a `UUID swarmId` per provisioning cycle and passes it through all listener callbacks.
2. `SwarmCoordinationListenerBridge` (agency) threads `swarmId` through to `SwarmEventSource`.
3. All 6 `SwarmCoordinationEvent` records gain a `swarmId` field.
4. All 6 `CoordinationTopology` implementations update their `onSwarmEvent()` pattern matches. Existing single-swarm topologies ignore the `swarmId` — they continue to operate on the single swarm in their scope.
5. `SwarmEventSource` gains a `swarmId` field.

This is a breaking API change. All call sites update mechanically — no design decisions at each site.

**`TopologyType.MULTI_SWARM`** — new enum value in engine-api:
```java
MULTI_SWARM {
    public DecisionAuthority deriveAuthority(StructuralRole role) {
        return switch (role) {
            case INITIATOR -> DecisionAuthority.CENTRAL;
            case CONTRACTOR -> DecisionAuthority.LOCAL;
            case PEER -> DecisionAuthority.COORDINATED;
        };
    }
}
```

Multi-swarm is a meta-topology that composes child topologies but is itself a topology type — it defines how agents across multiple swarms coordinate. `HYBRID` semantics for authority derivation (all roles valid).

**Move `SwarmCoordinationEvent`** sealed hierarchy from agency to engine-api — it contains only engine-api types.

**`CrossSwarmConvergenceEvaluator`** — SPI for structural convergence:
```java
@FunctionalInterface
public interface CrossSwarmConvergenceEvaluator {
    ConvergenceSignal evaluate(Map<UUID, SwarmProgress> swarmProgress);
}
```

### Engine runtime additions

- In-memory `MultiSwarmRegistry` implementation (per-case scoped in v1; `allActive()` returns only the current case's swarms)
- `SwarmProvisioner` generates `swarmId` per provisioning and passes through all `SwarmCoordinationListener` callbacks
- Default `CrossSwarmConvergenceEvaluator` — all swarms individually converged = overall converged

### Agency additions

Everything below sits in a new package: `io.casehub.agency.orchestration.multiswarm`.

## Tiered Coordination Protocol

### L0 — Shared Observation Space

All swarms publish progress and findings to a shared `CoordinationBus<MultiSwarmSignal>`. Pure rule-based predicate matching on capability tags for routing.

**`CoordinationBus<S>`** — purpose-built coordination signal bus (not the summarisation `EventStreamBus`):
```java
public class CoordinationBus<S> {
    void subscribe(Predicate<S> filter, Consumer<S> callback);
    void publish(S signal);
    void unsubscribe(Consumer<S> callback);
    List<S> replayBuffer();  // bounded ring buffer for cold start
}
```

Design differences from `EventStreamBus`:
- No `LevelEvent` wrapper — signals are published and received as-is (no cargo-culted `EventLevel`/`tenancyId`)
- Async delivery — `publish()` dispatches to subscribers via a shared executor (non-blocking for the publisher)
- `unsubscribe()` for cleanup on swarm deregistration
- Built-in bounded ring buffer for cold start replay (configurable size, independent of summarisation drain lifecycle)

**`MultiSwarmSignal`** — sealed signal hierarchy with typed payloads:
```java
public sealed interface MultiSwarmSignal {
    UUID sourceSwarmId();
    Set<String> domainTags();
    long timestamp();

    record Finding(UUID sourceSwarmId, Set<String> domainTags, long timestamp,
                   String domain, String conclusion, double confidence,
                   Map<String, Object> evidence) implements MultiSwarmSignal {}

    record Progress(UUID sourceSwarmId, Set<String> domainTags, long timestamp,
                    SwarmProgress progress) implements MultiSwarmSignal {}

    record ResourceClaim(UUID sourceSwarmId, Set<String> domainTags, long timestamp,
                         Set<String> agentIds, Set<String> capabilities) implements MultiSwarmSignal {}

    record Completion(UUID sourceSwarmId, Set<String> domainTags, long timestamp,
                      String domain, Object result) implements MultiSwarmSignal {}

    record Handoff(UUID sourceSwarmId, Set<String> domainTags, long timestamp,
                   String domain, Object payload,
                   Set<String> requiredCapabilities) implements MultiSwarmSignal {}
}
```

Domain tags use eidos `VocabularyTerm` references for cross-swarm compatibility. Capability tags use the existing engine-api capability vocabulary.

Each swarm subscribes to the bus with a predicate based on its declared interests. Zero inference cost.

**Cold start:** On late registration, replay recent signals from the `CoordinationBus` ring buffer. The ring buffer is owned by the coordination bus, sized via builder configuration, and is independent of the summarisation pipeline's `EventAccumulator` drain lifecycle.

### L1 — Bayesian BJT Relevance Scoring

When an L0 signal passes the predicate filter, the BJT scores its relevance to the receiving swarm.

**BJT runtime objects:**

Per-swarm-pair relevance scoring uses `OnlineParameterUpdater` from neocortex inference-bayes:
- One `OnlineParameterUpdater` per receiving swarm, constructed from a `BayesNetwork` defining the relevance model
- `OnlineParameterUpdater.getInstance()` provides the `BayesInstance` for inference
- `OnlineParameterUpdater.update()` handles online learning (already `synchronized` — thread-safe)

`MultiAgentComposition` (neocortex) provides network structure metadata — which swarms are "agents" in the composition, what common knowledge variables they share. It is not an inference engine; it describes the composition structure that informs how junction trees relate.

**Network structure per receiving swarm:**
```
BayesNetwork with nodes:
  - CapabilityOverlap  — fraction of shared capabilities between source and receiver
  - DomainMatch        — domain tag intersection (vocabulary-backed term equivalence)
  - SignalStrength      — source signal confidence
  - HistoricalRelevance — past signals from this source that led to action
  - Relevant           — target query node
```

The `BayesInstance` (from `OnlineParameterUpdater.getInstance()`) computes `P(Relevant | observations)` via `setLikelyhood()` + `globalUpdate()` + `marginalize("Relevant")`. Signals above a configurable threshold are **amplified** — passed to the swarm's coordinator with elevated priority.

**Learning:** When an amplified signal leads to a useful action (positive feedback) or is ignored (negative), the `OnlineParameterUpdater.update()` adjusts CPTs with exponential decay. Future similar signals score higher or lower accordingly.

**Thread safety:** `BayesInstance.globalUpdate()` mutates internal `CliqueState` and `SeparatorState` arrays and is not thread-safe. Each receiving swarm's relevance scoring is single-threaded: signals for a given receiver are processed sequentially by that receiver's scoring thread. The `OnlineParameterUpdater` is `synchronized` for learning updates.

### L1→L2 — Bayesian Escalation Gate

A separate `OnlineParameterUpdater` (per receiving swarm) accumulates evidence for escalation:
```
BayesNetwork with nodes:
  - ConflictIndicators    — contradictory conclusions from different swarms
  - ResourceContention    — overlapping agent claims
  - DependencySignals     — one swarm's output is another's input
  - EscalateNeeded        — target query node
```

Multiple weak signals update the posterior incrementally via `OnlineParameterUpdater.update()`. Escalation triggers when `P(EscalateNeeded)` (via `marginalize("EscalateNeeded")`) crosses threshold. This naturally handles the "three weak signals = one strong signal" pattern.

### L2 — Conflict Detection + Direct Notification

When the escalation gate triggers, two things happen:

1. **BeliefSet conflict detection:** Each swarm's conclusions are modelled as `Belief<SwarmConclusion>` in a `BeliefSet<SwarmConclusion>`.

**`SwarmConclusion`** — the type parameter driving L2:
```java
public record SwarmConclusion(
    UUID swarmId,
    String domain,
    String conclusion,
    double confidence
) {}
```

**Mapping to `Belief<SwarmConclusion>`:**
- `key()` — `swarmId + ":" + domain` (unique per swarm per domain)
- `entrenchment()` — derived from `confidence` as `(int)(confidence * 100)`. Higher confidence = higher entrenchment = harder to contract.

**`ConsistencyChecker<SwarmConclusion>`** — determines contradiction:
```java
ConsistencyChecker<SwarmConclusion> checker = beliefs -> {
    var byDomain = beliefs.all().stream()
        .collect(Collectors.groupingBy(b -> b.value().domain()));
    return byDomain.values().stream().noneMatch(group ->
        group.stream().anyMatch(a -> group.stream().anyMatch(b ->
            !a.key().equals(b.key())
            && contradict(a.value().conclusion(), b.value().conclusion())
        ))
    );
};
```

Contradiction is domain-specific — two conclusions in the same domain with opposing valence (e.g., "entity-X:healthy" vs "entity-X:failing"). Vocabulary-backed term equivalence (eidos `VocabularyTerm`) provides semantic comparison.

**Conflict detection uses `BeliefSet.revise()`** (not `contract()`): `revise()` takes the new belief and a `ConsistencyChecker`, detects inconsistency, and performs minimum contraction to restore consistency — removing least-entrenched beliefs first. The delta between the pre-revision and post-revision belief sets identifies exactly which beliefs were contracted and why, providing the structured input for L3.

**Feedback loop:** BeliefSet contraction outcomes feed back into the escalation gate's `OnlineParameterUpdater`: if L2 confirms a conflict, the escalation gate's prior for that swarm pair is updated to escalate faster next time. False alarms update the prior to be more conservative.

2. **Direct notification:**

```java
public record CrossSwarmNotification(
    UUID sourceSwarmId,
    UUID targetSwarmId,
    NotificationType type,  // CONFLICT, DEPENDENCY, RESOURCE_CONTENTION, HANDOFF
    MultiSwarmSignal trigger,  // the signal that triggered escalation (typed, not Object)
    double confidence       // from BJT posterior
) {}
```

**`MultiAgentComposition` (neocortex):** Provides the composition structure for multi-swarm junction trees. Common knowledge variables are shared across the composition. `BeliefDivergence` detection (KL divergence between swarm junction trees via `NetworkComposition` slot comparison) feeds into BeliefSet revision — high divergence on shared variables indicates a conflict worth escalating.

### L3 — LLM-Mediated Resolution

When L2 confirms a conflict or joint decision is needed, open a channel with a protocol:

- **Conflict resolution:** `NegotiationProtocol` between swarm coordinators. LLM reasons about each swarm's position, proposes resolution.
- **Joint decision:** `ConversationProtocol` with convergence detection.
- **Resource negotiation:** `NegotiationProtocol` with `AcceptancePolicy`.

The `ExplanationEngine` from neocortex provides the LLM mediator with ranked evidence influence — which signals most strongly support each swarm's position.

**Budget:** L3 calls are governed by the existing `AutonomyBudgetPool`. When budget is exhausted, fall back to heuristic resolution (see Degradation).

**Heuristic fallback per conflict type (when L3 unavailable or budget exhausted):**
1. **Conflict:** Both conclusions retained with `DISPUTED` tag. Neither overwrites the other. Escalation to human via `OversightGateService`.
2. **Resource contention:** First-claimer wins. Contending swarm notified with alternative capabilities.
3. **Joint decision:** Defer to swarm with higher `SwarmProgress.consensusScore()`. Lower-scoring swarm receives the decision as external constraint.
4. **Handoff:** Retry with exponential backoff. After 3 failures, mark as blocked and notify both swarms.

## MultiSwarmTopology

Single `CoordinationTopology` implementation with optional LLM enhancement.

```java
public class MultiSwarmTopology implements CoordinationTopology {
    private final MultiSwarmRegistry registry;
    private final CoordinationBus<MultiSwarmSignal> signalBus;
    private final Map<UUID, OnlineParameterUpdater> relevanceUpdaters;  // per receiving swarm
    private final Map<UUID, OnlineParameterUpdater> escalationUpdaters; // per receiving swarm
    private final MultiAgentComposition composition;                    // network structure metadata
    private volatile BeliefSet<SwarmConclusion> beliefSet;              // AtomicReference semantics via volatile
    private final ConsistencyChecker<SwarmConclusion> consistencyChecker;
    private final @Nullable AgentProvider agentProvider;                // optional LLM

    // L0: rule-based signal routing via CoordinationBus
    // L1: BJT relevance scoring via per-swarm OnlineParameterUpdater → BayesInstance
    // L2: BeliefSet conflict detection via revise() + ConsistencyChecker
    // L3: LLM mediation (only if agentProvider != null)
}
```

### Builder

```java
public class MultiSwarmTopologyBuilder {
    // Required
    private MultiSwarmRegistry registry;
    private BayesNetwork relevanceNetwork;      // network structure for L1 scoring
    private BayesNetwork escalationNetwork;     // network structure for L1→L2 gate
    private ConsistencyChecker<SwarmConclusion> consistencyChecker;

    // Optional with defaults
    private double relevanceThreshold = 0.7;
    private double escalationThreshold = 0.8;
    private double convergenceThreshold = 0.85;
    private int replayBufferSize = 100;
    private @Nullable AgentProvider agentProvider;       // enables L3
    private @Nullable MultiAgentComposition composition; // enables belief divergence

    public MultiSwarmTopologyBuilder registry(MultiSwarmRegistry registry) { ... }
    public MultiSwarmTopologyBuilder relevanceNetwork(BayesNetwork network) { ... }
    public MultiSwarmTopologyBuilder escalationNetwork(BayesNetwork network) { ... }
    public MultiSwarmTopologyBuilder consistencyChecker(ConsistencyChecker<SwarmConclusion> checker) { ... }
    public MultiSwarmTopologyBuilder relevanceThreshold(double threshold) { ... }
    public MultiSwarmTopologyBuilder escalationThreshold(double threshold) { ... }
    public MultiSwarmTopologyBuilder convergenceThreshold(double threshold) { ... }
    public MultiSwarmTopologyBuilder replayBufferSize(int size) { ... }
    public MultiSwarmTopologyBuilder agentProvider(AgentProvider provider) { ... }
    public MultiSwarmTopologyBuilder composition(MultiAgentComposition composition) { ... }
    public MultiSwarmTopology build() { ... }
}
```

The builder constructs per-swarm `OnlineParameterUpdater` instances lazily — when a swarm registers, a new updater is created from the `relevanceNetwork` and `escalationNetwork` templates via `OnlineParameterUpdater.create(network)`. Deregistration disposes the updater.

### Configuration shorthand

```java
MultiSwarmTopology.builder()
    .registry(registry)
    .relevanceNetwork(RelevanceNetworks.standard())   // factory for the 5-node relevance BJT
    .escalationNetwork(EscalationNetworks.standard()) // factory for the 4-node escalation BJT
    .consistencyChecker(DomainConsistencyChecker.vocabulary(vocabRegistry))
    .relevanceThreshold(0.7)
    .escalationThreshold(0.8)
    .convergenceThreshold(0.85)
    .agentProvider(provider)  // optional — enables L3
    .build();
```

### Event Flow

1. Engine fires `SwarmCoordinationEvent` per swarm (now with `swarmId`)
2. `MultiSwarmListenerBridge` (agency, implements `SwarmCoordinationListener`) receives events from all swarms
3. Events published as `MultiSwarmSignal` to the shared `CoordinationBus` (L0)
4. Each swarm's `OnlineParameterUpdater` → `BayesInstance` scores incoming signals (L1)
5. Amplified signals feed the escalation gate `OnlineParameterUpdater` (L1→L2)
6. On escalation: `BeliefSet.revise()` conflict detection + `CrossSwarmNotification` (L2)
7. On confirmed conflict: LLM mediation via channel (L3, if available)

### Swarm Deregistration Cleanup

When `MultiSwarmRegistry.deregister(UUID swarmId)` is called:
1. Remove the swarm's subscriptions from `CoordinationBus` (via `unsubscribe()`)
2. Dispose the swarm's relevance and escalation `OnlineParameterUpdater` instances
3. Remove the swarm's entries from the `BeliefSet` (contract all beliefs keyed to that swarm)
4. Cancel any pending L3 negotiations involving the swarm
5. Clean up `CrossSwarmNotification` history referencing the swarm

### Thread Safety

| Component | Strategy |
|-----------|----------|
| `CoordinationBus` | `CopyOnWriteArrayList` for subscriptions, async publish via executor |
| `OnlineParameterUpdater` | Already `synchronized` for `update()`. Per-swarm instances avoid global bottleneck. |
| `BayesInstance` | Single-threaded per receiving swarm — signals processed sequentially per receiver |
| `BeliefSet` | Immutable. Current reference via `volatile` field with compare-and-swap update pattern |
| `MultiSwarmRegistry` | `ConcurrentHashMap` for in-memory implementation |

## Hierarchical Composition

When `SwarmDescriptor.parentSwarmId` is non-null, the swarm participates in a hierarchical composition. Hierarchical multi-swarm differs from agent-level `HierarchicalTopology` — the latter coordinates agents within a single swarm via parent-child agent relationships. Multi-swarm hierarchical composition coordinates swarm instances as units.

**Scope of tiered protocol:**
- L0–L3 applies between **siblings** (children of the same parent). Peer swarms coordinate via the full tiered protocol.
- Parent↔child uses an **observer pattern**: parent subscribes to all child signals at L0 (no filtering — parent sees everything from its children). Parent does NOT use L1 relevance scoring for child signals since all child outputs are relevant to the parent's scope.
- Child swarms do NOT see sibling signals directly — coordination between siblings goes through the tiered protocol, not the parent.

**Convergence:** `CrossSwarmConvergenceEvaluator` treats hierarchical relationships as **bottom-up** — a parent swarm cannot converge until all children have converged. Sibling convergence is independent.

**Escalation:** A child swarm's L2 conflict can escalate to the parent's L3 scope. The parent's mediator has visibility into all children and can resolve cross-child conflicts with broader context.

## YAML Surface

```yaml
topology:
  pattern: multi-swarm
  authority: coordinator
  swarms:
    analysis:
      pattern: swarm
      capabilities: [data-analysis, pattern-detection]
    remediation:
      pattern: hive
      capabilities: [remediation, verification]
      roles: [analyst, verifier]
  coordination:
    relevanceThreshold: 0.7
    escalationThreshold: 0.8
    convergenceThreshold: 0.85
```

**`TopologySpec.MultiSwarm`** added to the existing sealed interface in `agentic-yaml` module (`io.casehub.agency.agentic.yaml.spec.TopologySpec`), alongside the existing variants (Swarm, Hive, Mesh, Many, Distributed):
```java
record MultiSwarm(
    @Nullable String authority,
    Map<String, TopologySpec> swarms,
    @Nullable CoordinationSpec coordination
) implements TopologySpec {}
```

`TopologySpec` lives in the `agentic-yaml` module (not `agency-core`). The sealed interface already exists with 5 variants. Adding `MultiSwarm` follows the established pattern — new variant, new `@Type` annotation in the `@JsonSubTypes` list.

**`MultiSwarmTopologyCompiler`** compiles the YAML spec into a `MultiSwarmTopology`, recursively compiling child swarm specs via the existing topology compilers (`HiveTopologyCompiler`, `DistributedTopologyCompiler`, etc.).

## Degradation

| Failure | Fallback |
|---------|----------|
| BJT propagation error | Fall back to L0 predicate matching only — signals pass at **normal** priority (no amplification). Over-inclusive but bounded by the predicate filter. |
| BeliefSet contraction error | Skip conflict detection, escalate directly to L3 (over-escalation, safe) |
| L3 LLM budget exhausted | Per-type heuristic resolution (see §L3 fallback table) |
| L3 LLM invocation error | Log + per-type heuristic resolution. Swarms proceed with best-effort fallback. |

The `MultiSwarmRegistry` is a required dependency of `MultiSwarmTopology` — registry unavailability is a construction-time error (builder rejects null), not a runtime degradation scenario.

## Existing Topology Extraction

As part of this work, the `SwarmCoordinationEvent` sealed hierarchy moves from agency to engine-api. All existing topology implementations in agency update their imports. This is the first step toward cleaner engine/agency separation for topology infrastructure.

Post-implementation audit to verify the seam is clean and identify further extraction candidates.

## Test Strategy

Filed as agency#423. Behavioral e2e tests across all tiers:
- L0 signal delivery, filtering, and cold start replay
- L1 BJT relevance scoring with evidence accumulation via `OnlineParameterUpdater`
- L1→L2 escalation gate threshold crossing
- L2 `BeliefSet.revise()` conflict detection with `ConsistencyChecker<SwarmConclusion>`
- L3 LLM mediation (mocked AgentProvider)
- Full tiered path scenarios (handoff, conflict, hierarchical, resource contention)
- Degradation fallbacks (L1 failure → L0-only, L3 budget exhaustion → heuristic)
- Registry lifecycle including deregistration cleanup
- Thread safety: concurrent signal publishing and scoring
- Hierarchical composition: parent observer, sibling tiered protocol, bottom-up convergence

No mocks of core coordination types. Mock only external boundaries (AgentProvider, engine SPIs).

## References

- agency#363 — issue
- agency#423 — behavioral e2e test issue
- agency#285 — original issue (deferred)
- `SwarmCoordinatorBuilder.java` — single-swarm builder pattern
- `CentralisedTopology.java` — centralised coordination pattern
- `DistributedTopology.java` — distributed coordination pattern (most recent topology)
- `TopologySpec.java` (agentic-yaml) — YAML sealed interface
- `SwarmCoordinationEvent.java` — event sealed hierarchy (to be moved to engine-api)
- `SwarmCoordinationListener.java` (engine-api) — lifecycle SPI
- `BeliefSet.java` — AGM belief revision
- `ConsistencyChecker.java` — functional interface for consistency checking
- `Belief.java` — belief record (key, value, entrenchment)
- `MultiAgentComposition` (neocortex inference-bayes) — network structure metadata
- `NetworkComposition` (neocortex inference-bayes) — slot/link DAG composition
- `BayesInstance` (neocortex inference-bayes) — incremental junction tree runtime
- `OnlineParameterUpdater` (neocortex inference-bayes) — streaming CPT updates (synchronized)
- `ExplanationEngine` (neocortex inference-bayes) — evidence influence ranking
- `NegotiationProtocol`/`ConversationProtocol` — channel protocols for L3
- `CoalitionProposal`/`CoalitionEvaluator` — potential cross-swarm team assembly
- `GraduatedTopology.java` — graduated autonomy (distinct concept — per-agent autonomy levels, not inter-swarm coordination tiers)
