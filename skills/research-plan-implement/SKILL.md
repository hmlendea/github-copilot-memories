---
name: research-plan-implement
description: "Use to implement a non-trivial capability from a specification or dependent tickets, with separate sessions for investigation, planning and implementation."
---

For non-trivial changes, use a separate session for each phase. Implement trivial or single-file edits directly.

1. **Investigation:** document evidence, relevant files and constraints in `PLAN.md`, then stop.
2. **Planning:** derive an ordered set of assignments from `PLAN.md` alone. Record each slice's prerequisites, affected files, acceptance check and decisions reserved for the user, then stop.
3. **Implementation:** use the plan, not the transcript. Load only the files it names. Select slices whose prerequisites have passed verification. Parallel execution is optional and requires independent change surfaces. Integrate and verify each result; only then treat its dependants as ready. For test-first changes use [test-design](../test-design/SKILL.md).

Use [session-handoff](../session-handoff/SKILL.md) between phases and [verify-before-continue](../verify-before-continue/SKILL.md) after each substantive edit. Review the combined diff against the specification and applicable standards. Ticket closure, branch creation, commits and publication are separate operations requiring explicit authorisation.
