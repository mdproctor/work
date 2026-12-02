# Checkpoint Deletion on Terminal Completion — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #578 — Add checkpoint deletion on terminal completion

**Goal:** Wire `PatternCheckpointStore.delete()` through to real event
log deletion so stale checkpoints don't cause incorrect resume behaviour.

**Architecture:** Add `deleteByCaseAndWorkerAndType` as a default no-op
on `EventLogRepository`, implement in all three backends (InMemory, JPA,
SpringJPA), then replace the no-op stub in `PatternCheckpointStore.delete()`.

**Tech Stack:** Java 17, JPA/Hibernate, Spring JPA, JUnit 5, AssertJ

## Global Constraints

- `EventLogRepository` is in engine-common-core — the new method must be
  a `default` method to preserve backward compatibility
- Engine must be installed to local Maven before agency compiles against it
- All engine modifications are on the slot's engine repo at
  `/Users/mdproctor/claude/casehub/slots/223/engine`
- Agency modifications are at `/Users/mdproctor/claude/casehub/slots/223/agency`

---

## Batch 1: EventLogRepository delete API and consumer wiring

### Task 1: Add `deleteByCaseAndWorkerAndType` to SPI and all implementations

**Files:**
- Modify: `/Users/mdproctor/claude/casehub/slots/223/engine/common-core/src/main/java/io/casehub/engine/common/spi/EventLogRepository.java`
- Modify: `/Users/mdproctor/claude/casehub/slots/223/engine/engine-support-core/src/main/java/io/casehub/engine/persistence/memory/InMemoryEventLogRepository.java`
- Modify: `/Users/mdproctor/claude/casehub/slots/223/engine/persistence-hibernate/src/main/java/io/casehub/persistence/jpa/JpaEventLogRepository.java`
- Modify: `/Users/mdproctor/claude/casehub/slots/223/engine/persistence-spring-jpa/src/main/java/io/casehub/persistence/spring/SpringJpaEventLogRepository.java`
- Modify: `/Users/mdproctor/claude/casehub/slots/223/engine/common-core/src/test/java/io/casehub/engine/common/spi/EventLogRepositoryContractTest.java`
- Test: `/Users/mdproctor/claude/casehub/slots/223/engine/engine-support-core/src/test/java/io/casehub/engine/persistence/memory/InMemoryEventLogRepositoryContractTest.java`

**Interfaces:**
- Produces: `EventLogRepository.deleteByCaseAndWorkerAndType(UUID caseId, String workerId, CaseHubEventType type, String tenancyId)` — called by `PatternCheckpointStore.delete()` in Task 2

- [ ] **Step 1: Write the contract test**

Add to `EventLogRepositoryContractTest`:

```java
@Test
void deleteByCaseAndWorkerAndType_removesMatchingEntries() {
    var workerId = "pattern-worker";
    var log = new EventLog();
    log.setCaseId(caseId);
    log.setEventType(CaseHubEventType.PATTERN_CHECKPOINT);
    log.setWorkerId(workerId);
    log.setTimestamp(Instant.now());
    repository().append(log, tenancyId());

    // unrelated entry — different worker
    var other = new EventLog();
    other.setCaseId(caseId);
    other.setEventType(CaseHubEventType.PATTERN_CHECKPOINT);
    other.setWorkerId("other-worker");
    other.setTimestamp(Instant.now());
    repository().append(other, tenancyId());

    repository().deleteByCaseAndWorkerAndType(
        caseId, workerId, CaseHubEventType.PATTERN_CHECKPOINT, tenancyId());

    assertThat(repository().findByCaseAndWorkerAndType(
        caseId, workerId, CaseHubEventType.PATTERN_CHECKPOINT, tenancyId()))
        .isEmpty();
    assertThat(repository().findByCaseAndWorkerAndType(
        caseId, "other-worker", CaseHubEventType.PATTERN_CHECKPOINT, tenancyId()))
        .hasSize(1);
}
```

- [ ] **Step 2: Run the contract test to verify it fails**

Run: `mvn --batch-mode test -pl engine-support-core -Dtest=InMemoryEventLogRepositoryContractTest#deleteByCaseAndWorkerAndType_removesMatchingEntries`

Expected: Compilation error — `deleteByCaseAndWorkerAndType` does not exist on `EventLogRepository`.

- [ ] **Step 3: Add the default method to `EventLogRepository`**

Add after the `findByCaseAndWorkerAndType` method (after line 59):

```java
default void deleteByCaseAndWorkerAndType(
    UUID caseId, String workerId, CaseHubEventType type, String tenancyId) {}
```

- [ ] **Step 4: Implement in `InMemoryEventLogRepository`**

Add after `findByCaseAndWorkerAndType` (after line 143):

```java
@Override
public void deleteByCaseAndWorkerAndType(
    UUID caseId, String workerId, CaseHubEventType type, String tenancyId) {
  rwLock.writeLock().lock();
  try {
    store.values()
        .removeIf(
            e ->
                tenancyId.equals(e.tenancyId)
                    && caseId.equals(e.getCaseId())
                    && workerId.equals(e.getWorkerId())
                    && type == e.getEventType());
  } finally {
    rwLock.writeLock().unlock();
  }
}
```

- [ ] **Step 5: Run the contract test to verify it passes**

Run: `mvn --batch-mode test -pl engine-support-core -Dtest=InMemoryEventLogRepositoryContractTest#deleteByCaseAndWorkerAndType_removesMatchingEntries`

Expected: PASS

- [ ] **Step 6: Implement in `JpaEventLogRepository`**

Add after `findByCaseAndWorkerAndType` (after line 166):

```java
@Override
@Transactional
public void deleteByCaseAndWorkerAndType(
    UUID caseId, String workerId, CaseHubEventType type, String tenancyId) {
  tcm.setTenantContext(tenancyId);
  em.createQuery(
          "DELETE FROM EventLogEntity e"
              + " WHERE e.caseId = :caseId AND e.workerId = :workerId"
              + " AND e.eventType = :type AND e.tenancyId = :tid")
      .setParameter("caseId", caseId)
      .setParameter("workerId", workerId)
      .setParameter("type", type)
      .setParameter("tid", tenancyId)
      .executeUpdate();
}
```

- [ ] **Step 7: Implement in `SpringJpaEventLogRepository`**

Add after `findByCaseAndWorkerAndType` (after line 158):

```java
@Override
public void deleteByCaseAndWorkerAndType(
    UUID caseId, String workerId, CaseHubEventType type, String tenancyId) {
  tcm.setTenantContext(tenancyId);
  em.createQuery(
          "DELETE FROM EventLogEntity e"
              + " WHERE e.caseId = :caseId AND e.workerId = :workerId"
              + " AND e.eventType = :type AND e.tenancyId = :tid")
      .setParameter("caseId", caseId)
      .setParameter("workerId", workerId)
      .setParameter("type", type)
      .setParameter("tid", tenancyId)
      .executeUpdate();
}
```

- [ ] **Step 8: Run all engine tests**

Run: `mvn --batch-mode test -pl common-core,engine-support-core`

Expected: All tests PASS

- [ ] **Step 9: Commit engine changes**

```bash
git -C /Users/mdproctor/claude/casehub/slots/223/engine add \
  common-core/src/main/java/io/casehub/engine/common/spi/EventLogRepository.java \
  common-core/src/test/java/io/casehub/engine/common/spi/EventLogRepositoryContractTest.java \
  engine-support-core/src/main/java/io/casehub/engine/persistence/memory/InMemoryEventLogRepository.java \
  persistence-hibernate/src/main/java/io/casehub/persistence/jpa/JpaEventLogRepository.java \
  persistence-spring-jpa/src/main/java/io/casehub/persistence/spring/SpringJpaEventLogRepository.java
git -C /Users/mdproctor/claude/casehub/slots/223/engine commit -m "feat(common): add deleteByCaseAndWorkerAndType to EventLogRepository

Default no-op on the SPI preserves backward compatibility.
Real implementations in InMemory, JPA, and Spring JPA backends.
Contract test covers deletion and non-matching entry survival.

Refs casehubio/agency#578"
```

- [ ] **Step 10: Install engine to local Maven**

Run: `mvn --batch-mode install -DskipTests -f /Users/mdproctor/claude/casehub/slots/223/engine/pom.xml`

This makes the new SPI method available to agency at compile time.

### Task 2: Wire `PatternCheckpointStore.delete()` to call the real API

**Files:**
- Modify: `/Users/mdproctor/claude/casehub/slots/223/agency/engine-adapter-core/src/main/java/io/casehub/engine/agentic/PatternCheckpointStore.java:61-65`
- Modify: `/Users/mdproctor/claude/casehub/slots/223/agency/engine-adapter/src/test/java/io/casehub/engine/agentic/PatternCheckpointStoreTest.java`

**Interfaces:**
- Consumes: `EventLogRepository.deleteByCaseAndWorkerAndType(UUID, String, CaseHubEventType, String)` from Task 1
- Produces: `PatternCheckpointStore.delete(UUID caseId, String patternId, String tenancyId)` — already called by `CheckpointingListener.DeleteFn`

- [ ] **Step 1: Write the failing test**

Add to `PatternCheckpointStoreTest`:

```java
@Test
void deleteRemovesCheckpointsAndFindLatestReturnsEmpty() {
    var caseId = UUID.randomUUID();
    store.save(
        new PatternExecutionCheckpoint(
            caseId, "worker-1", 2, List.of(), Set.of(), null, 0, Map.of()),
        "t1");

    assertThat(store.findLatest(caseId, "worker-1", "t1")).isPresent();

    store.delete(caseId, "worker-1", "t1");

    assertThat(store.findLatest(caseId, "worker-1", "t1")).isEmpty();
}
```

- [ ] **Step 2: Run the test to verify it fails**

Run: `mvn --batch-mode test -pl engine-adapter -Dtest=PatternCheckpointStoreTest#deleteRemovesCheckpointsAndFindLatestReturnsEmpty`

Expected: FAIL — `delete()` is currently a no-op, so `findLatest` still returns the checkpoint.

- [ ] **Step 3: Update `StubEventLogRepository` in the test to implement delete**

Add to `StubEventLogRepository` inner class:

```java
@Override
public void deleteByCaseAndWorkerAndType(
    UUID caseId, String workerId, CaseHubEventType type, String tenancyId) {
  store.removeIf(
      e ->
          e.getCaseId().equals(caseId)
              && e.getWorkerId().equals(workerId)
              && e.getEventType() == type
              && tenancyId.equals(e.tenancyId));
}
```

- [ ] **Step 4: Replace the no-op in `PatternCheckpointStore.delete()`**

Replace lines 61-65:

```java
public void delete(UUID caseId, String patternId, String tenancyId) {
    eventLogRepository.deleteByCaseAndWorkerAndType(
        caseId, patternId, CaseHubEventType.PATTERN_CHECKPOINT, tenancyId);
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `mvn --batch-mode test -pl engine-adapter -Dtest=PatternCheckpointStoreTest#deleteRemovesCheckpointsAndFindLatestReturnsEmpty`

Expected: PASS

- [ ] **Step 6: Run all agency tests**

Run: `mvn --batch-mode test`

Expected: All tests PASS

- [ ] **Step 7: Commit agency changes**

```bash
git add \
  engine-adapter-core/src/main/java/io/casehub/engine/agentic/PatternCheckpointStore.java \
  engine-adapter/src/test/java/io/casehub/engine/agentic/PatternCheckpointStoreTest.java
git commit -m "feat(engine-adapter): wire PatternCheckpointStore.delete to EventLogRepository

Replaces the no-op stub with a real call to
deleteByCaseAndWorkerAndType, completing the checkpoint cleanup
path from CheckpointingListener through to persistence.

Refs #578"
```

## References

- [2026-12-02-checkpoint-deletion-design.md] — design spec this plan implements
- `EventLogRepository.java` — engine-common-core SPI (no delete method today)
- `InMemoryEventLogRepository.java` — in-memory implementation with ConcurrentHashMap + RWLock
- `JpaEventLogRepository.java` — Hibernate JPA implementation
- `SpringJpaEventLogRepository.java` — Spring JPA implementation
- `PatternCheckpointStore.java:61-65` — no-op delete stub to be replaced
- `CheckpointingListener.java:128-135` — `onTermination` calls `deleteFn` on non-Continue
- `PatternWorkerFunctionHandler.java:104-107` — passes `checkpointStore::delete` to fresh-run listeners
- `CheckpointingListenerTest.java:132-154` — existing test for `DeleteFn` callback
- `EventLogRepositoryContractTest.java` — contract test for all implementations
- casehubio/agency#565 — parent issue that introduced the DeleteFn SPI
- casehubio/agency#578 — focal issue
