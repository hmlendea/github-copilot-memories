# Visual And Accessibility

## Visual Regression

1. Identify the visual contract and select a component screenshot or a representative full-page layout. Do not multiply every test by every browser, locale and viewport without a distinct risk.
2. Stabilise browser version, operating system, fonts, viewport, scale, locale, time and data. Generate and compare baselines in equivalent environments.
3. Await application readiness, font loading and required image decoding. Use `toHaveScreenshot()` for retrying screenshot assertions rather than an immediate capture followed by a generic comparison.
4. Use `animations: 'disabled'` when animation is not the contract. Finite CSS animations advance to completion; infinite animations return to their initial state for capture. JavaScript animation requires its own deterministic state.
5. Mask only intentionally variable regions. Never mask the component under verification or change page content so substantially that the screenshot no longer represents the application.
6. Set explicit, justified pixel or ratio tolerances. Do not increase them merely to conceal an unexplained difference.
7. Inspect expected, observed and difference images. Revise baselines only for intentional changes, with human review and the relevant browser/project selection.
8. Maintain distinct snapshot names by test, project and relevant variant. Do not replace functional assertions with enormous snapshots.

Canvas/GPU limitations are covered in [Interaction Testing](interaction-testing.md).

## Accessibility

- For a WCAG 2.2 assessment, record the conformance level and the complete user processes examined. Where the criteria apply, manually verify focus is not obscured, dragging has a non-dragging alternative, and pointer targets satisfy size or spacing requirements. Cite the applicable criterion and document exceptions rather than inferring a verdict from one viewport or scanner.
- If the project uses `@axe-core/playwright`, run `AxeBuilder` after relevant dynamic content is available and select the applicable WCAG rules. Exercise relevant states, including dialogs, menus, errors and asynchronous content.
- Scope exclusions narrowly with a documented reason and review date. An excluded region or vacuous scan must not be reported as compliant.
- Test keyboard navigation, visible focus, accessible names, roles, checked/expanded/selected states, skip links and live-region content.
- For dialogs, verify initial focus, containment, Escape operation and return to the initiating control.
- Exercise reduced motion, forced colours and relevant contrast modes. Automated contrast checks are limited for images, gradients and overlapping content.
- Use `toMatchAriaSnapshot()` where the installed version supports it and structural accessibility is the contract. An ARIA snapshot is not equivalent to axe analysis or assistive-technology testing.
- Load [UI Design Review](../../ui-design-review/SKILL.md) for the complete interface review. Automated scans are unable to establish complete accessibility conformance; report manual and screen-reader gaps.

## Localisation

- Configure browser locale and time zone separately from the application's selected language. Verify the configured language negotiation, route, persisted preference and `Accept-Language` contract.
- Test locale switching, reload persistence, fallback text, translated accessible names, date/number/currency formats and right-to-left layout where supported.
- Use independent expected examples, not the identical application formatter on both sides of an assertion. Currency is part of the data, not an inference from interface locale.
- Examine text expansion, clipping, font availability, bidirectional content and layout at relevant viewports. Maintain distinct visual baselines where locale changes presentation.
- Load [Localisation](../../i18n-localization/SKILL.md) for translation-key, interpolation, CLDR and pseudo-locale verification. A browser screenshot does not replace those checks or authorise machine translation.

## Performance Evidence

- Separate test-suite duration from application performance. Measure equivalent environments, browser versions, warm/cold cache conditions, data and resource constraints.
- Load [Performance Profiler](../../performance-profiler/SKILL.md) and its [Web Performance](../../performance-profiler/references/web-performance.md) reference for budgets and measurement interpretation.
- Collect navigation/resource timing, performance entries or browser traces for the relevant interaction. Install observers prior to the measured event and specify when collection is complete.
- Use repeated measurements and report variation. Do not assert a global production budget from one noisy CI sample.
- LCP, INP and CLS are the current Core Web Vitals; FID is historical. Laboratory interaction results or Lighthouse scores do not establish field INP or a field-data pass.
- Treat Chromium CDP, non-standard memory APIs and Lighthouse integration as conditional tooling, not cross-browser guarantees. Do not substitute zero for an unavailable metric.

Primary references: [Visual Comparisons](https://playwright.dev/docs/test-snapshots), [Accessibility Testing](https://playwright.dev/docs/accessibility-testing) and [ARIA Snapshots](https://playwright.dev/docs/aria-snapshots).
