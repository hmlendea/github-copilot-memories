---
name: github-discoverability
description: "Use for GitHub repository SEO, search discoverability, topics and metadata, README clarity and conversion, community readiness, comparable-repository benchmarks, documentation-site discovery, release presentation, or traffic measurement. Separates public evidence from permission-limited analytics and preserves repository documentation templates."
---

# GitHub Discoverability

Assess discovery, comprehension and useful adoption separately. GitHub does not publish a complete ranking formula; stars, forks and activity do not establish ranking weights or product quality.

## Establish Scope And Collect

1. Resolve the repository and intended audience from the request or repository metadata. Identify relevant search intents and the desired next action: installation, documentation, contribution or evaluation.
2. Use `gh` for GitHub operations, collecting only required metadata and bounded result sets. If authentication is unavailable, use authorised public evidence or local files and label inaccessible sections unverified.
3. Inspect description, topics, homepage, social preview, principal documentation, licence, examples, releases and community files. An unavailable API or permission error is not a repository defect.
4. Exclude tokens from commands, reports and archives. Check the current endpoint permissions rather than requesting an invented traffic scope or wider access than necessary.
5. Audit only unless changes were requested. Repository renaming, topic changes, settings, issues, releases and external promotion require explicit authorisation.

## Assess The Reader's Route

- Does the initial description explain the purpose, audience and differentiator without unsupported claims?
- Are topics relevant to real capabilities and usage? GitHub permits at most 20 topics; do not exhaust the limit with unrelated terms.
- Can a reader locate prerequisites, a working initial example, supported versions, limitations, licence and support routes?
- Do example commands, images, badges, relative links and documentation destinations resolve and describe current functionality?
- Do contribution, security and community documents describe genuine processes rather than merely exist?
- Do releases communicate material changes and compatibility? Do not recommend artificial release activity or popularity manipulation.
- Does the documentation site independently provide accurate titles, canonical destinations, discovery and installation routes? Use [SEO Audit](../seo-audit/SKILL.md) when a website audit is required.

Load [GitHub Markdown Template Fidelity](../github-md-template-fidelity/SKILL.md) prior to revising governed repository documents. Improve permitted content without replacing fixed prose, changing mandatory headings or inventing evidence. Use [Repository Documentation](../repository-documentation/SKILL.md) only when substantive repository documentation generation is requested, not for a bounded discoverability audit.

## Benchmark Comparable Repositories

1. Define a fixed, relevant query set and comparable repositories by audience, capability and distribution model.
2. Record query, filters, result ordering, date, authentication context, result limit and observed position. Beyond the sampled results means not observed within that limit, not absent from GitHub.
3. Compare metadata, examples, documentation and reader routes with linked evidence. Distinguish a relevant capability gap from a popularity difference.
4. Repeat under comparable conditions after an authorised change. Search results fluctuate; a single movement does not prove causation.

## Preserve Measurement Integrity

- GitHub traffic endpoints cover a rolling 14-day window. Collect authorised snapshots within that window when historical analysis is requested; do not install recurring collection without permission.
- Store private snapshots only in an explicitly permitted, Git-excluded location. Include UTC collection time, repository, endpoint, covered interval and aggregation level.
- Preserve source snapshots. Derive trends by repository, endpoint and time bucket, selecting the appropriate observation for an overlapping bucket rather than summing repeated snapshots.
- Do not sum daily unique visitors or cloners into a purported period-wide unique total. Popular referrers and paths are truncated summaries, not complete attribution.
- Separate views, unique visitors, clones, stars and forks. Ratios between unrelated populations are proxies, not verified conversion funnels.
- Treat unavailable periods and denied access as absent evidence, not zero traffic. Respect rate-limit headers and use bounded retries only for retryable conditions.

## Report And Verify

Return scope, evidence-linked observations, confidence, user consequence, ordered corrections and unavailable checks. For recurring measurement, include a dated scorecard of discovery, traffic, adoption proxies, maintenance and one clearly specified experiment.

Prioritise reader obstructions and inaccurate claims rather than cosmetic metadata scores. Verify authorised edits via documentation checks and repeated API or search observations where available; state what remains unverified.

API contract: [GitHub repository traffic](https://docs.github.com/en/rest/metrics/traffic).
