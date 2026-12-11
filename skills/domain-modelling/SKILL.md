---
name: domain-modelling
description: "Use for domain-driven design (DDD): clarify business terminology, map bounded contexts, or decide which rules an aggregate must enforce in one transaction."
---

# Domain Modelling

## Establish the Language and Context

1. Review a real scenario with a domain expert: who acts, what do they decide, what changes and which result is prohibited? Use their terms as the ubiquitous language for that context. Test the model with a counterexample; revise the terminology in code, tests and documentation together when its meaning changes.
2. Name the bounded context in which those terms apply. For example, a sales order records a purchase commitment; in fulfilment, an order describes what to deliver and may require several shipments. A shared identifier does not imply a shared lifecycle.
3. Map each interaction between contexts: provider, consumer, contract, translation and responsibility for changes. Conform to a foreign model only if its meaning fits. Otherwise translate at the boundary (an anticorruption layer). Share a kernel only when both teams can coordinate changes and tests.
4. Concentrate modelling effort on rules that distinguish the business. Prefer a simple transaction or an existing service for routine record maintenance and generic capabilities.

## Protect an Invariant

- Distinguish an **entity** by continuity of identity and a **value object** by its validated, immutable contents. Model a policy or specification explicitly when a rule recurs; use a domain service for a decision with no natural entity or value object.
- State what must be true immediately after each command. Group only the state necessary to enforce that rule in an **aggregate**; direct changes via its root. Refer to other aggregates by identity. If two roots must change atomically, reconsider the boundary rather than silently relaxing the invariant.
- Use a factory for construction that must establish several conditions, and a repository to retrieve or persist an aggregate root. An application service coordinates the use case and its transaction; it does not decide the domain rule.
- Publish a past-tense domain event only for a fact that occurred. Distinguish it from a request, and translate it into a versioned integration contract when another context consumes it. Use eventual consistency only when the business accepts the delay and defines a remedy for non-completion.
- Provide a projection when a client requires a different view. A read model can coexist with ordinary transactional storage, as can published events. Select event sourcing only if the event history is the authoritative record and its replay is supportable.

Verify one permitted transition, one prohibited transition and one boundary translation using the local vocabulary. Report the context, invariant, transaction boundary and any unresolved terminology or consistency decision.
