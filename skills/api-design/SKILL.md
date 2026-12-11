---
name: api-design
description: "Use when designing or evolving a REST, GraphQL, gRPC or tRPC API, an OpenAPI contract, a gateway, a backend for frontend, a webhook, or a real-time client interface."
---

# API Design

## Establish The Consumer Contract

1. Trace one consumer operation from identity and input to the committed effect and visible result. State who may perform it, which fields each party controls, and how the consumer observes denial, validation errors, conflicts, and indeterminate completion.
2. Select the least complex interface that preserves that contract. Use HTTP resources for independently addressable state; consider GraphQL for clients with materially different data requirements, gRPC for typed service calls or streaming, and tRPC when TypeScript consumers and their server can coordinate the shared type contract. Document interoperability and deployment constraints, not just library convenience.
3. Separate network and storage types. Centralise transport validation and error translation without moving domain rules into middleware. Derive tenant identity from verified credentials or a checked membership; apply it to resource access, cache keys, jobs, streams, and audit records. A gateway or client route guard is not a substitute for service authorisation.
4. Define compatibility with a previously released consumer. Check required fields, defaults, unrecognised enum values, status or error semantics, and ordering. Reserve retired Protobuf numbers and names; do not reuse them. Publish the transition, deprecation evidence, and retirement criteria for incompatible changes.

## Specify The Interface

| Interface | Decisions To Record |
|---|---|
| REST and OpenAPI | Specify methods, status codes, content types, authentication, and error responses. Use the existing error contract or HTTP Problem Details (RFC 9457); exclude internal exception details. Define filters, limits and a stable order with a unique tie-breaker. A cursor must preserve the order and filters; define whether pages reflect a snapshot or tolerate concurrent changes. |
| Writes and uploads | For retryable writes, bind an idempotency key to caller, operation and request, define expiry, and decline conflicting reuse. Protect concurrent edits with a version or conditional request. For uploads, limit size and type, assign storage keys on the server, quarantine material pending validation, and authorise access separately from acceptance. |
| GraphQL and RPC | Define resolver or message responsibility, input and response types, partial errors or status translation, deadline and cancellation propagation, and supported batch limits. Bound GraphQL query cost and batch related data access without sharing results between principals. |
| Gateway or backend for frontend | Place routing and shared transport controls at the gateway. Use client-specific aggregation only when it reduces a measured consumer cost. Define a deadline, partial-result policy, and authorisation for each dependency. Do not duplicate domain decisions in the aggregation tier. |
| Webhooks, SSE, and WebSockets | Use webhooks for server notifications, server-sent events (SSE) for unidirectional streams, and WebSockets when both peers require continuous communication. Define authentication renewal, delivery or replay guarantees, ordering scope, acknowledgement, reconnection, backpressure, and degraded service. Verify webhook signatures over the received bytes using the provider's rules; deduplicate within the defined retry window. |

## Verify The Contract

Validate the specification and examples with the repository's tooling. Exercise a successful operation, invalid input, unauthorised resource access, pagination or stream reconnection where relevant, and a duplicate or concurrent change when effects may repeat. Verify previous consumers separately from a generated client's compilation. Report the contract, compatibility evidence, and unresolved guarantees. For a dedicated defensive assessment, use [API Security](../api-security/SKILL.md).
