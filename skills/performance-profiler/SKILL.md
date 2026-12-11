---
name: performance-profiler
description: "Use for a slow endpoint, memory expansion, elevated processor usage, an oversized bundle, frame-time spikes, a performance budget, Core Web Vitals, LCP, INP, CLS, or image delivery. Covers baseline establishment, domain profiling, load testing, field versus laboratory evidence, and comparative measurement."
---

Establish a measured baseline prior to modifying anything, and substantiate a modification with a measured difference afterwards.

## Baseline

- Record latency percentiles (median, p95, p99), processing rate, error rate, and memory prior to any modification, under a stated workload, dataset, and hardware.
- Confirm the constriction by measurement; a suspected defect is a premise, not an observation.
- Identify the narrowest reproduction that exhibits the constriction, and record it as the comparison workload.

## Investigation By Domain

- Processor: flamegraph or sampling profile; identify the dominant frame rather than the deepest.
- Memory: heap snapshot, allocation expansion, and garbage-collection pressure; distinguish a leak from an elevated steady-state footprint.
- Data: query plans, repeated-query detection, absent indexes, and unbounded result sets.
- Network and interface: payload volume, request count, sequential round trips, and cache conduct.
- Web pages: for Core Web Vitals, image delivery, fonts and browser interaction, consult [Web Performance](references/web-performance.md). Preserve the distinction between measured field results and laboratory diagnostics.
- Games: for frame pacing, simulation, rendering or asset costs, consult [Game Performance](references/game-performance.md).
- Distribution: bundle or artefact composition, and the cost each dependency contributes.
- Capacity: load testing with progressive arrival rates; record the point of degradation rather than the maximum sustained value alone.

## Discipline

- Modify one variable at a time, then re-measure under the identical workload and compare with the baseline.
- A modification without a measured difference is unsubstantiated; recommend its reversal rather than retaining complexity, and obtain authorisation prior to reverting changes.
- Report baseline and post-modification measurements, the workload, the tooling, and residual uncertainty. Never quote a quality improvement without its cost figure.
