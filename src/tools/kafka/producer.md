# Producer implementation

Return to the [table of contents](README.md#table-of-contents).

## Delivery, ordering, and keys

Kafka guarantees order **within a partition only**. Use a stable key for entities whose events must be ordered together (for example, customer, account, or order ID). The producer chooses the target partition from the key and partitioner; callers should not routinely hard-code partition numbers. Keyless records use sticky partitioning in modern Kafka clients, which helps batching but carries no entity-ordering meaning.

For global topic order, the practical design is one partition, which also means one active consumer in a group. This is a major scalability trade-off. Ordering by event timestamp is not Kafka ordering: offsets define log order, and producer retries or client-supplied timestamps can make timestamps appear out of order.

## Reliable baseline

For important business events, start with:

```csharp
var config = new ProducerConfig
{
    BootstrapServers = "broker-a:9092,broker-b:9092,broker-c:9092",
    Acks = Acks.All,
    EnableIdempotence = true
};
```

Pair this client policy with a topic replicated across failure domains, normally replication factor 3 and `min.insync.replicas=2`. `acks=all` waits for the leader and the required in-sync replicas; it is meaningful only when the topic’s ISR policy permits it.

Kafka does not guarantee durability in the same way as an RDBMS. A producer should not assume that a successful acknowledgement means the record has been forced to physical storage and will survive every failure.  
Kafka’s normal reliability model is replication. With `acks=all` and `min.insync.replicas` set to the number of replicas (replication factor), the leader waits for the required in-sync replicas to acknowledge the record; this does not normally mean those replicas have performed `fsync`. Kafka writes to the filesystem but normally relies on OS background flushing rather than synchronously flushing each acknowledged record. [Kafka’s hardware and OS documentation](https://kafka.apache.org/31/operations/hardware-and-os/#application-vs-os-flush-management) explains this trade-off, and the [`flush.messages` / `flush.ms` topic settings](https://kafka.apache.org/44/configuration/topic-configs/) document that broker-side forced fsync is optional and disabled by default.  
Therefore, if every relevant replica loses power at the same time before its OS or storage layer has persisted the record, an already acknowledged record can still be lost. `Producer.Flush()` only waits for the producer’s outstanding delivery reports; it does not request an fsync on the brokers.  
Use replication, `acks=all`, and suitable `min.insync.replicas` for normal broker-failure tolerance. For critical events, also retain a client-side recovery or reconciliation path that can republish records whose final delivery status is unknown. Make consumers idempotent, because recovery can create duplicates. Also mentioned in [storage appendinx](./appendix-storage.md#why-acknowledgements-prefer-replication-to-synchronous-flush).

Keep automatic retries enabled (required for idempotence) and define a bounded, business-appropriate delivery timeout. An application retry after an uncertain result must reuse the same outbox event identity; it cannot assume that “error returned” means Kafka never accepted the event.

### What idempotence does—and does not—do

Idempotence assigns a producer identity and sequence numbers so a broker can discard a retried batch that it already accepted. It protects the “broker wrote it but the acknowledgement was lost” case and preserves per-partition order with allowed in-flight batching.

It does **not** make a business event permanently unique across application restart, outbox republish, manual replay, or a second producer session. Keep a stable `eventId` and make consumers idempotent. The small protocol/state overhead is normally well worth it.

Without idempotence, retries plus more than one in-flight request can reorder batches after a failure. With idempotence, keep `MaxInFlight` at most 5 (the current safe bound); use 1 only if a non-idempotent producer must preserve order while retrying, accepting lower throughput.

## Producer configuration quick sheet

| C# property / Kafka name | Current default | Starting recommendation | Notes |
|---|---:|---|---|
| `BootstrapServers` | none | 2–3 reachable brokers | Used only to bootstrap metadata; it need not list every broker. |
| `Acks` / `acks` | `All` in modern idempotent defaults | `All` for important data | `0` is fire-and-forget; `1` acknowledges only leader receipt. |
| `EnableIdempotence` | `true` unless conflicting settings disable it | Explicitly `true` | Requires `acks=all`, retries > 0, in-flight ≤ 5. |
| `MaxInFlight` | `5` | Leave at 5 with idempotence | Do not set >5 when idempotent. |
| `LingerMs` | `5` ms in current librdkafka defaults | 5–20 ms for throughput; 0–5 ms for tight latency | Adds a short batching wait. Measure end-to-end latency. |
| `BatchSize` | client/version dependent | Start default; increase only after measurement | Batching is a primary throughput lever. |
| `CompressionType` | `none` | `lz4` or `zstd` after CPU/latency test | Usually reduces network and disk cost; do not guess. |
| `MessageTimeoutMs` / delivery timeout | client/version dependent | Explicit, business-appropriate upper bound | Defines when delivery is finally failed; log/alert it. |

There is a `Flush()` command which forces sending client side buffered messages to Kafka. Do not call `Flush()` for every record: it destroys batching and throughput. Await the delivery result for important events, flush on controlled shutdown, and treat a delivery failure as a real failure in the outbox state machine.

## The outbox is the application-level reliability boundary

The dual write “commit database row, then publish to Kafka” has an unavoidable crash window. Write the business change and an outbox row in **one database transaction**. A publisher later sends the outbox record and marks it published. If it crashes after Kafka accepted the record but before that mark, it will publish again; this is expected. The repeated record must carry the same immutable `eventId`.

Keep business tables focused on business state. The integration event identity belongs at least in the outbox/event archive; whether it is also part of a business-event aggregate depends on the domain, not on Kafka. If support may replay events after operational outbox cleanup, retain an immutable event envelope/archive with the original `eventId` and payload.

### Event envelope

Use a versioned envelope; keep business data in `data` and putting unnecessary data in headers.

```json
{
  "eventId": "uuid",
  "eventType": "OrderCreated",
  "schemaVersion": 1,
  "occurredAt": "2026-12-18T10:30:00Z",
  "correlationId": "uuid",
  "causationId": "uuid-or-null",
  "data": {}
}
```

- `eventId` identifies this integration event and is the consumer deduplication key.
- `correlationId` joins a wider business workflow; `causationId` (or `initiatorId`) identifies the direct triggering command/event. They are not substitutes for `eventId`. Read more in [messaging](../../system-design/messaging.md/#business-tracing).
- `occurredAt` (or `producedAt`) is source system event creation time.

Keep consumer deduplication records at least as long as the maximum possible replay window, including outbox/archive/manual-recovery paths—not merely Kafka topic retention. If indefinite replay is possible, a TTL alone cannot guarantee permanent deduplication.

## Transactions

Kafka transactions atomically publish records to Kafka and atomically commit consumed offsets **as part of a consume-transform-produce workflow**. They are useful for Kafka-to-Kafka exactly-once processing, not for atomically updating an arbitrary database or HTTP service. Consumers that must exclude aborted records use `IsolationLevel=ReadCommitted`.

Use a stable, unique transactional ID per producer instance for transactional work. Do not casually share it between concurrently active instances: fencing is intentional and prevents two producers from using one transactional identity.

## Contracts, topic design, and tracing

Prefer schema-governed formats (for example Avro/Protobuf/JSON Schema with Schema Registry) when contracts are shared and evolve. Set compatibility deliberately; add optional fields rather than changing semantics invisibly. Event type and version are still useful even with a registry.

Name topics by the producing domain and the stream’s durable meaning, not a current consumer implementation. For example, <business-domain>.<entity>.<event-category> — `ams.mutual-fund.nav` is appropriate for publishing new NAV. Multiple closely related event types can share one topic when ownership, retention, authorization, keying, and consumer needs align; split them when those operational properties diverge.

Propagate W3C `traceparent` in message headers through OpenTelemetry instrumentation. Headers are transport metadata; `eventId`, correlation, and causation belong in a documented event contract as well.
