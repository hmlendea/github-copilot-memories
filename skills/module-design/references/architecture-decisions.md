# Architecture Decisions

## Compare Alternatives At A Real Boundary

- Evaluate the incumbent and simplest plausible alternative relative to one representative operation: correctness, team competence, existing ecosystem, operational responsibility, latency, cost and reversibility. Test version-sensitive compatibility instead of selecting by popularity.
- Start with boundaries that can be enforced in one deployment. Select independently deployed services only when release autonomy, isolation, scale or organisational responsibility justifies remote calls, distributed state and additional operations. A monorepo does not imply a monolith; repository layout and runtime topology are separate decisions.
- Translate foreign types with an adapter at the responsible boundary rather than exposing vendor types everywhere. Distinguish synchronous commands, queries and asynchronous facts. Separate read and write models when their requirements differ; CQRS does not require separate databases, eventual consistency, or event sourcing.
- For tenant isolation, compare shared rows, separate schemas and separate databases against the required isolation, operational cost and migration scope. Include administrative access, caches, queues, exports, observability and restoration. Verify a denial involving two tenants rather than relying on a query convention.
- For a public protocol, use [API Design](../../api-design/SKILL.md); for storage guarantees, use [Data System Design](../../data-system-design/SKILL.md); for hosting and scale, use [Deployment Design](../../deployment-design/SKILL.md). Load only the procedure relevant to the decision.

## Record The Decision

Use the repository's existing Architecture Decision Record (ADR) convention when a lasting decision record is requested. Include status, context and forces, considered alternatives, selected option and rationale, consequences, and evidence or a condition for revisiting it. Preserve historical rationale; supersede a previous decision with a linked record rather than retroactively presenting a recent choice as the original decision. A proposal remains a proposal until the accountable decision-maker accepts it.
