# Links

## Internal Discovery

- Construct a bounded directed graph of crawlable links, recording source, destination, anchor text, status and redirects. Normalise only equivalent URLs; preserve parameters that identify distinct content.
- Identify principal pages with inadequate contextual links, inaccessible destinations and excessive navigation depth relative to the site's purpose.
- Reconcile the graph with sitemaps and the intended content inventory. Zero discovered incoming links indicates an orphan candidate; one incoming link does not constitute an orphan.
- Inspect ambiguous or vacant anchors, inaccessible controls and repeated keyword manipulation. Prefer descriptive links that assist readers; there is no universal link count or anchor-percentage requirement.
- Distinguish `nofollow`, `sponsored` and `ugc` annotations from access controls. Preserve deliberate annotations and apply current search-engine guidance rather than indiscriminately eliminating them.

## External Links And Backlinks

1. Separate outbound links observed on a page from inbound links reported by a provider. Common Crawl URL-index records establish archived URLs, not a comprehensive backlink graph.
2. Record the backlink export's provider, date, coverage and limitations. An absent record does not establish an absent link.
3. Verify important referring pages, destinations, redirects and contextual relevance where access permits. Provider authority scores and anchor distributions are diagnostics, not official ranking factors or automatic toxicity verdicts.
4. Prioritise defective internal destinations and valuable inbound links pointing to obsolete pages. Redirect to genuinely equivalent content only; do not redirect every absent page to the homepage.
5. Distinguish persistent HTTP errors from temporary rate limits, bot restrictions and local retrieval errors.

## Acquisition And Remediation

- Recommend original studies, useful tools, accurate documentation and relevant editorial outreach. Do not automate unsolicited bulk contact or manufacture reviews, endorsements, reciprocal schemes or purchased ranking links.
- A promotional or sponsored relationship requires truthful disclosure and suitable link qualification.
- Do not generate or submit a disavow list solely from provider scores, unfamiliar languages or low-authority domains. Verify a substantial unnatural-link problem and current official guidance; obtain explicit authorisation for any submission.
- For a verified manual action, preserve the notice, documented remediation and reconsideration requirements without promising a restoration date.

Report affected source and destination URLs, evidence, impact, confidence, proposed correction and a repeatable verification step.
