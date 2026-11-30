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

## D2: FailurePolicy retry locus

**Choice:** Implement retry/backoff/exhaustion logic in the driver loop (`executeIteration` / `dispatchAgents`)
**Alternatives:**
- Agent invocation wrapper — wrap `invokeAgent()` with retry. Cleaner separation but hides retries from listeners and aggregation; the driver sees only the final attempt's result.
**Rationale:** Retry in the main loop keeps the retry cycle visible to listeners (each attempt triggers `onAgentDispatched`/`onAgentResult`), and matches how routing failure is already handled at the same level. The driver already manages iteration state; retry is a sub-iteration within that.
**Trade-offs:** Makes `dispatchAgents` more complex. Acceptable because backoff/retry is inherently a loop concern.
**Sources:** FailurePolicy.java, AbstractExecutionDriver.java:180-246, issue #561 finding A6
**Exploration:** quick
**Status:** captured
