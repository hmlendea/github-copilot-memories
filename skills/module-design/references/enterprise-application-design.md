# Enterprise Application Design

Trace one business operation from presentation to commit. Decide where the rule lives, who controls the transaction and what a remote caller observes. Select only mechanisms that address a demonstrated cost.

| Decision | Selection criterion |
|---|---|
| Business logic | Use a Transaction Script for independent operations, a Table Module for set-oriented rules, or a Domain Model when several operations must preserve shared invariants during an entity's lifecycle. A Service Layer coordinates the use case without duplicating domain decisions. |
| Persistence | Active Record can suffice when a record and its operations change together. Use a gateway for explicit row or table access. A Data Mapper separates a model from its storage representation; introduce a Repository when callers require a collection of domain objects rather than a table API. |
| Object identity and writes | Scope an Identity Map to the unit that requires one instance per identity. A Unit of Work collects changes and commits them together. Specify when it flushes and what happens on rollback. Check lazy loading for queries in loops and access after the session closes. |
| Concurrent edits | For edits spanning user interaction, compare a version on save and specify how to resolve a conflict. Consider a pessimistic lock only when its duration, contention and release on failure are acceptable. Do not retain a database transaction while waiting for user input. |
| Presentation and distribution | Translate view and transport models at the edge. For a remote client, prefer a use-case operation with a versioned data transfer object to several calls that navigate individual records. Specify partial failure, session state lifetime and which data the client may change. |

Verify one commit, one rollback and, where concurrent edits are possible, two conflicting operations. Inspect the executed queries and the client contract; the names of the classes do not establish that the boundary works.
