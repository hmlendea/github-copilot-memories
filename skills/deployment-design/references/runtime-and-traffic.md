# Runtime And Traffic

## Package And Place The Workload

| Runtime | Decision And Verification |
|---|---|
| Docker and Compose | Separate build and runtime stages; exclude credentials, local caches and unused files from build context and the final image. Use a digest-pinned base where reproducibility requires it and define its revision policy. Run as a non-root identity with access limited to required mounts and ports. Distinguish process startup from readiness in dependent services. |
| Kubernetes, Helm and Swarm | Preserve stable selectors, service discovery names, and storage identities. Specify resource requests and limits from evidence, secret references, service accounts, readiness, and termination. Inspect the generated manifests for every affected environment; confirm rollback has access to a compatible artefact and configuration. On Kubernetes, a liveness probe must not restart a sound process solely due to an unavailable shared remote dependency. |
| AWS Lambda, Azure Functions and comparable runtimes | Treat an invocation as bounded and potentially repeated. Establish event source, batch and retry semantics, execution deadlines, concurrency, least-privilege identity, and disposition of repeated faults. Measure initial and subsequent invocation latency; do not rely on process memory or local disk for durable state. |
| Managed containers and edge | Check the selected platform's port, request duration, connection, filesystem, regional and scaling contracts. For edge execution, verify runtime APIs, origin proximity, cache keys, invalidation and data residency. Do not cache user-specific responses in a shared cache without a verified isolation contract. |

## Route And Secure Traffic

- Specify authorised proxy hops, forwarded-header policy, host and scheme rules, request size, deadlines and streaming requirements. Verify redirects, request identity and upgrade or stream conduct at the external interface, not just at the origin.
- Define certificate issuance, renewal, expiry alert, key access, and TLS termination. Simulate renewal in a supported test mode and verify that the process serves the renewed certificate. Do not deactivate certificate verification to pass a health check.
- Evaluate vertical scaling relative to per-instance limits and horizontal scaling relative to session location, replicated state, and dependency capacity. Load-test a scale transition in isolation; a larger replica count is insufficient evidence of greater sustainable processing rate.
