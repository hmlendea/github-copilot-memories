---
name: web-application-design
description: "Use when designing web application rendering, client state, forms, routing, browser storage, offline or PWA operation, workers, component documentation, or browser graphics."
---

# Web Application Design

## Trace A User Operation

1. Identify the route, audience, required browser capabilities, data authority, and success and failure states. Distinguish server-authoritative data from temporary interaction state. Record which operations remain possible if JavaScript, the network, or a dependency is unavailable.
2. Select rendering per route: static generation for content whose freshness can be bounded, server rendering for request-specific or promptly indexed content, and client rendering for interaction when its loading and discovery costs are acceptable. A hybrid can deliver useful HTML and hydrate interactive parts selectively. Verify the document response and the hydrated result independently.
3. Place state at its nearest responsible boundary. Use the URL for shareable navigation; local state for a component; form state for pending input; a query cache for server state; and a shared store only for client state with genuine coordination requirements. Derive values rather than synchronising duplicate copies.
4. Establish accessible keyboard, focus, reduced-motion and responsive conduct as part of the component contract. Use [UI Design Review](../ui-design-review/SKILL.md) for visual and interaction assessment and [Performance Profiler](../performance-profiler/SKILL.md) for measured performance.

## Apply Browser And Platform Constraints

- In React or Next.js, retain data and credentials on the server where the platform permits it; transfer only serialisable and authorised fields. Use client components for browser APIs and interaction. Focus each hook, preserve cancellation and stale-response management, and use an error boundary for rendering errors rather than presuming it catches all asynchronous errors.
- For TanStack Query or equivalent, scope cache identity to query inputs and user context, select freshness and invalidation explicitly, and confirm an optimistic edit can be reconciled or reversed. Prefer local state or context to Redux Toolkit or Zustand unless cross-component revisions, selectors or debugging warrant a store.
- Use semantic forms and explicit server validation independently of client form libraries. Support pending, denied, validation and retry states; preserve input when correction is possible and direct focus where the user can correct errors. A protected route provides navigation assistance, not authorisation.
- For component documentation, demonstrate public props and representative states in the existing Storybook or equivalent. Include keyboard interaction, localisation and narrow layouts where relevant. Check focus and reading order when using Grid, Flexbox, utility CSS or virtualisation; visual reordering must not impair keyboard traversal.
- For offline delivery, version service-worker caches with a migration and expiry policy. Exclude sensitive data from shared caches; clear identity-scoped storage on account change and define reconciliation for queued edits. Distinguish HTTP caching, the Cache API and IndexedDB. Verify upgrades from a previously installed worker in addition to a first visit.
- For expensive computations, measure main-thread processing prior to using a worker and include transfer, cancellation and memory costs. For SVG, Canvas, WebGL or animation, preserve an accessible alternative, honour reduced motion, and release rendering resources. Virtualise lists only where measurement warrants it and verify focus, scroll restoration and stable item identity.

Verify one representative operation from initial navigation to result, including refresh, denial or failure, and the weakest supported browser or input method. Report the rendering and state owners, durable data boundaries, and measured or explicitly unverified costs.
