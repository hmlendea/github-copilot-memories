# Rendered Interface Verification

Consult this reference when defining evidence for a substantial interface change, investigating a visual issue not captured by a heuristic audit, or reviewing desktop or game interfaces.

## Select The Matrix

| Surface | Evidence To Collect |
|---|---|
| Web | Current browser render at relevant breakpoints, narrow and wide extremes and short heights. Exercise zoom, keyboard, touch and pointer as supported. Inspect clipped descendants and obscured controls as well as page-level overflow. Use [Playwright Testing](../../playwright-testing/SKILL.md) when automating a reproducible browser case. |
| Native mobile | Supported device classes, orientation, safe areas, maximum supported system text scale, assistive technology and system Back. Complete the [native and mobile checklist](pro-rules.md) using the platform's units and accessibility settings. |
| Desktop | Supported sizes, minimum window dimensions, display scaling, multiple monitors as applicable, keyboard shortcuts, window and dialog focus, and system file interaction. An embedded browser also requires the applicable web checks. |
| Game | Running engine or delivered player at supported aspect ratios, resolution and viewing distance. Verify visibility over representative world backgrounds, safe areas, subtitle and text scale, active input prompts, gamepad focus and Back, paused and unpaused contexts, and reduced shake or flashing. Use engine metrics rather than web performance scores. An HTML prototype does not verify the player. |

Record the actual browser or platform, dimensions, scaling, theme, locale, input and data condition. Include long content, translated or right-to-left layouts where supported, reduced motion and relevant contrast modes. Select cases from component risks rather than multiplying every permutation.

## Distinguish Standards From Design Heuristics

For web assessments, record the applicable [WCAG 2.2](https://www.w3.org/TR/WCAG22/) level; use AA as a design baseline where the project states none. Apply the relevant criteria and exceptions, not every platform convention as a conformance rule.

- Measure text contrast against the composed background, including overlays, gradients, imagery and each supported theme. WCAG AA specifies 4.5:1 for normal text and 3:1 for qualifying large text (18 pt regular or 14 pt bold) and for necessary non-text component or graphical information under the applicable criteria. Do not round a failing value up.
- Distinguish exploratory zoom checks from Reflow (1.4.10), which uses an equivalent width of 320 CSS px for vertical content, with exceptions for content requiring two-dimensional layout. Also verify text resizing to 200% under Resize Text (1.4.4). A responsive screenshot alone does not establish either result.
- Web target size (2.5.8) uses 24×24 CSS px or an applicable exception. Native recommendations use platform-specific units. Evaluate partly obscured focus separately from fully obscured focus, and distinguish the AA floor from stricter project requirements. Test a non-drag single-pointer alternative separately from keyboard operation.
- An accessibility tree, screenshot, automated scan or contrast estimate does not establish complete conformance or substitute for assistive-technology testing. Report each separately.

## Compare And Report

1. Capture the current baseline and rerun affected cases after correction under equivalent conditions. Use authorised synthetic or isolated data for submissions, deletes, uploads and failure simulations; do not indiscriminately activate live controls with side effects.
2. Record expected and observed results for the principal operation, recovery and responsive states. Inspect the rendered tokens and dimensions with [Design Systems And Layout Geometry](design-system.md), use [Interaction, Content And Motion](interaction-design.md) for conditional states and temporal evidence, and apply the [Art Direction And Page Composition](art-direction.md) critique when identity is in scope.
3. Separate confirmed defects, justified exceptions and preferences. Report material checks as verified, unsuccessful or unverified. If execution is unavailable, state which review used source or prior captures and what remains unverified. Do not infer field performance from a local trace or quantify UX improvement from one screenshot.

For evaluating the design procedure itself, use [Agent Regression Evals](../../agent-regression-evals/SKILL.md) with reproducible cases: a scoped focus repair in an existing brand, an unconstrained landing page, an asynchronous operation with recovery, and a native or game surface without a runnable target. Compare observed edits and evidence, not the presence of recommendations or the agent's self-assessment.
