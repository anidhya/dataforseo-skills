---
name: dataforseo
description: Use when the user asks about SEO research, SERP scraping, keyword volume/difficulty, backlinks, competitor domain analysis, Google/YouTube search results, Lighthouse audits, WHOIS/tech stack lookups, brand mentions, or LLM/ChatGPT visibility — anything that needs DataForSEO APIs.
version: 0.1.0
---

# DataForSEO

Wraps the [DataForSEO MCP server](https://github.com/dataforseo/mcp-server-typescript) — ~80 tools across 9 modules for SERP data, keyword research, backlinks, on-page audits, domain analytics, and AI-visibility tracking.

## When to use

Invoke whenever the user's request involves any of:

- Search results / SERP features (Google, Bing, YouTube) — organic positions, paid ads, rich snippets
- Keyword research — search volume, CPC, difficulty, trends, related/suggestions
- Competitive analysis — ranked keywords, domain competitors, SERP overlap, keyword gap
- Backlinks / authority — referring domains, anchor text, new/lost links, spam score
- On-page audits — content parsing, Lighthouse scores, instant page analysis
- Domain intelligence — WHOIS, technology stack detection
- Content / brand monitoring — phrase trends, citation tracking, mention summaries
- AI visibility — ChatGPT scraping, LLM mention tracking
- Business listings — Google Business / Trustpilot / TripAdvisor data

If you are not sure whether a task needs DataForSEO, check whether it requires live search engine data or third-party SEO metrics. If yes, use this skill.

## Prerequisites

Before making any calls, confirm the MCP server is running and credentials are set. If `list dataforseo tools` returns nothing, read [references/setup.md](references/setup.md) and guide the user through credential setup.

## Module index

Nine modules. Read **only** the specific `tools-<module>.md` file you need for the task — do not preload them all.

| Module | Summary | Reference |
|---|---|---|
| **SERP** | Live Google/YouTube search results, SERP features | [tools-serp.md](references/tools-serp.md) |
| **Keywords Data** | Google Ads volume/CPC, Google Trends, DataForSEO Trends | [tools-keywords-data.md](references/tools-keywords-data.md) |
| **DataForSEO Labs** | Ranked keywords, competitors, keyword ideas, historical SERP, traffic estimates | [tools-dataforseo-labs.md](references/tools-dataforseo-labs.md) |
| **Backlinks** | Referring domains, anchor text, new/lost links, spam score, intersections | [tools-backlinks.md](references/tools-backlinks.md) |
| **OnPage** | Content parsing, instant pages, Lighthouse | [tools-onpage.md](references/tools-onpage.md) |
| **Domain Analytics** | WHOIS data, technology stack detection | [tools-domain-analytics.md](references/tools-domain-analytics.md) |
| **Content Analysis** | Brand/phrase mention search, citation trends, summaries | [tools-content-analysis.md](references/tools-content-analysis.md) |
| **Business Data** | Google Business / Trustpilot / TripAdvisor listings *(disabled by default)* | [tools-business-data.md](references/tools-business-data.md) |
| **AI Optimization** | LLM mentions, ChatGPT scraping, AI visibility metrics *(disabled by default)* | [tools-ai-optimization.md](references/tools-ai-optimization.md) |

The 7 modules enabled by default cover ~95% of SEO workflows. Business Data and AI Optimization are opt-in — tell the user to set `DATAFORSEO_ENABLED_MODULES` if they need them.

## Workflow guidance

Typical flow for a new SEO question:

1. **Discover** — start with SERP (`serp_organic_live_advanced`) or Keywords Data (`keywords_data_google_ads_search_volume`) to see the landscape.
2. **Compete** — use DataForSEO Labs (`google_domain_competitors`, `google_ranked_keywords`, `google_keyword_overview`) for ranked/competitive data.
3. **Authorize** — use Backlinks (`backlinks_summary`, `backlinks_referring_domains`) for link intelligence.
4. **Audit** — use OnPage (`content_parsing`, `lighthouse`) for page-level issues.
5. **Verify tech/owner** — use Domain Analytics (`whois_overview`, `domain_technologies`) if context about who owns/runs a site matters.

Match the tool to the job by reading the relevant module file, not by guessing. If multiple modules could work, prefer the cheapest one (see [references/cost-and-gotchas.md](references/cost-and-gotchas.md)).

## Cost discipline

DataForSEO calls are **metered**. Before any bulk or loop-based work, read [references/cost-and-gotchas.md](references/cost-and-gotchas.md). Key rules:

- Always set the smallest reasonable `limit`.
- Narrow `location_code` / `language_code` to what the user actually needs.
- Prefer `live` endpoints over `task_post` + `task_get` for interactive work.
- Warn the user before running anything that fans out (bulk backlinks, keyword lists >100).
- Backlinks and DataForSEO Labs are the most expensive modules.

## Recipes

See [references/examples.md](references/examples.md) for end-to-end workflows: keyword-gap analysis, backlink audit, SERP feature tracking, competitor tech stack, brand-mention monitoring, content-gap discovery, Lighthouse audits, and AI-visibility checks.
