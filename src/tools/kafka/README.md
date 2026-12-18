# Kafka implementation notes

This is a practical review set for building reliable Kafka clients with **Confluent.Kafka for .NET** (backed by librdkafka). It assumes Kafka fundamentals are already familiar.

## How to use this set

Start with the consumer guide before implementing a service. Use the producer guide when publishing, and use the operations guide while designing topics, permissions, deployment, and monitoring.

## Table of contents

- [Consumer implementation](consumer.md) — delivery semantics, offset ownership, rebalances, seeking, lag, concurrency, and .NET behaviour.
- [Producer implementation](producer.md) — durability, ordering, idempotence, outbox, event envelopes, schemas, and tracing.
- [Topics, operations, and observability](operations.md) — partitions, replication, ACLs, retention, and production checks.
- [Storage appendix: HDDs, SSDs, and Kafka](appendix-storage.md) — optional under-the-hood reading.

## Non-negotiable design rules

1. Treat Kafka delivery as **at least once** unless the whole workflow proves otherwise. Every side effect needs an idempotency story.
2. A committed consumer offset means **the next offset to read**, not the last record processed. Commit only after the associated work is durable.
3. Preserve required ordering by choosing a stable record key. Kafka orders records only within one partition.
4. Separate the business event from the transport mechanism: use an outbox, immutable `eventId`, versioned contracts, and explicit replay rules.
5. Monitor consumer lag, failed commits, rebalances, under-replicated partitions, and producer delivery failures; no single metric proves health.

## Scope and conventions

- Configuration names are the `Confluent.Kafka` C# property names; the Kafka/librdkafka property is shown when useful.
- Defaults are client defaults current at the time this set was written; broker policy can constrain or override some values. Confirm them against the installed client and cluster.
- Values labelled “recommended” are starting points, not universal constants. Load test before changing batching, concurrency, or timeouts.
