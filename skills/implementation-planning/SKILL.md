---
name: implementation-planning
description: "Use when designing a non-trivial implementation plan for a repository change. Produces an evidence-based, phased plan with baseline constraints, cross-cutting contracts, ordered pull requests and commits, tests, documentation, merge verification, risks, and out-of-scope boundaries, persisted for later implementation sessions."
---

# Implementation Planning

Create a durable implementation plan before changing production code. Use this skill for multi-file,
feature-level work, cross-layer changes, migrations, or work that must be split into independently
reviewable commits. Do not use it for a trivial single-file correction.

## 1. Prepare the planning workspace

1. Read the repository orientation sources, applicable instructions, and relevant existing documentation.
2. Consult the repository's `.work/INDEX.md`, `.work/context.md`, and task-related entries when present.
3. Ensure `.work/` is Git-excluded through `.git/info/exclude`; never add it to tracked configuration.
4. Create or revise `.work/implementation-plan.md`. Create `.work/context.md` only for durable repository
   facts that are expensive to rediscover. Do not store secrets or unnecessary personal data.
5. Treat existing notes as leads. Verify every fact that affects the plan against the current checkout.

## 2. Investigate before planning

Record observed facts, not assumptions. Inspect only the relevant surface, then stop when ownership and
constraints are clear:

- repository structure, build and test entry points, current branch and baseline status;
- architecture and dependency boundaries, conventions, public interfaces, persistence and configuration;
- affected user journeys, API routes, command or tool surfaces, response and serialisation contracts;
- existing tests, fixtures, CI gates, documentation, operational procedures and known failure semantics;
- local data only when essential, and only as measured, non-portable evidence that the implementation
  must not depend on. State the path and exclusion without copying private records into tracked files.

For each important fact, name the source: file and line, command, test, documentation, or measurement.
Distinguish observed, inferred, and unresolved items. Resolve blockers before assigning implementation
work; do not silently fill gaps with plausible design.

## 3. Write the plan

Use this structure in `.work/implementation-plan.md`:

1. **Title and status** — objective, status, baseline revision, target branch, and scope.
2. **Baseline facts and constraints** — verified architecture, data, compatibility, security, and
   operational constraints. Include relevant architecture conventions and forbidden dependencies.
3. **Cross-cutting design decisions** — configuration and limits, compatibility, ordering, pagination
   or budgeting, response shapes, routes, error semantics, security boundaries, and parity between
   surfaces. Explain rejected alternatives where the choice is consequential.
4. **Validation gate** — exact build, lint, test, static-analysis, documentation, and smoke commands.
   Define the cheapest focused gate for each commit and the broader gate for a pull request.
5. **Pull-request and commit overview** — a table with number, branch, feature, surfaces, dependencies,
   and independently shippable scope. Include a dependency graph when useful.
6. **Pull-request details** — for every commit, give the objective, exact files, behaviour, tests,
   documentation updates, acceptance criteria, and validation evidence expected before completion.
   Sequence work from foundations to domain/service to API/UI/tool surfaces and documentation.
7. **Merge and release verification** — merge order, rebase policy, cross-surface equivalence checks,
   migration or data-copy precautions, manual smoke checks, and documentation consistency checks.
8. **Risks and mitigations** — include compatibility, data integrity, response size, security, test
   drift, route or contract collisions, operational rollback, and incomplete-surface risks.
9. **Out of scope** — explicit exclusions and future extension points.
10. **Appendices** — reproducible measurements, inventories, calculations, route maps, schemas, or
    fixture-generation instructions that support the decisions.

Keep plan prose precise. Use stable repository-relative paths, exact symbols, concrete test names, and
numbers derived from evidence. Avoid committing local records, credentials, machine paths, or claims
that cannot be reproduced.

## 4. Plan quality rules

- Every changed behaviour has an owner file, a test, and a documentation destination.
- Every public or persisted contract states compatibility and error behaviour.
- Every new collection or batch response states ordering, limits, continuation, and empty-result rules.
- Every configurable limit states its default, validation, enforcement point, and restart or reload rule.
- Every security-sensitive input states bounds, validation, timeout, authorisation, logging, and failure
  mapping.
- Shared service invariants are implemented once and reused by every inbound surface.
- A feature is incomplete if its required REST, MCP, CLI, UI, or other declared surface is absent.
- Tests are derived from boundaries, interactions, regressions, and acceptance criteria, not merely from
  the implementation steps.
- Documentation changes are assigned in the same commit as the behaviour they describe.
- Do not prescribe a commit, push, merge, or pull operation; leave Git state changes to the user.

## 5. Handoff and implementation trace

When planning is complete, update the plan status and create `.work/implementation-trace.md` only when
implementation will span sessions or commits. The trace records each commit's status, files, tests,
validation evidence, deviations, and unresolved follow-ups. Keep it factual and concise.

The implementation phase must begin from the plan, not from transcript memory. Before each substantive
edit, confirm the named files and run the cheapest focused validation after the edit. Stop on failure,
repair, and revalidate before continuing. Revise the plan when verified scope or design changes; do not
silently diverge.

## 6. Completion checklist

Before declaring the plan ready:

- [ ] Baseline and constraints are verified against the current checkout.
- [ ] All affected surfaces and documentation are named.
- [ ] Dependencies and merge order are explicit.
- [ ] Each commit has files, behaviour, tests, documentation, and a focused gate.
- [ ] Risks have mitigations and rollback or containment actions.
- [ ] Out-of-scope items prevent accidental expansion.
- [ ] The plan is reproducible without the planning transcript.
- [ ] `.work/` remains ignored, untracked, and absent from published artefacts except the tracked
      instructions and skills that define this procedure.
