# Structured Data

## Detect And Validate

1. Inspect JSON-LD, Microdata and RDFa in initial HTML and, where necessary, the browser DOM. Prefer JSON-LD for authoring without classifying supported existing formats as invalid.
2. Parse each document and graph. Check type names, identifiers, property types, required properties, entity relationships, dates and URLs using the vocabulary and consumer requirements.
3. Distinguish Schema.org validity, a search engine's current rich-result eligibility, and observed search appearance. Passing one does not guarantee either of the others.
4. Compare markup with visible content. Identify obsolete prices, unavailable offers, contradictory dates, invented ratings, concealed claims and template values that were never populated.
5. Inspect duplicate plugins or templates for conflicting entity identifiers and properties. Preserve stable `@id` relationships and correct `sameAs` links.
6. Use local validation for private material. Public validation services receive only public, authorised URLs or non-sensitive excerpts.

## Select Types From Content

| Content | Candidate Vocabulary And Checks |
|---------|---------------------------------|
| Articles and author profiles | `Article`, `BlogPosting`, `NewsArticle`, `Person`, `ProfilePage`; author, publisher, genuine dates and representative images |
| Business and service information | `Organization`, `LocalBusiness`, `Service`; identity, genuine service area and authorised public details |
| Navigation and site identity | `BreadcrumbList`, `WebPage`, `WebSite`; hierarchy and stable canonical destinations |
| Products and offers | `Product`, `ProductGroup`, `Offer`; variant relationships, price, currency, availability, shipping, returns and substantiated certifications |
| Reviews and ratings | `Review`, `AggregateRating`; authentic visible reviews, represented subject, counts and current restrictions on self-serving reviews |
| Software and repositories | `SoftwareApplication`, `SoftwareSourceCode`; genuine capabilities, supported platforms, licence and repository destination |
| Video and images | `VideoObject`, `ImageObject`; accessible media and thumbnails, accurate dates and duration, captions or transcripts when applicable |

This is a vocabulary selection aid, not a list of guaranteed Google rich-result types. Consult current type-specific documentation for events, employment, courses, live video, clips and other specialised content.

## Eligibility And Publication

- Verify restrictions and retirements at the time of the audit. Do not maintain an undated universal list of supported types.
- Distinguish FAQ content from FAQ rich-result eligibility. Check the current restricted eligibility rather than promising commercial FAQ rich results.
- Do not promise retired HowTo or sitelinks search-box presentation. Valid vocabulary can remain useful to other consumers; absence of Google support does not mandate deleting it.
- Return an evidence-linked schema diff and validation results. Omit optional unverifiable properties; if required facts are absent, report the blocker rather than inventing publishable values.
- Prefer timely product and offer data in the initial response when practical. Verify equivalence after browser execution and after template changes.
- After authorised implementation, validate representative page types and confirm that markup still describes their visible content. Report search appearance only when observed.

Primary references: [Schema.org](https://schema.org/), [Google structured-data policies](https://developers.google.com/search/docs/appearance/structured-data/sd-policies) and [Google search gallery](https://developers.google.com/search/docs/appearance/structured-data/search-gallery).
