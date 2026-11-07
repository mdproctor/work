# Multi-Swarm Coordination — Design Spec

**Issue:** agency#363 (deferred from #285)
**Branch:** issue-364-swarm-coordination
**Date:** 2026-11-07

## Overview

Coordination across multiple swarm instances running within the same case or across cases. Three use cases — same-case specialisation, cross-case collaboration, and hierarchical composition — served by a single layered abstraction.

The design follows two architectural principles:
1. **Graduated coordination** — each coordination concern uses the cheapest mechanism that can handle it, from zero-cost broadcast (L0) to expensive LLM mediation (L3).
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
    List<SwarmDescriptor> allActive();
    List<SwarmDescriptor> children(UUID parentSwarmId);
}
```

**`SwarmCoordinationListener` extension** — add `swarmId` to all callbacks:
```java
default void onProgressUpdated(UUID caseId, UUID swarmId, SwarmProgress progress) {}
default void onMemberCompleted(UUID caseId, UUID swarmId, String agentId, Object result) {}
// etc. for all 7 callbacks
```

**Move `SwarmCoordinationEvent`** sealed hierarchy from agency to engine-api — it contains only engine-api types.

**`CrossSwarmConvergenceEvaluator`** — SPI for structural convergence:
```java
@FunctionalInterface
public interface CrossSwarmConvergenceEvaluator {
    ConvergenceSignal evaluate(Map<UUID, SwarmProgress> swarmProgress);
}
```

### Engine runtime additions

- In-memory `MultiSwarmRegistry` implementation (per-case scoped)
- `SwarmProvisioner` passes `swarmId` through all `SwarmCoordinationListener` callbacks
- Default `CrossSwarmConvergenceEvaluator` — all swarms individually converged = overall converged

### Agency additions

Everything below sits in a new package: `io.casehub.agency.orchestration.multiswarm`.

## Graduated Coordination Protocol

### L0 — Shared Observation Space

All swarms publish progress and findings to a shared `EventStreamBus<MultiSwarmSignal>`. Pure rule-based predicate matching on capability tags for routing.

```java
public record MultiSwarmSignal(
    UUID sourceSwarmId,
    String signalType,   // "finding", "progress", "completion", "resource-claim"
    Set<String> domainTags,
    Object payload,
    long timestamp
) {}
```

Each swarm subscribes to the bus with a predicate based on its declared interests. Zero inference cost.

**Cold start:** On late registration, replay recent signals from the bus (bounded window via `EventAccumulator.peekBuffer()`).

### L1 — Bayesian BJT Relevance Scoring

When an L0 signal passes the predicate filter, the BJT scores its relevance to the receiving swarm.

**Network structure:** Per-swarm `BayesInstance` with nodes for:
- `CapabilityOverlap` — fraction of shared capabilities between source and receiver
- `DomainMatch` — domain tag intersection
- `SignalStrength` — source signal confidence
- `HistoricalRelevance` — past signals from this source that led to action
- **`Relevant`** — target query node

The BJT computes `P(Relevant | observations)` via incremental propagation. Signals above a configurable threshold are **amplified** — passed to the swarm's coordinator with elevated priority.

**Learning:** When an amplified signal leads to a useful action (positive feedback) or is ignored (negative), the `OnlineParameterUpdater` adjusts CPTs with exponential decay. Future similar signals score higher or lower accordingly.

### L1→L2 — Bayesian Escalation Gate

A separate BJT network accumulates evidence for escalation:
- `ConflictIndicators` — contradictory conclusions from different swarms
- `ResourceContention` — overlapping agent claims
- `DependencySignals` — one swarm's output is another's input
- **`EscalateNeeded`** — target query node

Multiple weak signals update the posterior incrementally. Escalation triggers when `P(EscalateNeeded)` crosses threshold. This naturally handles the "three weak signals = one strong signal" pattern.

### L2 — Conflict Detection + Direct Notification

When the escalation gate triggers, two things happen:

1. **BeliefSet conflict detection:** The swarm's conclusions are modelled as beliefs in a `BeliefSet<SwarmConclusion>`. `AGM contraction` identifies which beliefs contradict. This gives the L3 mediator structured input (which beliefs conflict, what minimum contraction resolves it) rather than raw signals.

2. **Direct notification:** A targeted one-shot notification to the specific swarm(s) involved. Lighter than a full channel — just a signal with a payload and priority.

```java
public record CrossSwarmNotification(
    UUID sourceSwarmId,
    UUID targetSwarmId,
    NotificationType type,  // CONFLICT, DEPENDENCY, RESOURCE_CONTENTION, HANDOFF
    Object payload,
    double confidence       // from BJT posterior
) {}
```

**MultiAgentComposition (neocortex):** Each swarm gets its own junction tree in a `MultiAgentComposition`. Common knowledge variables are shared. `BeliefDivergence` detection (KL divergence between swarm junction trees) feeds into BeliefSet contraction — high divergence on shared variables indicates a conflict worth escalating.

### L3 — LLM-Mediated Resolution

When L2 confirms a conflict or joint decision is needed, open a channel with a protocol:

- **Conflict resolution:** `NegotiationProtocol` between swarm coordinators. LLM reasons about each swarm's position, proposes resolution.
- **Joint decision:** `ConversationProtocol` with convergence detection.
- **Resource negotiation:** `NegotiationProtocol` with `AcceptancePolicy`.

The `ExplanationEngine` from neocortex provides the LLM mediator with ranked evidence influence — which signals most strongly support each swarm's position.

**Budget:** L3 calls are governed by the existing `AutonomyBudgetPool`. When budget is exhausted, fall back to heuristic resolution (last-writer-wins or merge-without-synthesis).

## MultiSwarmTopology

Single `CoordinationTopology` implementation with optional LLM enhancement.

```java
public class MultiSwarmTopology implements CoordinationTopology {
    private final MultiSwarmRegistry registry;
    private final EventStreamBus<MultiSwarmSignal> signalBus;
    private final MultiAgentComposition bjtComposition;  // neocortex
    private final BeliefSet<SwarmConclusion> beliefSet;
    private final @Nullable AgentProvider agentProvider;  // optional LLM
    
    // L0: rule-based signal routing
    // L1: BJT relevance scoring via bjtComposition
    // L2: BeliefSet conflict detection + notification
    // L3: LLM mediation (only if agentProvider != null)
}
```

### Configuration

```java
MultiSwarmTopology.builder()
    .registry(registry)
    .relevanceThreshold(0.7)
    .escalationThreshold(0.8)
    .convergenceThreshold(0.85)
    .agentProvider(provider)  // optional — enables L3
    .build();
```

### Event Flow

1. Engine fires `SwarmCoordinationEvent` per swarm (now with `swarmId`)
2. `MultiSwarmListenerBridge` (agency, implements `SwarmCoordinationListener`) receives events from all swarms
3. Events published as `MultiSwarmSignal` to the shared bus (L0)
4. Each swarm's BJT scores incoming signals (L1)
5. Amplified signals feed the escalation gate (L1→L2)
6. On escalation: BeliefSet conflict detection + notification (L2)
7. On confirmed conflict: LLM mediation via channel (L3, if available)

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

**`TopologySpec.MultiSwarm`** added to the sealed interface:
```java
record MultiSwarm(
    @Nullable String authority,
    Map<String, TopologySpec> swarms,
    @Nullable CoordinationSpec coordination
) implements TopologySpec {}
```

**`MultiSwarmTopologyCompiler`** compiles the YAML spec into a `MultiSwarmTopology`, recursively compiling child swarm specs via the existing topology compilers.

## Degradation

| Failure | Fallback |
|---------|----------|
| BJT propagation error | Skip L1 scoring, pass all L0 signals through (over-amplification, safe) |
| BeliefSet contraction error | Skip conflict detection, escalate directly to L3 (over-escalation, safe) |
| L3 LLM budget exhausted | Heuristic resolution (merge without synthesis) |
| L3 LLM invocation error | Log + continue without resolution. Swarms proceed independently. |
| Registry unavailable | Fall back to case-scoped implicit discovery |

## Existing Topology Extraction

As part of this work, the `SwarmCoordinationEvent` sealed hierarchy moves from agency to engine-api. All existing topology implementations in agency update their imports. This is the first step toward cleaner engine/agency separation for topology infrastructure.

Post-implementation audit to verify the seam is clean and identify further extraction candidates.

## Test Strategy

Filed as agency#423. Behavioral e2e tests across all graduation levels:
- L0 signal delivery and filtering
- L1 BJT relevance scoring with evidence accumulation
- L1→L2 escalation gate threshold crossing
- L2 BeliefSet conflict detection with AGM contraction
- L3 LLM mediation (mocked AgentProvider)
- Full graduated path scenarios (handoff, conflict, hierarchical, resource contention)
- Degradation fallbacks
- Registry lifecycle

No mocks of core coordination types. Mock only external boundaries (AgentProvider, engine SPIs).

## References

- agency#363 — issue
- agency#423 — behavioral e2e test issue
- agency#285 — original issue (deferred)
- `SwarmCoordinatorBuilder.java` — single-swarm builder pattern
- `CentralisedTopology.java` — centralised coordination pattern
- `DistributedTopology.java` — distributed coordination pattern (most recent topology)
- `TopologySpec.java` — YAML sealed interface
- `SwarmCoordinationEvent.java` — event sealed hierarchy (to be moved to engine-api)
- `SwarmCoordinationListener.java` (engine-api) — lifecycle SPI
- `BeliefSet.java` — AGM belief revision
- `MultiAgentComposition` (neocortex inference-bayes) — multi-agent BJT inference
- `BayesInstance` (neocortex inference-bayes) — incremental junction tree runtime
- `OnlineParameterUpdater` (neocortex inference-bayes) — streaming CPT updates
- `ExplanationEngine` (neocortex inference-bayes) — evidence influence ranking
- `NegotiationProtocol`/`ConversationProtocol` — channel protocols for L3
- `CoalitionProposal`/`CoalitionEvaluator` — potential cross-swarm team assembly
