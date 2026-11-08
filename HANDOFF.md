# HANDOFF — casehub-agency

## Last Session

Multi-swarm coordination: full implementation, code review (12 findings fixed), BJT validation suite (87 tests + 22K adversarial points), neocortex#856 engine bug found and fixed, strategy pattern (weighted + BJT), lock-free scoring path. Three repos touched (agency, engine, neocortex), all pushed to remotes.

### Key outcomes
- **14-task implementation** (#363): engine SPIs + agency multiswarm package with tiered L0-L2 coordination protocol
- **12-finding code review** (#424): critical pipeline wiring gap, concurrency fixes, lifecycle management
- **Strategy pattern**: `RelevanceScorer`/`EscalationGate` interfaces with `WeightedRelevanceScorer` (default, online learning) and `BjtRelevanceScorer` (BJT, conditional independence)
- **BJT validation** (#437): 69 parameterized + 18 adversarial tests. Calibration, monotonicity, discrimination, online learning, 22K exhaustive input scan, threshold fragility, concurrent thread safety
- **neocortex#856 fixed**: `OnlineParameterUpdater.initializeStats` destroyed CPT on first update (uniform pseudo-counts), `reinitializeCliquePotentials` corrupted junction tree in-place. Fixed with CPT-seeded counts + tree rebuild
- **Lock-free scoring**: `getInstanceSnapshot()` on `OnlineParameterUpdater` — volatile tree read without lock. Score path has zero contention

### Design decisions
- BJT is generalised (domain-agnostic structural features), no per-domain training needed
- `DomainConsistencyChecker` uses `entity:state` convention — pluggable via `.consistencyChecker()`
- Per-call `getInstanceSnapshot()` is correct for 5-variable network (all evidence changes every call, 3-clique tree). Architecture supports stored instances for larger networks
- Weighted is the default. BJT is opt-in for conditional independence value (30/49 mixed-region points diverge >5%)

## Immediate Next Step

**agency#423 — behavioral e2e tests.** Must complete before any consumer integrates multi-swarm. Tests the public API contract as a consumer would use it. Seven scenarios in the issue body.

After #423: first consumer integration (quarkmind-sc2 suggested).

## Open Issues

| # | Title | Priority |
|---|-------|----------|
| **#423** | Behavioral e2e tests | **HIGH** — prerequisite for consumer use |
| #438 | L3 LLM-mediated conflict resolution | Low |
| #439 | VocabularyRegistry-backed ConsistencyChecker | Low |
| #440 | Counterfactual learning for scoring/routing | Low |

## Cross-Module

- **engine** — 8 commits on main, pushed
- **neocortex** — 4 commits on main (OnlineParameterUpdater fix + getInstanceSnapshot), pushed
- **agency** — all on main, pushed

## References

- Design spec: `~/claude/public/casehub/agency/specs/issue-364-swarm-coordination/2026-11-07-multi-swarm-coordination-design.md`
- Blog: `blog/2026-11-07-mdp04-when-swarms-need-to-talk.md` (design), `blog/2026-11-08-mdp01-the-pipeline-that-wasnt-connected.md` (review), `blog/2026-11-08-mdp02-proving-the-bayesian-layer.md` (BJT validation)
- Slot: `~/claude/casehub/slots/223/` (agency + engine + neocortex clones)
