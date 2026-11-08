# HANDOFF — casehub-agency

## Last Session

Full multi-swarm coordination implementation, review, and BJT validation across three repos (agency, engine, neocortex). All pushed to remotes.

### What was built
- **14-task implementation** (#363): engine SPIs (SwarmDescriptor, MultiSwarmRegistry, CrossSwarmConvergenceEvaluator, SwarmCoordinationListener swarmId overloads, SwarmCoordinationEvent migration) + agency multiswarm package (CoordinationBus, MultiSwarmSignal, DomainConsistencyChecker, MultiSwarmListenerBridge, CrossSwarmOutcomeDecorator, MultiSwarmTopology with L0-L2 tiered protocol, YAML surface)
- **12-finding code review** (#424): pipeline wiring gap (F1, critical — components existed but weren't connected), concurrency fix (AtomicReference), lifecycle management (AutoCloseable), and 9 other fixes
- **Strategy pattern**: RelevanceScorer/EscalationGate interfaces with WeightedRelevanceScorer (default, with online learning) and BjtRelevanceScorer (Bayesian junction tree, conditional independence)
- **BJT validation** (#437): 87 parameterized tests + 18 adversarial tests = 105 BJT-specific tests. 22K+ exhaustive input space scan. Both strategies proven for calibration, monotonicity, dimensional independence, discrimination, and online learning
- **neocortex#856 fix**: OnlineParameterUpdater had two bugs — uniform pseudo-count initialization destroyed CPT on first update, and in-place clique potential re-initialization corrupted junction tree state. Fixed with CPT-seeded counts + tree rebuild

### Key design decisions
- BJT scoring is generalised (domain-agnostic structural features), no per-domain training needed
- DomainConsistencyChecker uses entity:state convention — pluggable for domains with different formats
- Weighted scoring is the default (simple, proven, learning works). BJT is opt-in for conditional independence value
- L3 LLM mediation designed-for but deferred until a consumer needs it

## Immediate Next Step

**agency#423 — behavioral e2e tests.** Must complete before any consumer integrates multi-swarm. Tests the public API contract (builder → register → publish → drain) as a consumer would use it. Seven scenarios defined in the issue body.

After #423: first consumer integration (quarkmind-sc2 suggested — two swarms for macro/micro strategy coordination).

## Open Issues

| # | Title | Priority |
|---|-------|----------|
| **#423** | Behavioral e2e tests | **HIGH** — prerequisite for consumer use |
| #438 | L3 LLM-mediated conflict resolution | Low |
| #439 | VocabularyRegistry-backed ConsistencyChecker | Low |
| #440 | Counterfactual learning for scoring/routing | Low |

## Cross-Module

- **engine** — 8 commits landed on main (SwarmDescriptor, MultiSwarmRegistry SPI, SwarmCoordinationListener swarmId overloads, CrossSwarmConvergenceEvaluator, InMemoryMultiSwarmRegistry, AllConvergedEvaluator, SwarmCoordinationEvent migration). All pushed.
- **neocortex** — 2 commits landed on main (OnlineParameterUpdater fix). Pushed.
- **neocortex#856** — closed, fix verified with 105 agency-side tests

## References

- Design spec: `~/claude/public/casehub/agency/specs/issue-364-swarm-coordination/2026-11-07-multi-swarm-coordination-design.md`
- Implementation plan: `~/claude/public/casehub/agency/plans/2026-11-07-multi-swarm-coordination.md`
- Blog: `blog/2026-11-07-mdp04-when-swarms-need-to-talk.md` (design), `blog/2026-11-08-mdp01-the-pipeline-that-wasnt-connected.md` (implementation)
- Slot: `~/claude/casehub/slots/223/` (agency + engine + neocortex clones)
