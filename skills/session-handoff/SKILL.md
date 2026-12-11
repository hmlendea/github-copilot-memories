---
name: session-handoff
description: "Use when transferring an assignment between sessions, agents or hosts, changing topic, model, reasoning effort or tools, or conducting a requested session retrospective."
---

For a transfer, prepare a dated handoff in `.work/progress/<task>.md` as specified by [work-directory](../work-directory/SKILL.md). Include:
- objective and acceptance criteria
- verified decisions and constraints
- modified files and current state
- validation commands and results
- unsuccessful attempts, with the method and reason each proved inadequate
- unresolved blocker or exact next action, sufficiently precise to proceed without the transcript

Link to the current plan and supporting artefacts rather than reproducing them. Exclude transcript narration, superseded options, verbose diagnostics, secrets and unrelated context. Recheck volatile state at resumption. Retain the selected model, agent and tools within the receiving session. Preserve the limits of prior authorisation; a handoff grants no additional authority and does not launch a session.

For a requested retrospective, distinguish an implementation error from a review omission. Cite the decision or omitted check; inspect whether a suitable check exists but did not run. Recommend one change proportional to the evidence: a navigation reference for a discovery delay, an automated check for a mechanical error, or clearer guidance for a judgement call. Present recommendations for review without modifying agent configuration.
