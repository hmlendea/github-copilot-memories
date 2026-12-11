---
name: data-system-design
description: "Use when designing storage, schemas, indexes, query performance, caches, queues, replication, partitioning, transaction isolation, event streams or derived data, particularly when retries and concurrent writes affect correctness."
---

# Data System Design

## Define The Data Contract

1. Name the authoritative record, its writer and the invariant. Trace one write from acceptance to durable commit to visibility for each reader. State what an acknowledgement guarantees and whether completion remains indeterminate after a timeout.
2. Describe the workload: typical queries, write rate, volume, skew and acceptable latency and staleness. Select the data model, storage engine and indexes for those access costs, including write amplification. A cache, search index or projection is not a second authority.
3. Specify how readers observe their writes, whether order matters per key or globally, and what concurrent writers may observe. Test the invariant with an interleaving: two reservations that read the final available unit must not both commit. Name the constraint, conditional write or isolation guarantee that excludes that result.

For schema, query and derived-store decisions, consult [Storage And Query Design](references/storage-and-query-design.md). For worker delivery, stateful coordination and replay, consult [Events And Jobs](references/events-and-jobs.md).

## Trace Failure And Evolution

| Decision | Check |
|---|---|
| Replication and partitioning | Specify routing, replication lag, failover and the fate of acknowledged writes. Evaluate hot keys, rebalancing and transactions spanning partitions. A majority response alone does not establish linearisability. |
| Authority and time | A timeout is not evidence that a node stopped. If a lease can expire during a pause, require the resource to refuse obsolete fencing tokens. Use logical versions or a defined ordering service when wall clocks provide insufficient ordering guarantees. |
| Messages and retries | Define the scope and lifetime of an idempotency key. Couple the business write and publication intent in one transaction when possible. A transactional outbox still permits duplicate delivery: record the consumer's effect and deduplication marker atomically, or require idempotency at the external effect. |
| Batch and stream processing | Define the replay source, checkpoint and ordering scope. Distinguish event time from processing time; specify how late or reordered records revise a result. Test a restart between applying an effect and advancing the checkpoint. Do not promise exactly-once effects beyond the proven transaction boundary. |
| Derived data and schema changes | Measure lag; specify how to rebuild, catch up and compare the derived view with its source. Verify previous and current readers and writers, stored records and messages in transit. Retire a format only after all required readers and replay sources can tolerate its absence. |

Report the guarantee, its mechanism and the evidence for it. Exercise the consequential cases: concurrent writes, duplicate delivery, interrupted replay, stale reads or mixed schema versions. Identify which guarantees remain unverified.
