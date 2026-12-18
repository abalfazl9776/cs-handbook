# Appendix: HDDs, SSDs, and why Kafka is built this way

Return to the [table of contents](README.md#table-of-contents).

This appendix is optional. It explains why a Kafka design that looks disk-heavy can still be fast.

## Append-only logs fit storage hardware

Kafka writes each partition as an append-only sequence of log segments. Sequential appends are efficient on HDDs because the drive head moves little, and remain efficient on SSDs because they turn many small writes into more predictable large writes. Kafka avoids the random-update pattern of a traditional queue that removes or updates one message at a time.

Consumers track their own offsets, so reading does not delete a record. That unlocks replay and multiple independent consumer groups while keeping the broker’s write path mostly sequential.

## Page cache, not a Java heap cache

Kafka relies heavily on the operating system’s page cache. Recently appended and recently read segments are likely memory-resident, so many “disk reads” are actually RAM-speed cache reads. The OS can reclaim memory under pressure and coordinate cached file pages with I/O; Kafka avoids maintaining a second, huge Java-object cache with extra garbage-collection cost.

Implications:

- RAM is valuable for hot retention windows and consumer catch-up, even if messages live on disk.
- A restart does not erase the page cache forever, but it does reduce hot-cache benefit until traffic warms it.
- Large messages reduce the number of records/pages that fit in cache and increase memory pressure. Keep events reasonably small; store large blobs elsewhere and publish a reference when appropriate.

## HDD vs SSD trade-offs

| Concern | HDD | SSD/NVMe | Kafka implication |
|---|---|---|---|
| Sequential throughput | Good | Excellent | Both can serve append-heavy Kafka workloads. |
| Random I/O latency | Poor | Much better | SSDs help with many partitions, compaction, recovery, and mixed workloads. |
| Cost per TB | Lower | Higher | HDD often suits large, colder retention tiers. |
| Endurance | No write-wear limit in the SSD sense | Finite write endurance | Size and monitor SSD endurance; compaction and replication increase writes. |
| Failure modes | Mechanical wear/shock | Controller/firmware/power-loss behavior | Replication across brokers/failure domains matters more than a single device choice. |

The practical choice depends on throughput, partition count, retention, recovery objectives, and budget. Do not claim durability from “SSD” alone; use replication, monitor disks, and test recovery.

## Why acknowledgements prefer replication to synchronous flush

A forced flush on one broker protects against some process/OS failures, but not loss of the machine, disk, rack, or availability zone. Replication to independent brokers protects against those larger failure domains. Waiting for every physical flush on every acknowledgement would add substantial latency and destroy throughput.

Kafka therefore normally prioritizes replicated acknowledgements (`acks=all` with an adequate ISR) and lets the OS/storage layer flush pages according to its policy. This is a trade-off, not a claim that power-loss durability is mathematically absolute. If simultaneous power loss or storage-cache behavior is in scope, validate the whole stack: filesystem, drive power-loss protection, RAID/cloud volume guarantees, broker settings, and recovery tests.

## Segments, retention, and compaction

Partitions are split into segment files so Kafka can delete old data by removing whole old segments rather than editing arbitrary records. Log compaction rewrites segments in the background to retain the latest known value per key. That work creates extra read/write I/O, which is one reason compaction requires capacity headroom and why consumers must not rely on one-record-per-key delivery.

## A useful rule of thumb

Design Kafka around **sequential logs, batching, page cache, and replication**. Then validate the bottleneck with metrics. A slow consumer, insufficient partitions, replication lag, saturation, GC, network, disk latency, and tiny-message overhead can look similar from the application layer; changing disks first is often not the right answer.
