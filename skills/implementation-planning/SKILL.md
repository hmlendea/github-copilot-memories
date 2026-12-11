---
name: implementation-planning
description: "Use to clarify requirements, prepare a specification or questionnaire, map unresolved decisions, or divide a non-trivial repository change into independently verifiable tickets and a phased implementation plan."
---

# Implementation Planning

For a requirements interview, specification, decision map or ticket breakdown, use
[Requirements and Tickets](references/requirements-and-tickets.md). Deliver only the requested artefact.
For a non-trivial implementation plan, use the procedure below prior to modifying production code.
It applies to multi-file capabilities, changes spanning architectural boundaries, migrations and
changes requiring independently reviewable commits, not to trivial single-file corrections.

## 1. Prepare the Planning Workspace

1. Read the repository orientation sources, applicable instructions, and relevant existing documentation.
2. Consult the repository's `.work/INDEX.md`, `.work/context.md` and relevant records when present.
3. Ensure Git excludes `.work/` via `.git/info/exclude`; never include it in tracked configuration.
4. Create or revise `.work/implementation-plan.md`. Create `.work/context.md` only for durable repository
   facts that are expensive to rediscover. Do not store secrets or unnecessary personal data.
5. Treat existing notes as leads. Verify every fact that affects the plan against the current checkout.

## 2. Investigate Prior to Planning

Record observations rather than suppositions. Identify the responsible component and inspect only the relevant constraints:
- repository structure, build and test entry points, current branch and baseline status;
- architecture and dependency boundaries, conventions, public interfaces, persistence and configuration;
- affected user journeys, API routes, command or tool surfaces, response and serialisation contracts;
- existing tests, fixtures, CI gates, documentation, operational procedures and known failure semantics;
- local data only when essential, and only as measured, non-portable evidence that the implementation
  must not depend on. State the path and exclusion without copying private records into tracked files.

For each important fact, name the source: file and line, command, test, documentation, or measurement.
Distinguish observed, inferred and unresolved items. Resolve blockers prior to assigning implementation;
do not substitute plausible design for evidence.

## 3. Compose the Plan

Use this structure in `.work/implementation-plan.md`:
1. **Title and status** — objective, status, baseline revision, target branch, and scope.
2. **Baseline facts and constraints** — verified architecture, data, compatibility, security, and
   operational constraints. Include relevant architecture conventions and prohibited dependencies.
3. **Cross-cutting design decisions** — configuration and limits, compatibility, ordering, pagination
   or budgeting, response structures, routes, error semantics, security boundaries, and parity between
   surfaces. Explain the alternatives considered where the choice is consequential.
4. **Validation gate** — exact build, lint, test, static-analysis, documentation, and smoke commands.
   Define the least expensive focused gate for each commit and the more extensive gate for a pull request.
5. **Pull-request and commit overview** — a table with number, branch, capability, surfaces, dependencies
   and independently releasable scope. Include a dependency graph when useful.
6. **Pull-request details** — for every commit, specify the objective, exact files, observable results, tests,
   documentation revisions, acceptance criteria and required validation evidence. Sequence commits by
   dependency; each releasable slice includes its relevant domain, service, API, interface and documentation changes.
7. **Merge and release verification** — merge order, rebase policy, cross-surface equivalence checks,
   migration or data-copy precautions, manual smoke checks, and documentation consistency checks.
8. **Risks and mitigations** — include compatibility, data integrity, response size, security, test
   drift, route or contract collisions, operational rollback, and incomplete-surface risks.
9. **Out of scope** — explicit exclusions and future extension points.
10. **Appendices** — reproducible measurements, inventories, calculations, route maps, schemas, or
    fixture-generation instructions that support the decisions.

Use precise prose, stable repository-relative paths, exact symbols, concrete test names and
numbers derived from evidence. Exclude local records, credentials, machine-specific paths and
unverifiable claims from published artefacts.

## 4. Plan Quality Rules

- Identify the responsible file, test and documentation destination for each functional change.
- Specify compatibility and error semantics for every public or persisted contract.
- For each proposed collection or batch response, specify ordering, limits, continuation and the result for zero items.
- Every configurable limit states its default, validation, enforcement point, and restart or reload rule.
- Every security-sensitive input states bounds, validation, timeout, authorisation, logging, and failure
  mapping.
- Shared service invariants are implemented once and reused by every inbound surface.
- A capability is incomplete if its required REST, MCP, CLI, UI or other declared surface is absent.
- Tests are derived from boundaries, interactions, regressions, and acceptance criteria, not merely from
  the implementation steps.
- Assign documentation revisions to the commit that changes the corresponding functionality.
- Do not prescribe a commit, push, merge or pull operation; the user controls Git state changes.

## 5. Handoff and Implementation Trace

When planning is complete, revise the plan status. Create `.work/implementation-trace.md` only when
implementation will span sessions or commits. Record each commit's status, files, tests,
validation evidence, deviations and unresolved actions.

Start implementation from the plan, not from transcript memory. Confirm the named files prior to each
substantive edit and run the least expensive focused check afterwards. Stop on failure, repair and
revalidate prior to continuing. Revise the plan when verified scope or design changes.

## 6. Completion Checklist

Verify the plan:
- [ ] Baseline and constraints are verified against the current checkout.
- [ ] All affected surfaces and documentation are named.
- [ ] Dependencies and merge order are explicit.
- [ ] Each commit specifies files, observable results, tests, documentation and a focused gate.
- [ ] Each risk identifies a mitigation and a rollback or containment action.
- [ ] Out-of-scope items prevent accidental expansion.
- [ ] The plan is reproducible without the planning transcript.
- [ ] `.work/` remains ignored, untracked, and absent from published artefacts except the tracked
      instructions and skills that define this procedure.
