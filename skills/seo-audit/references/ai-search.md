# AI Search

## Separate The Objectives

Distinguish answer engine optimisation (AEO), including featured snippets and People Also Ask, from generative engine optimisation (GEO), including generated replies and source citations. Define the platform, query set, audience, region and measurement method; success in one interface does not prove success in another.

## Assess Content And Entities

- Provide accurate, intelligible responses to genuine reader questions, supported by relevant sources and original evidence. Self-contained sections can assist readers; fixed passage lengths and exact-question repetition are not eligibility requirements.
- Use lists for procedures and tables for real comparisons. Do not fragment useful content solely to satisfy a presumed AI extraction rule.
- Verify entity names, authors, affiliations and official profile links. Use `sameAs` only for the identical entity, not a related subject.
- A Wikipedia article is not a universal prerequisite for a knowledge panel. Do not fabricate profiles, create promotional encyclopaedia records or simulate independent endorsements.
- Inspect image and video context where useful, without assuming that additional media guarantees citations.

## Inspect Access And Controls

1. Compare initial HTML and browser content; verify the relevant platform's documented access and presentation capabilities.
2. Record each crawler token, purpose, applicable policy and observed access separately. Training, search discovery and user-initiated retrieval are distinct.
3. For OpenAI, distinguish `GPTBot` for potential training use, `OAI-SearchBot` for search and `ChatGPT-User` for user-initiated requests. User-initiated retrieval may not observe robots rules in the manner of automated crawlers.
4. Consult current vendor documentation for other crawlers and Google controls. Do not equate `Google-Extended` with Google Search indexing or change the proprietor's training preference to pursue visibility.
5. For Google generative search, verify current indexing, snippet and Search Console eligibility requirements. Relevant controls and product availability can change.
6. Treat `llms.txt` as an optional interoperability experiment for services that document using it, not a Google ranking or inclusion requirement. Verify published links if the user requests it; do not score its absence as a defect.
7. Machine-readable licensing proposals require a stated publisher policy and verified consumer support. Never invent licensing terms or imply that a file automatically grants permissions or enforces a licence.

## Measure Rather Than Promise

- Record platform, date, query, language, region, account context and observed citation URL for each sample. Separate a brand mention from a linked source citation and an observed referral.
- Repeat a fixed query set under comparable conditions. Generated responses vary; one result does not establish durable coverage or a causal improvement.
- Report coverage denominators, inaccessible platforms and attribution limitations. Do not label a readiness judgement as measured visibility.
- Preserve ordinary SEO and content quality. No special schema, universal word count or guaranteed citation formula exists.
- Do not recommend Google's retired sitelinks search box. Distinguish retired search presentation from a Schema.org type that remains valid for another consumer; verify `speakable` support rather than prescribing it universally.

Primary references: [Google generative search documentation](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide), [OpenAI crawler documentation](https://developers.openai.com/api/docs/bots) and [Google sitelinks search box retirement](https://developers.google.com/search/blog/2024/10/sitelinks-search-box).
