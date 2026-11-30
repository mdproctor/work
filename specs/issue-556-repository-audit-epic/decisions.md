# Decisions — #561 Execution Results, Failure Policy and Degradation

## D1: Aggregation result plumbing to termination

**Choice:** Add `Optional<AggregationResult> aggregationResult` to `TerminationContext`
**Alternatives:**
- Broader RunContext visibility — termination strategies receive a view of RunContext. More flexible but couples termination to internal driver state.
**Rationale:** Direct field addition is minimal, matches how judgment feedback already flows. TerminationContext is the natural carrier — it already holds results, iteration count, and elapsed time.
**Trade-offs:** Each new piece of state needs an explicit field rather than a catch-all context. Acceptable because TerminationContext's fields are stable and few.
**Sources:** AbstractExecutionDriver.java:142-143, TerminationContext.java, issue #561 finding A5
**Exploration:** quick
**Status:** captured
