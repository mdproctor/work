# HANDOFF — casehub-agency

## Last Session

Completed full design cycle for agency#363 — multi-swarm coordination across swarm instances. 14 decisions captured, light decision review (12 findings, 2 false alarms dismissed, 5 new decisions added), standard spec review (3 rounds, 26 issues, 23 verified and fixed). Implementation plan written with 14 tasks across 3 batches.

Key design decisions:
- Tiered coordination protocol (L0-L3): rules at L0, neocortex BJT for L1 relevance scoring and L1→L2 escalation, AGM BeliefSet for L2 conflict detection, optional LLM for L3 mediation
- Engine/agency boundary: engine owns identity (SwarmDescriptor), registry (MultiSwarmRegistry SPI), lifecycle events (SwarmCoordinationListener+swarmId), convergence (CrossSwarmConvergenceEvaluator). Agency owns coordination intelligence (BJT, BeliefSet, LLM mediation, MultiSwarmTopology)
- Single MultiSwarmTopology with optional LLM enhancement — mechanical L0-L2 works without AgentProvider
- New CoordinationBus (not EventStreamBus — wrong abstraction per spec review)
- DomainConsistencyChecker using eidos VocabularyRegistry for contradiction detection
- v1 scope: same-case specialisation + hierarchical composition. Cross-case designed-for but deferred.

Filed agency#423 for behavioral e2e tests (separate from implementation).

## Immediate Next Step

Execute the implementation plan in slot 220 (`~/claude/casehub/slots/220/`). Both engine and agency clones are on main.

```
work-slot next
```

Or start a session targeting slot 220 and run:
```
executing-plans ~/claude/public/casehub/agency/plans/2026-11-07-multi-swarm-coordination.md
```

Batch 1 (Engine Foundation) must complete first — agency Batch 2 depends on the engine-api types.

## Cross-Module

- **engine** — SwarmDescriptor, MultiSwarmRegistry SPI, SwarmCoordinationListener swarmId extension, TopologyType.MULTI_SWARM, CrossSwarmConvergenceEvaluator, SwarmCoordinationEvent migration from agency. All in slot 220 engine clone.
- **engine#1259** — SwarmCoordinationListener impl needed for real lifecycle events (pre-existing)
- **connectors#188** — SherpaVoicePlatform adapter (pre-existing)
- **neocortex inference-bayes** — provided dependency for BJT types (BayesNetworkBuilder, OnlineParameterUpdater, BayesInstance, MultiAgentComposition)
- **eidos-api** — provided dependency for VocabularyRegistry (DomainConsistencyChecker)

## References

- Design spec: `~/claude/public/casehub/agency/specs/issue-364-swarm-coordination/2026-11-07-multi-swarm-coordination-design.md`
- Decisions: `~/claude/public/casehub/agency/specs/issue-364-swarm-coordination/363-decisions.md`
- Implementation plan: `~/claude/public/casehub/agency/plans/2026-11-07-multi-swarm-coordination.md`
- Queue: `~/claude/public/casehub/agency/.queue` (14 tasks injected)
- Spec review: `~/reviews/casehub-agency/363-multi-swarm-spec-20261107-081704/`
- Decision review: `~/reviews/casehub-agency/363-multi-swarm-decision-20261107-081231/`
- Slot 220: `~/claude/casehub/slots/220/` (engine + agency clones on main)
- Test issue: agency#423
