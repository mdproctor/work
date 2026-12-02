## D1: Delete API shape

**Choice:** Add `default void deleteByCaseAndWorkerAndType(UUID caseId, String workerId, CaseHubEventType type, String tenancyId)` to `EventLogRepository` as a default no-op, with real implementations in all backends
**Alternatives:**
- Soft-delete via a status flag — more reversible but adds column, query complexity, and no consumer needs history of deleted checkpoints
- Generic `delete(EventLogQuery)` — over-engineered for a single call site; expands the blast radius of the delete API beyond what's needed
**Rationale:** Mirrors the existing `findByCaseAndWorkerAndType` signature exactly. Default no-op preserves backward compatibility — existing implementations that don't override it silently do nothing (same as today's stub). The three real backends (InMemory, JPA, SpringJPA) each get a real implementation.
**Trade-offs:** Hard delete is irreversible, but checkpoints are transient operational state — there's no audit or compliance requirement to retain them after terminal completion.
**Sources:** `EventLogRepository.java:58-59`, `PatternCheckpointStore.java:61-65`, `CheckpointingListener.java:128-135`
**Exploration:** quick
**Status:** captured
