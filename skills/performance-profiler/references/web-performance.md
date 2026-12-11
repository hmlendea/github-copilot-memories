# Web Performance

## Establish Comparable Evidence

- Record page or origin scope, device category, collection period, percentile, tool version and measurement source.
- Use real-user field data, including CrUX when available, for field assessments. State when only origin data is available; do not label it as a measurement of a specific page.
- Use Lighthouse, browser traces or equivalent laboratory tools for diagnosis. A laboratory score, Total Blocking Time or an HTML heuristic does not establish field INP or a Core Web Vitals pass.
- Treat absent field data as unverified, not satisfactory. Compare equivalent device populations and periods; a rolling field-data window does not immediately demonstrate a deployment's effect.

At the **75th percentile**, use these inclusive satisfactory thresholds for all three metrics:

| Metric | Satisfactory | Requires Improvement | Poor |
|--------|--------------|----------------------|------|
| Cumulative Layout Shift (CLS) | At most 0.1 | Above 0.1 to 0.25 inclusive | Above 0.25 |
| Interaction to Next Paint (INP) | At most 200 ms | Above 200 ms to 500 ms inclusive | Above 500 ms |
| Largest Contentful Paint (LCP) | At most 2.5 s | Above 2.5 s to 4 s inclusive | Above 4 s |

INP superseded First Input Delay (FID); retain historical metric labels when comparing archived data, but do not use FID as the current responsiveness criterion.

## Diagnose The Measured Constraint

- LCP: identify the measured element, then distinguish server response time, resource discovery delay, resource transfer duration and element presentation delay. Optimise the dominant measured component.
- INP: exercise representative interactions and inspect input delay, event processing and presentation delay. Investigate prolonged main-thread operations, third-party scripts, synchronous activity and repeated layout calculation.
- CLS: identify shifting elements and reserve dimensions for images, advertisements, embeds and dynamic content. Inspect font substitution and late content insertion.
- Inspect request dependencies, compression, cache policy, font files and third-party resources from network evidence. A large dependency or an absent resource hint alone does not prove the principal cause.
- Limit preloads and elevated priority to measured critical resources. Loading every resource urgently creates contention.

## Images And Media

1. Inventory image URL, transfer bytes, intrinsic and displayed dimensions, format, responsive candidates, loading policy and role in LCP.
2. Compare visual quality and transferred size prior to selecting AVIF, WebP, JPEG, PNG or SVG. Preserve required compatibility and fallback formats; do not declare one format universally incorrect.
3. Verify `srcset` and `sizes` correspond to the real layout and device pixel ratio. Check the resource the browser selected, not merely the presence of attributes.
4. Do not lazy-load the measured LCP image. Use `fetchpriority="high"` only where justified; defer suitable off-screen media.
5. Reserve an aspect ratio or dimensions. Inspect decoding and font or media-induced layout changes under realistic conditions.
6. Preserve descriptive alternative text for informative images and `alt=""` for decorative images. File names, captions and surrounding text must describe the content without keyword stuffing.
7. Check image and video resource accessibility, CDN caching, stable thumbnails and captions or transcripts. Confirm schema describes the visible media when relevant.

Image-size budgets depend on role, dimensions, device and quality; do not treat a universal byte threshold as a ranking penalty. Report measured savings and visual comparison, not unsupported estimates.

## Verify

Repeat the original interactions and laboratory conditions after each authorised correction. Report field and laboratory results separately, including absent data and residual uncertainty. Use [UI Design Review](../../ui-design-review/SKILL.md) for accessibility and responsive presentation, and [SEO Audit](../../seo-audit/SKILL.md) for indexing and content questions.

Primary reference: [Web Vitals](https://web.dev/articles/vitals).
