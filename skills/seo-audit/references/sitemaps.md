# Sitemaps

## Inspect And Reconcile

1. Discover declared sitemaps from robots metadata, site configuration or an authorised Search Console export. Record which inventory supplied each URL.
2. Parse XML with DTD processing and external entity resolution deactivated. Bound downloads, decompression, child-file count and recursion; detect cyclic indexes.
3. Check the namespace, UTF-8 encoding, escaped values, absolute URLs, intended host and directory scope. Validate every referenced destination prior to retrieval.
4. Enforce at most **50,000 URLs** and **52,428,800 uncompressed bytes** per sitemap. Both boundary values are permitted. Divide larger inventories into files and use an index; validate indexes using their corresponding protocol limits.
5. Prefer intended canonical, indexable destinations returning successful content. Detect redirects, error responses, duplicate records and conflicting `noindex` directives.
6. Compare sitemap URLs with crawl-discovered URLs and the intended CMS or repository inventory. A sitemap-only URL is an orphan candidate, not a proven orphan when the crawl is incomplete.
7. Verify `lastmod` reflects a substantial content modification, not every generation or deployment. Identical dates are not intrinsically erroneous; require supporting evidence.

Google ignores `priority` and `changefreq`; their presence is not an XML validity defect. A sitemap supports discovery but does not guarantee crawling or indexing.

## Generate Or Revise

- Use the existing generator and source of canonical URLs where available; do not maintain a second manually divergent inventory.
- Partition by content type or operational requirements when useful, not solely by arbitrary URL totals.
- Preserve accurate modification dates and XML escaping. Validate URL and byte limits after serialisation, including non-ASCII URLs.
- Include image, video or news extensions only when relevant and supported by the content. Verify their current protocol requirements prior to generation.
- For language alternates, use the [international search procedure](../../i18n-localization/references/international-search.md); every corresponding record requires the intended alternate set and namespace.
- Publication and search-console submission require explicit authorisation. Report generated file names, counts, measured sizes, exclusions and validation results.

Primary references: [Sitemaps protocol](https://www.sitemaps.org/protocol.html) and [Google sitemap documentation](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).
