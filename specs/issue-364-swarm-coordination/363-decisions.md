# Decisions — #363 Multi-Swarm Coordination

## D1: Use case scope

**Choice:** All three patterns — same-case specialisation, cross-case collaboration, hierarchical composition — with a layered core abstraction. Same-case specialisation as the first concrete implementation.
**Alternatives:**
- Same-case only — simplest, but limits the abstraction. Cross-case and hierarchical would require redesign.
- Cross-case first — harder coordination problem, premature without same-case foundation.
- Hierarchical first — natural composition but assumes the base coordination layer exists.
**Rationale:** The core abstraction (registry, graduated protocol, BJT scoring) is the same across all three patterns. Designing for all three from the start avoids rework. Same-case is the simplest consumer to validate the design.
**Trade-offs:** Larger design surface. Mitigated by layering — each pattern composes the same primitives.
**Sources:** agency#363 (deferred from #285), existing topology infrastructure
**Exploration:** quick
**Status:** captured

## D2: Inter-swarm communication — graduated coordination protocol

**Choice:** Four-level graduated coordination protocol with rules + Bayesian BJT + LLM:
- L0: Shared observation space (EventStreamBus, rule-based predicate matching)
- L1: Bayesian BJT relevance scoring (neocortex incremental junction tree)
- L1→L2: Bayesian escalation gate (evidence accumulation, threshold crossing)
- L2: BeliefSet (AGM) conflict detection + direct notification
- L3: LLM-mediated conflict resolution via negotiation/conversation channels
**Alternatives:**
- Pure stigmergy — decoupled but no urgency, no targeting, no conflict resolution.
- Pure channels — explicit but creates coupling, doesn't scale for many-to-many.
- Binary hybrid (stigmergy + escalation channel) — treats escalation as binary; doesn't recognize the gradient of coordination intensity.
**Rationale:** First-principles analysis of coordination concerns (awareness, observation sharing, conflict detection, resource negotiation, handoff, joint decision) revealed six concerns spanning a gradient from fully decoupled to tightly coupled. Each level uses the cheapest mechanism that can handle its concerns. Maps cleanly to existing infrastructure.
**Trade-offs:** More complex protocol than binary hybrid. Mitigated by each level being independently testable and the Bayesian layer being microsecond-cheap.
**Depends on:** D5 (neocortex BJT), D6 (BeliefSet)
**Sources:** EventStreamBus, StigmergyWriter, NegotiationProjection, ConversationProjection, EmissionPolicy (threshold gating pattern)
**Exploration:** deep-analysis
**Status:** captured

## D3: Swarm discovery — registry-based

**Choice:** A SwarmRegistry tracks active swarm instances with declared interests/capabilities. Swarms register on creation, deregister on completion. Supports dynamic interest updates (interests evolve as swarms work).
**Alternatives:**
- Stigmergy-based discovery — swarms discover each other through signal observation. Emergent but slow.
- Case-scoped implicit — swarms in same case automatically know each other. Simplest but limits cross-case.
**Rationale:** Registry gives explicit knowledge of active swarms, feeding the BJT relevance classifier with declared interests for prior computation. Dynamic interest updates handle the case where swarms discover new concerns during work.
**Trade-offs:** Central registry is a coordination point. Mitigated by being lightweight (in-memory, per-case), and the registry itself is mechanical — no LLM.
**Sources:** TopologyDescriptor (engine-api), SwarmCoordinationListener lifecycle
**Exploration:** quick
**Status:** captured

## D4: Meta-coordinator — rules + Bayesian BJT with LLM escalation

**Choice:** Deterministic rules for L0 signal routing. Neocortex BJT for L1 relevance scoring and L1→L2 escalation gating. LLM only for L3 judgment calls (conflict resolution, joint decisions).
**Alternatives:**
- Full LLM meta-coordinator — LLM reasons about all cross-swarm state. Expensive for high-frequency L0-L1 operations.
- No meta-coordinator — each swarm handles cross-swarm signals independently. Simpler but no coordinated conflict detection.
**Rationale:** L0-L1 operations are high-frequency, low-stakes probability estimates — exactly what BJT handles efficiently (microseconds vs seconds for LLM). LLM reserved for rare L3 judgment calls where the cost is justified.
**Trade-offs:** BJT model needs to be designed per multi-swarm deployment. Mitigated by neocortex's LLM network elicitation capability for bootstrapping.
**Depends on:** D5 (neocortex BJT)
**Sources:** neocortex inference-bayes (BayesInstance, MultiAgentComposition, OnlineParameterUpdater)
**Exploration:** deep-analysis
**Status:** captured

## D5: Bayesian implementation — neocortex BJT with BeliefSet for conflicts

**Choice:** Neocortex incremental BJT for L0-L1 relevance scoring and escalation gating. Agency's BeliefSet (AGM belief revision) for L2 conflict detection where formal contradiction identification adds value.
**Alternatives:**
- Standalone Bayesian model — lighter but misses conditional independence structure, no message passing.
- BeliefSet everywhere — heavier machinery than needed for probability tracking at L0-L1.
**Rationale:** BJT provides proper conditional independence structure and efficient incremental message passing. Three-tier propagation (no-op, dirty subtree, fast retraction) handles the high-frequency L1 updates efficiently. MultiAgentComposition gives per-swarm junction trees with common knowledge and belief divergence detection. BeliefSet adds formal contradiction identification (expand/contract/revise) which the BJT doesn't do.
**Trade-offs:** Two reasoning systems (BJT + BeliefSet). Mitigated by clear separation of concerns: BJT for probability, BeliefSet for logical consistency.
**Sources:** neocortex inference-bayes (BayesInstance, MultiAgentComposition, OnlineParameterUpdater, ExplanationEngine), agency BeliefSet<T> (deliberation/belief)
**Exploration:** quick
**Status:** captured

## D6: Topology structure — single topology with optional LLM enhancement

**Choice:** One MultiSwarmTopology with a mechanical core. LLM features activate when AgentProvider is available (L3 mediation, LLM-guided re-formation). Without it, topology works fully at L0-L2 using BJT + BeliefSet + rules.
**Alternatives:**
- Two topology types (MechanicalMultiSwarm + LlmMultiSwarm) — cleaner separation but more types to maintain.
**Rationale:** Matches single-swarm pattern where SwarmCoordinatorBuilder's heuristic fallback handles LLM unavailability. Optional enhancement is the established pattern.
**Trade-offs:** Single type handles both paths. Mitigated by clean internal separation (mechanical core + optional LLM layer).
**Sources:** SwarmCoordinatorBuilder (buildTopology with heuristic fallback), SwarmFallbackStrategy
**Exploration:** quick
**Status:** captured

## D7: Engine/agency boundary — mechanical base in engine

**Choice:** Push mechanical multi-swarm infrastructure to engine. Engine owns identity, lifecycle, raw events. Agency owns coordination logic (BJT, BeliefSet, LLM).

Engine-api additions:
- SwarmDescriptor (swarm identity record)
- MultiSwarmRegistry SPI (register/deregister/query)
- Extend SwarmCoordinationListener with swarmId parameter
- CrossSwarmConvergenceEvaluator SPI (structural convergence)
- Move SwarmCoordinationEvent sealed hierarchy (contains only engine-api types)

Agency keeps:
- CoordinationTopology interface and all implementations
- All LLM strategies, budget, degradation
- BJT relevance scoring, BeliefSet conflict detection
- Graduated coordination protocol, L3 mediation

Post-implementation audit to verify seam is clean.
**Alternatives:**
- Keep everything in agency — simpler delivery but violates engine=mechanical, agency=LLM principle.
- Defer engine push — build in agency first, extract later. Avoids cross-repo work but creates debt.
**Rationale:** Engine=mechanical, agency=LLM is a standing architectural principle. Swarms existed before LLMs. The registry, event routing, and structural convergence are mechanical concepts.
**Trade-offs:** Cross-repo implementation. Mitigated by using slot 220 with both repos.
**Sources:** engine-api SwarmCoordinationListener, SwarmProvisioningAdvisor, TopologyType, TopologyDescriptor
**Exploration:** deep-analysis
**Status:** captured

## D8: Execution approach — slot 220, single pass

**Choice:** Implement in slot 220 (~/claude/casehub/slots/220/) with both agency and engine clones. Single pass — engine extraction and multi-swarm implementation together. No phased delivery.
**Alternatives:**
- Phased — build in agency first, extract to engine later. Avoids blocking on engine but creates temporary architectural debt.
- Wait for engine — don't start until engine is free. Delays all work.
**Rationale:** Slot 220 already has both repos on main. Working in the slot avoids blocking either canonical repo. IntelliJ workspace refactoring available for cross-repo moves.
**Trade-offs:** Larger single deliverable. Mitigated by slot isolation — doesn't block other work in either repo.
**Sources:** ~/claude/casehub/slots/220/ (agency + engine clones on main)
**Exploration:** quick
**Status:** captured

## D9: YAML surface

**Choice:** Add TopologySpec.MultiSwarm to the sealed interface alongside Swarm, Hive, Mesh, Many, Distributed. Compiled via MultiSwarmTopologyCompiler.
**Alternatives:**
- API-only — add YAML later. Breaks parity with other topologies.
**Rationale:** Every other topology has a YAML surface. Consistency is a platform convention.
**Trade-offs:** More upfront work. Mitigated by established compiler patterns.
**Sources:** TopologySpec sealed interface, HiveTopologyCompiler, DistributedTopologyCompiler
**Exploration:** quick
**Status:** captured

## D10: Testing — separate behavioral e2e issue

**Choice:** Filed agency#423 for thorough behavioral end-to-end tests. Tests must verify runtime behavior (signal delivery, BJT score updates, escalation triggers, conflict detection outcomes), not just structural loading. No mocks of core coordination types.
**Alternatives:**
- Inline tests only — test as we build each type. Risks missing cross-component behavioral interactions.
**Rationale:** The graduated protocol's value is in the *interaction* between levels — L0 signal → L1 classification → L2 escalation → L3 resolution. These interactions must be tested end-to-end.
**Trade-offs:** Separate issue adds coordination overhead. Mitigated by clear test scenario specification in #423.
**Sources:** agency#423
**Exploration:** quick
**Status:** captured
