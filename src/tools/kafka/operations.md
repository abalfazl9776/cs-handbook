# Topics, operations, and observability

Return to the [table of contents](README.md#table-of-contents).

## Topic design decisions

### Partitions are a correctness and capacity decision

Partition count caps active consumers in one group and determines the scope of ordering. Choose it from required consumer parallelism, per-key order, volume, and recovery time—not from broker count. More partitions add leader/follower work, file handles, metadata, rebalances, and can increase end-to-end latency. You can add partitions later, but cannot reduce them; adding them also changes key-to-partition mapping for future records, so do not treat it as an order-preserving resize.

### Replication and ISR

Each partition has one leader and zero or more followers; producers write to, and consumers normally fetch from, its leader. Different partitions of the same topic commonly have different leader brokers. Followers fetch from the leader and join the ISR only while sufficiently caught up.

Recommended durable baseline: RF=3, `min.insync.replicas=2`, producer `acks=all`, and unclean leader election disabled. This trades availability for preventing acknowledged-data loss. If ISR falls below the minimum, `acks=all` writes fail rather than accepting data with insufficient replication.

`unclean.leader.election.enable=true` may restore availability by electing an out-of-sync replica, but can discard acknowledged data. Use only when that loss is explicitly acceptable. Monitor under-replicated partitions; Kafka does not magically redistribute old replicas to a newly added broker—plan partition reassignment.

## Retention and compaction

Retention is controlled by age and/or size (a common default is seven days, but treat broker/topic policy as the authority). Offsets remain monotonically increasing even after old segments are deleted.

`cleanup.policy=delete` removes old data by retention. `compact` retains the latest record per key eventually; it is **not** a uniqueness guarantee. Consumers of compacted topics can still observe multiple records for one key, tombstones, and holes in offsets. Build consumers to handle every record as an update and tolerate replay.

Kafka is excellent for append/linear read and write, replay, and parallel stream processing. It is not a substitute for a random-lookup database.

## Security and client access

Start from named resources and least privilege.

| Client operation | Typical resource permission |
|---|---|
| Produce to topic | Topic `WRITE` (and implied metadata access) |
| Subscribe and consume | Topic `READ`; Group `READ` |
| Commit group offsets | Group `READ` |
| Describe a known topic/group | `DESCRIBE`, commonly implied by `READ` on that resource |
| Inspect configs | `DESCRIBE_CONFIGS`—not the same as `DESCRIBE` |
| List unrelated groups / cluster metadata | May require Cluster `DESCRIBE`; avoid unless needed |

Do not put credentials, PII, or secrets in topic names, keys, headers, logs, or tracing attributes. Bootstrap servers only establish the initial connection; clients then learn the cluster topology. Clients do not need ZooKeeper/KRaft access.

## What to monitor

### Client health

- Producer delivery failures, retries, request latency, queue depth, and record error rate.
- Consumer lag trend and oldest-event age; records processed, failures/retries/DLQ count; commit failures; rebalances; max-poll violations; assigned partitions.
- Event-level observability: `eventId`, event type/version, correlation/causation IDs, topic-partition-offset, and `traceparent` where applicable.

### Cluster health

- Under-replicated and offline partitions; ISR shrink/expand; controller events; disk capacity and I/O latency; broker request latency; network saturation; consumer-group state.
- Alert before retention or disk pressure turns into an emergency. More RAM improves page-cache hit rate for hot data; it does not replace replication or capacity planning.

### Lag measurement caveat

To calculate lag, compare the group’s committed next offset with the partition’s current end offset. Verify which endpoint an API reports, whether it is cached, and whether `ReadCommitted` means the last stable offset is the actual readable boundary. A healthy zero lag is not proof that a consumer has applied side effects correctly.

## Deployment checklist

1. Use stable, distinguishable `ClientId`, `GroupId`, and topic names; do not reuse a group for an independent replay.
2. Roll out consumer changes gradually. Assignment strategy and group protocol compatibility matter during mixed-version deployments.
3. On shutdown, stop intake, drain bounded safe work, commit only safe offsets, then `Close()`.
4. Broker rolling restarts should use controlled shutdown/leadership transfer and maintain ISR health before the next broker.
5. Test failure paths: producer acknowledgement loss, process kill after side effect/before commit, rebalance during handling, poison records, duplicate outbox publication, unavailable broker, and expired/out-of-range offsets.

## Further references

- [Confluent .NET consumer configuration](https://docs.confluent.io/platform/current/clients/confluent-kafka-dotnet/_site/api/Confluent.Kafka.ConsumerConfig.html)
- [librdkafka configuration reference](https://docs.confluent.io/platform/current/clients/librdkafka/html/md_CONFIGURATION.html)
- [Confluent producer configuration](https://docs.confluent.io/platform/current/installation/configuration/producer-configs.html)
- [Confluent consumer configuration](https://docs.confluent.io/platform/current/installation/configuration/consumer-configs.html)
