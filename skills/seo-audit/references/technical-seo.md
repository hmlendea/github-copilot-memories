# Technical SEO

## Construct An Indexability Matrix

For each sampled URL, record:
- requested URL, final URL, status and redirect sequence;
- applicable robots rules and access restrictions;
- initial and browser-presented robots metadata, plus `X-Robots-Tag`;
- declared canonical, canonical destination status and any observed search-engine-selected canonical;
- sitemap inclusion, internal discovery and principal-content availability;
- intended indexing policy and the evidence supporting the current state.

Separate crawling, indexing, canonical selection and search appearance. A robots prohibition can prevent a crawler from observing `noindex`; it is not an access-control mechanism or a dependable method of eliminating an indexed URL. Use authenticated access for confidential material.

## Crawlability And Response Semantics

- Inspect robots directives for the relevant user agent and URL, including resource URLs necessary for presentation. Distinguish an intentional exclusion from an accidental site-wide prohibition.
- Check permanent and temporary redirects, loops, avoidable intermediate responses, protocol changes and obsolete internal destinations. Preserve genuine temporary semantics rather than converting every redirect to permanent.
- Verify soft-404 responses, absent pages, maintenance responses and status mismatches. A timeout or local DNS error does not establish a server defect.
- Check HTTPS, certificate validity and mixed content. Report response-security concerns separately from SEO; do not invent ranking penalties for absent security headers.
- Use authorised Search Console exports, URL Inspection and aggregate crawler logs when available. Redact personal information and authenticate crawler identity rather than accepting a user-agent string as verification.
- Assess crawl efficiency from evidence of duplicated parameters, calendars, internal search, session URLs or faceted navigation. Do not impose a universal URL-length or page-depth ranking threshold.

## Canonicalisation And Pagination

- Align redirects, canonical declarations, internal links, sitemaps and language alternates with the intended canonical destination.
- Verify canonical destinations resolve to suitable indexable content; detect loops, conflicting declarations and erroneous cross-domain destinations. Canonical tags are signals, not guaranteed selections.
- Preserve useful URL parameters. Normalise duplicate variants only when their content and purpose justify consolidation.
- Assign distinct paginated content its own URL and canonical. Do not canonicalise every page to page one or apply `noindex` to every subsequent page.
- Provide crawlable sequential links for pagination, infinite scrolling and incremental loading. A control requiring interaction is not equivalent to an HTML link with a usable `href`.
- Do not prescribe `rel="next"` or `rel="prev"` as a Google indexing requirement; Google no longer uses those annotations.
- For filter combinations, decide which pages satisfy a distinct search intent. Coordinate crawl restrictions, indexing directives and canonicalisation rather than applying all three indiscriminately.

## JavaScript And Mobile Presentation

1. Compare initial HTML and browser DOM for title, description, canonical, robots directives, headings, principal content, internal links and structured data.
2. Investigate blocked resources, hydration errors, delayed requests and content requiring scrolling or interaction. A client-rendered architecture alone does not prove an indexing defect.
3. Serve decisive indexing directives consistently in the initial response. Do not rely on JavaScript to eliminate an initial `noindex` declaration.
4. Prefer server-generated critical metadata and timely commerce data where practical. Check the real crawler's documented capabilities rather than asserting that every crawler either executes or ignores JavaScript.
5. Compare mobile and desktop content, metadata, images and structured data. Record overlays, inaccessible navigation and unavailable principal content; use the UI review procedure for interaction and accessibility defects.

## Submission And Reverification

Validate [sitemaps](sitemaps.md) independently. Inspect IndexNow only for participating engines and explicitly authorised submissions; a submission does not guarantee indexing, even with a successful response. After authorised URL or template changes, repeat the indexability matrix and confirm that unaffected pages retain their intended policy.

Primary reference: [Google pagination documentation](https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading).
