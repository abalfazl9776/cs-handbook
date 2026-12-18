# Consumer implementation

Return to the [table of contents](README.md#table-of-contents).

## Mental model: what `Consume()` does

`Confluent.Kafka` is the .NET wrapper; **librdkafka** performs protocol, background I/O, fetching, metadata, and group coordination. `Build()` creates the local client and `Subscribe()` records a local subscription. A broker operation—normally the first `Consume()`—causes connection stablishment, metadata discovery, group joining, assignment, and fetching.

`Consume()` returns one `ConsumeResult`, often from librdkafka's local queue. It is not proof that each call made one network request. Nevertheless, call it regularly: background heartbeats do **not** prove that the application is making progress. Fetching data and filling local queue, isn't bound to calling `Consume()`. After the first `Consume()`, background threads fetch data regulary according to other configurations like `fetch.min.bytes`, `fetch.max.wait.ms`, `fetch.max.bytes`, `max.poll.records` and `max.partition.fetch.bytes`.

### Two independent liveness clocks

| Clock | Meaning | Main setting | Failure result |
|---|---|---|---|
| Group session | Broker stops receiving heartbeats | `SessionTimeoutMs` / `HeartbeatIntervalMs` | Consumer is removed and group rebalances. |
| Application progress | Application stops calling `Consume()` | `MaxPollIntervalMs` | Consumer leaves/rebalances even if background heartbeats still work. |

For the classic protocol, keep `HeartbeatIntervalMs` at or below one third of `SessionTimeoutMs`. Do not lengthen `MaxPollIntervalMs` merely to hide slow work: bound work, make it retryable, or split ingestion from processing.

## Offset ownership and delivery semantics

Kafka stores offsets per **consumer group and partition** in an internal topic. An offset is a position, and a committed offset means “resume at this offset.” Therefore, after successfully processing offset `42`, commit `43` (in explict commits).

### Choose a strategy deliberately

| Requirement | Configuration and practice |
|---|---|
| Best-effort, loss acceptable | `EnableAutoCommit=true`; understand that a background commit may happen before processing finishes. |
| At-least-once side effects (usual choice) | `EnableAutoCommit=false`; process durably, then commit the next offset. Make downstream work idempotent. |
| Buffered/long-running work | `EnableAutoOffsetStore=false`; explicitly `StoreOffset` only when a record becomes safe to commit. Auto-commit may remain on to flush stored offsets periodically, or commit deliberately. (Best performance while preserving reliable process without message loss; might consume a duplicate message in edge cases like broker or conusmer failures. Check [Performant Asynchronous commits](#performant-asynchronous-commits) example.) |
| Exactly-once read-process-write inside Kafka | Use transactions and `IsolationLevel=ReadCommitted`; see [producer transactions](producer.md#transactions). External databases/services still need an idempotency or coordination design. |

`EnableAutoOffsetStore=true` (the default) advances the local eligible-to-commit position as soon as a record is handed to the application. With auto commit, that can acknowledge work before it completes. It is a common source of silent loss.

### Commit pattern

#### Synchronous commits
For synchronous, per-partition processing, process successfully and commit the returned result (the API commits the next offset). Do not commit in `finally`; a failed record must remain recoverable.

```csharp
var result = consumer.Consume(stoppingToken);
await HandleIdempotently(result.Message, stoppingToken);
consumer.Commit(result); // commits result.Offset + 1. has a broker round-trip overhead for each call.
```

#### Performant Asynchronous commits
Batching commits reduces coordinator traffic but widens the duplicate window. A pragmatic pattern is to commit every small successful batch and also commit in the revoked-partitions handler (`SetPartitionsRevokedHandler`) after stopping work for those partitions.

```csharp
// Don't use this code in production like this, handle exceptions!
var config = new ConsumerConfig
{
    EnableAutoCommit = true,
    AutoCommitIntervalMs = 5000, // set according to producing and consuming rate.
    EnableAutoOffsetStore = false
};

using var consumer = new ConsumerBuilder<Ignore, string>(config)
    .SetPartitionsRevokedHandler((c, partitions) =>
    {
        consumer.Commit(); // Commit the last stored offsets to prevent duplicate message processing.
    })
    .Build();

try
{
    while (!cancellationToken.IsCancellationRequested)
    {
        var result = consumer.Consume(cancellationToken); // Commits the last stored offsets when AutoCommitIntervalMs elapses.
        if (result == null)
            continue;

        ProcessMessage(result.Message.Value);

        consumer.StoreOffset(result);
    }
}
finally
{
    consumer.Commit(); // Commit the last stored offsets to prevent duplicate message processing.
    consumer.Close(); // Also commits the last stored offsets when EnableAutoCommit=true to prevent duplicate message processing.
}
```

### Concurrent processing: the hard part

The consumer itself should remain single-threaded. If workers process multiple records from one partition concurrently, completion can be out of order. Never commit the largest *seen* offset; commit only the largest **contiguous successfully completed** prefix per partition. Keep a per-partition completion tracker, pause a partition when its in-flight limit is reached, and resume it only after capacity returns. If that complexity is not justified, process each partition serially and scale through partitions.

## Assignment, rebalances, and shutdown

With `Subscribe()`, the group coordinator assigns partitions. A partition is owned by at most one member of a consumer group; extra consumers beyond the partition count are idle. Different groups consume independently.

### Rebalance rules

- Rebalances happen on membership change, subscription/partition changes, heartbeat/session failure, or max-poll failure.
- Configure and test `SetPartitionsAssignedHandler`, `SetPartitionsRevokedHandler`, and `SetPartitionsLostHandler`.
- On **revocation**, stop accepting new work for those partitions, finish or safely abandon bounded work, store/commit only safe contiguous offsets, and release local state.
- On **lost** partitions, do not try to commit: ownership is already gone and another member may be processing them.
- Prefer cooperative assignment (`CooperativeSticky`) when all group members support it. Do not mix eager and cooperative assignors in one group.

`Assign()` is different: it bypasses group assignment and is appropriate for a deliberately pinned reader or repair tool. It is not a shortcut for normal scalable consumption. If offsets are committed, group and topic ACLs still matter.

Always call `Close()` on a clean shutdown before disposing the consumer, after stopping intake and finishing safe work. It lets the client leave the group promptly instead of waiting for a session timeout.

## Start positions, seek, and repair

`AutoOffsetReset` is used only when the group has no valid committed offset or its offset is out of range. It does not override a valid existing group offset.

| Scenario | Choice |
|---|---|
| New service must replay retained history | `AutoOffsetReset=Earliest`; preferably use an explicit new group ID for a separate replay. |
| New service should handle future events only | `AutoOffsetReset=Latest`. |
| Missing/out-of-range offsets need operator attention | `AutoOffsetReset=Error`; handle and alert. |
| Known timestamp | use `OffsetsForTimes`, then `Seek` to the returned offset. It returns the first offset whose timestamp is at least the requested time. |
| One-off precise recovery | wait for assignment, then `Seek(new TopicPartitionOffset(tp, target))`. |

`Seek()` changes local position only and works only for currently assigned partitions. It does **not** repair the committed group offset. For a bad commit use admin client. For checking lag, `QueryWatermarkOffsets()` asks the broker; `GetWatermarkOffsets()` may be cached.

### Watermark terminology

- **Low watermark**: earliest retained offset.
- **High watermark / log end position as surfaced by the client**: next offset after the current end; the last existing record is generally `high - 1`.
- With `ReadCommitted`, a consumer must not read beyond the **last stable offset** while a transaction is unresolved. Do not assume a high watermark alone is the readable end.

Lag is useful, not absolute truth: `end offset - committed offset` is a group-level backlog estimate, while an actively processed but not yet committed record appears as lag. Alert on sustained growth and age of oldest unprocessed event, not a single instantaneous value.

## Consumer configuration quick sheet

| C# property | Current default | Starting recommendation | Why |
|---|---:|---|---|
| `EnableAutoCommit` | `true` | `false` for important side effects | Prevent acknowledgement before durable processing. |
| `EnableAutoOffsetStore` | `true` | `false` for long/asynchronous processing | Explicitly mark offsets safe after work completes. |
| `AutoCommitIntervalMs` | `5000` ms | 1–10 s only when using stored-offset batching | Controls commit cadence, not processing correctness. |
| `AutoOffsetReset` | `Latest` | Explicitly set `Earliest`, `Latest`, or `Error` by use case | Never let deployment behavior depend on an implicit reset. |
| `MaxPollIntervalMs` | `300000` ms | Keep default if work is bounded; otherwise redesign or set a proven upper bound | Maximum gap between `Consume()` calls. |
| `SessionTimeoutMs` | `45000` ms | Cluster-approved default; tune only with failure-detection goals | Heartbeat loss detection. |
| `HeartbeatIntervalMs` | `3000` ms | ≤ 1/3 of session timeout (classic protocol) | Not used when the newer consumer group protocol controls it broker-side. |
| `PartitionAssignmentStrategy` | client/version dependent | `CooperativeSticky` for compatible rolling groups | Reduces movement during rebalances. |
| `IsolationLevel` | client/version dependent | `ReadCommitted` when consuming transactional records; otherwise make the choice explicit | Hides aborted/uncommitted transaction data. |

## Observability, ACLs, and debugging

Give each deployment a stable `ClientId`; add an error handler, logs for assigned/revoked/lost partitions, commit failures, and structured record context (topic, partition, offset, event ID—not sensitive payloads).

For a normal `Subscribe()` consumer, least privilege normally needs `READ` on the topic and `READ` on its group. In Kafka’s standard ACL implication model, `READ` implies `DESCRIBE` on the same resource. `AdminClient` lag inspection against known topic/group resources may require their applicable metadata access; listing unrelated groups can require broader cluster `DESCRIBE`. Do not request broad ACLs when known resource names suffice.

For distributed tracing, inject/extract the W3C `traceparent` header. It preserves the trace ID across the asynchronous producer-to-consumer boundary while each service creates its own processing span. Keep tracing IDs separate from business `eventId`, correlation, and causation IDs.
