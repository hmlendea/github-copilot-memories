# Better Design Integration

## Provenance And Reuse Boundary

The interface procedures draw on [Moddingflow Better Design v1.8.0, revision c373ad7fa122b8c0d63b1be756443cc93a56e71d](https://github.com/Moddingflow/better-design/tree/c373ad7fa122b8c0d63b1be756443cc93a56e71d), dated 27 October 2026. The source is published under the [MIT licence](https://github.com/Moddingflow/better-design/blob/c373ad7fa122b8c0d63b1be756443cc93a56e71d/LICENSE), copyright 2026 Moddingflow. Its direction and page-composition references also credit [Hallmark](https://github.com/Nutlope/hallmark) and [Impeccable](https://github.com/pbakaus/impeccable).

The integration restates applicable concepts in independently composed procedures. It introduces no upstream scripts, stylesheets, templates, presets, fonts, media, agents, dependencies or installation steps. The existing skill names and activation mechanisms remain unchanged.

## Concept Placement

Source names identify files in the [pinned reference directory](https://github.com/Moddingflow/better-design/tree/c373ad7fa122b8c0d63b1be756443cc93a56e71d/skills/better-design/references).

| Source Material | Responsible Procedure |
|---|---|
| `art-direction.md`, `direction-deal.md`, `fonts.md`, `house-style.md`, `materials.md`, `page-anatomy.md` | [Art Direction And Page Composition](../../skills/ui-design-review/references/art-direction.md) derives and compares product-specific concepts, preserves a deliberate visual system and composes for the visitor's purpose. |
| `design-md.md`, `layout-geometry.md` | [Design Systems And Layout Geometry](../../skills/ui-design-review/references/design-system.md) reconciles the documented and implemented system and measures the rendered layout. |
| `ai-slop.md`, `behavior-and-content.md`, `design-contract.md`, `effects-library.md`, `motion.md` | [UI Design Review](../../skills/ui-design-review/SKILL.md) selects the scope; [Interaction, Content And Motion](../../skills/ui-design-review/references/interaction-design.md) covers operation contracts, informative copy, loading, uploads, reordering and motion. The visual critique resides with art direction. |
| `platform-adapters.md`, `sources.md`, `validation.md`, `web-quality.md` | [Rendered Interface Verification](../../skills/ui-design-review/references/rendered-interface.md) owns platform-specific evidence and distinguishes standards from preferences. Existing [Playwright Testing](../../skills/playwright-testing/SKILL.md) and [Performance Profiler](../../skills/performance-profiler/SKILL.md) procedures retain browser automation and measured performance. |
| `evaluations.md` | [Agent Regression Evals](../../skills/agent-regression-evals/SKILL.md) retains comparative evaluation. The rendered-interface reference supplies representative design cases. |

## Deliberate Adaptations

- Compare genuinely distinct candidates when the brief leaves identity open. Do not prescribe random ranks, maintain a cross-project direction log, or apply a default visual preset. Keep concept selection subordinate to the user's purpose and established constraints.
- Treat page counts, motion timings and visual conventions as contextual heuristics. Adopt an effect only when it serves an identified purpose and retains accessibility, reduced-motion and performance safeguards.
- Reuse existing browser and platform tools rather than creating a parallel validation suite. Manual observation and measurements remain necessary; the existing heuristic audit does not certify accessibility, motion or visual quality.
