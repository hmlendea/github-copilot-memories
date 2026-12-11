# International Search

## Map Equivalent Pages

1. Identify the supported languages and regions, intended audience and canonical destination of each public page.
2. Group genuine translations or regional equivalents. Do not map unrelated pages or direct every translated article to a language homepage.
3. Record the implementation method: HTML `link` annotations, HTTP `Link` headers or XML sitemap annotations. Google treats the three methods equivalently; multiple methods are permitted but must agree.
4. Separate translation completeness, HTML language metadata and search annotations. `hreflang` does not repair untranslated content.

## Validate Annotations

- Check supported language codes, optional region codes and supported script subtags with current search-engine documentation. Region-only codes are invalid; `en-GB`, not `en-UK`, identifies the United Kingdom.
- Preserve valid generic language codes, including `zh`; specify script or region only when it represents the content and intended audience.
- Use fully qualified alternate URLs and include the page itself. Confirm reciprocal annotations between corresponding pages, including cross-domain equivalents.
- Report the affected relationships precisely. An absent reciprocal relationship does not prove that every otherwise valid pair is ignored.
- Align alternates with the intended canonical versions. Distinct translations normally remain canonical in their own language; near-identical regional variants require an explicit canonical policy rather than automatic consolidation.
- Check final status, indexability, redirects and canonical destinations. Report mismatched URL forms and obsolete alternates.
- Use `x-default` when a language selector or deliberate default destination is useful. It is optional; its absence alone is not a defect.
- For XML, verify the XHTML namespace and identical intended alternate sets for corresponding records. Apply sitemap URL and uncompressed-size limits.
- Confirm visible language selection and discoverable locale URLs. Do not rely exclusively on IP-based or browser-language redirects that prevent access to alternatives.

## Generate And Verify

Use the existing page-equivalence model rather than composing independent lists in each template. Generate the selected annotation method, parse it, verify reciprocal pairs and inspect representative pages after publication. For cross-domain sets, verify both directions without presuming control over the other domain.

Report locale, URL, canonical destination, self-reference, reciprocal status, optional default and evidence gaps. Do not revise live redirect, indexing or publication policies without authorisation.

Primary reference: [Google localised-version documentation](https://developers.google.com/search/docs/specialty/international/localized-versions).
