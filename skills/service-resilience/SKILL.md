---
name: service-resilience
description: "Use to assess production readiness or design a service for slow dependencies, retry amplification, queue saturation, degraded operation and restart."
---

# Service Resilience

Trace one user operation via its remote calls, queues, workers and shared resources. At each dependency, identify what the caller observes if it returns late, responds incorrectly or never replies. State which operations must remain available.

| Pressure | Design decision |
|---|---|
| Slow or unavailable dependency | Set a deadline for the entire operation and allocate time within it for connection, execution and any retry. Cancel unnecessary attempts and release resources. Retry a transient fault only if repetition preserves the contract. Assign retries to one tier, with a limit, backoff and jitter. |
| Repeated failure | Use a circuit breaker when probing every request would prolong an outage. Define when it opens, how it limits trial requests and what permits normal operation to resume. Never substitute apparent success for an unavailable result. |
| Resource contention | Isolate critical operations with separate concurrency limits or pools (bulkheads). Bound queue capacity and item age; apply backpressure or decline excess requests prior to expensive processing. Saturate the optional pool and verify that the critical operation still succeeds. |
| Cache or background job | Bound cache size and staleness; prevent concurrent refreshes for one expired key from saturating the origin. For each job, define a checkpoint, duplicate policy and limit on reprocessing malformed items. Specify what a restart may repeat. |
| Startup and termination | Validate configuration prior to accepting traffic. Distinguish readiness to serve from process liveness. On shutdown, stop accepting requests, drain within a deadline and account for unacknowledged items. Retain a tested rollback route compatible with persisted state. |

For each plausible failure, specify the user-visible result, the metric that distinguishes it from health, and the operator's next action. Use latency percentiles, errors, saturation and queue age rather than process uptime alone; correlate logs without recording sensitive payloads.

For streaming or real-time processing, bound in-flight work and apply backpressure rather than accumulating data indefinitely. Define ordering, interruption and reconnection at each boundary, including the proxy and transport. Confirm cancellation releases resources and that a slow consumer does not exhaust capacity for other consumers.

Verify the design in an isolated environment with a delayed dependency, a capacity limit or an interrupted worker. Confirm that the critical operation still satisfies its contract and that normal service resumes after the fault clears. A production exercise requires separate authorisation, limited impact, a stopping condition and a tested reversal procedure.
