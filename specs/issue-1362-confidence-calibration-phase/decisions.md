## D1: Source diversity — use when present, skip when absent

**Choice:** Use `source-passages` node property when present (import-path nodes), skip for nodes without it (generation-pipeline nodes). Edge count and memory mentions provide the corroboration signal regardless.
**Alternatives:**
- Add passage tracking to generation pipeline first — universalises the signal but adds scope
- Replace with distinct-memory-text count — universally available but requires expensive full memory scan for each node
**Rationale:** The phase should work with what's available. Edge count and memory mentions are the stronger corroboration signals. Source diversity is a refinement when the data exists, not a gate.
**Trade-offs:** Generation-pipeline nodes get a slightly less nuanced score. Acceptable — edge count and memory mentions are sufficient corroboration evidence.
**Sources:** NodeImportPhase.java (sets source-passages), MindMapExtractor (does not set source-passages), issue #1362
**Exploration:** quick
**Status:** captured

## D2: Scoring formula — weighted normalized sum with saturation

**Choice:** Normalize each signal to [0, 1] using `min(1.0, count / saturationThreshold)`, then weighted average. Saturation thresholds configurable. When source diversity is absent, redistribute its weight equally to the other two signals.
**Alternatives:**
- Bayesian update from prior confidence — more principled but harder to tune, signals aren't independent (edge count correlates with memory mentions), and the codebase uses simple scoring patterns
**Rationale:** Interpretable, tunable, matches the existing `GraduationScorer` pattern. Saturation thresholds let the formula adapt per domain without changing the algorithm. The linear saturation curve is easy to reason about and test.
**Trade-offs:** Less statistically rigorous than Bayesian — but the input signals are noisy counts, not probability distributions. Precision beyond the weighted sum isn't justified.
**Sources:** ExperienceConsolidationPhase (GraduationScorer pattern), issue #1362
**Exploration:** quick
**Status:** captured

## D3: Memory mention counting — full scan with per-tick cache

**Choice:** Scan all experience memories once at phase start, build `Map<String, Integer>` of entity name → mention count by parsing `related_entities` attribute. Reuse across all nodes. O(memories) once, not O(memories × nodes).
**Alternatives:**
- Use edge count as proxy, skip memory scanning — simpler but loses the distinction between "mentioned in a memory" and "has a graph edge". Edges are created by consolidation, not raw mentions — a node can be mentioned in 5 memories but only have 2 edges if consolidation merged the rest.
**Rationale:** ExperienceConsolidationPhase already does a full memory scan per tick. The pattern is established and the cost is acceptable. The phase runs at Priority 44 (late), so memory data is complete. Memory mentions and edge count capture different corroboration signals — both are worth having.
**Trade-offs:** Full memory scan per tick. Acceptable given the existing pattern and that the cache amortises it.
**Sources:** ExperienceConsolidationPhase (memory scan pattern), CaseMemoryStore.scan(), Memory.attributes() related_entities format
**Exploration:** quick
**Status:** captured
