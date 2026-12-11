---
name: instruction-budget-audit
description: "Use when creating, reviewing, splitting, or optimising Copilot instructions, agents, prompts, or skills for context cost."
---

Optimise context without changing policy outcomes.
- Inventory words/bytes and activation: always-on, `applyTo`, semantic on-demand, or manual.
- Measure automatic payload for representative paths; file size alone is not context cost.
- In an authorised session sample, distinguish definitions discovered, injected, explicitly loaded and demonstrably used. Compare repeated reads, tool errors, latency and token measures where available. Treat zero observed use as a candidate for review, not permission to deactivate a safeguard; exercise rare critical scenarios prior to changing activation.
- Prioritise verbose output, large always-on sources, injected tool schemas, repeated reads, then minor prompt wording.
- Always-on: universal invariants only. Move domain/workflow rules to narrow `applyTo` or semantic discovery.
- Limit each file to one concern. Remove a rule as duplicated only when its source is guaranteed to co-activate; independently installed skills and linked references do not load together automatically. Make essential procedures and safeguards self-contained, or explicitly direct users to load a required companion.
- Preserve protected mappings, templates, examples, thresholds, exceptions, and public contracts; hash or count them before/after mechanical edits.
- Prefer compact declarative invariants over procedural repetition.
- Maintain a stable model, reasoning effort, agent, skill, and tool configuration during a session; use `session-handoff` when changing them.
- Validate frontmatter, activation, required rules, whitespace, and focused representative tasks after each slice.
- Enforce the hard frontmatter limits: a `SKILL.md` `description` of at most 1024 characters, measured as written, in a single-line double-quoted scalar. A description that exceeds 1024 characters is a load error rather than a cost trade-off, so compress the description and move the displaced detail into the body or `references/`.
- Report baseline, changed surfaces, measured payload reduction, and residual risk; never infer billing savings from file size or request count.
