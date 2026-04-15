# DataForSEO Labs Module

Advanced SEO research — ranked keywords, competitors, keyword ideas, historical SERP, traffic estimates. **The most-used module for serious SEO work.** 22 tools.

**Module key:** `DATAFORSEO_LABS`
**Cost bracket:** $$$ — bulk and historical endpoints are pricey.

## Keyword research

### `google_keyword_overview`
One-shot metrics for a keyword: volume, CPC, competition, **keyword difficulty**, search intent, and SERP info.

Key params: `keywords` (array), `location_code`, `language_code`

**The single most cost-efficient keyword call.** Returns what would otherwise take 3–4 separate calls. Default to this for any "tell me about keyword X" question.

### `google_keywords_ideas`
Keyword research: ideas from a seed keyword.

Key params:
- `keywords` (required) — seed terms (array)
- `location_code`, `language_code`
- `limit` — default 100, tune to need
- `filters` — filter by volume, CPC, etc.

Returns: related keyword suggestions with metrics.

### `google_related_keywords`
Semantically related keywords from a seed — different from `keywords_ideas` in that these are SERP-proximate, not Google Ads suggestions.

Key params: `keyword` (single), `location_code`, `language_code`, `depth`

### `google_keywords_suggestions`
Google Autosuggest-style keyword suggestions.

Key params: `keyword`, `location_code`, `language_code`, `limit`

### `google_search_intent`
Analyze search intent (informational / navigational / commercial / transactional) for a list of keywords.

Key params: `keywords`, `language_code`

### `google_top_searches`
Top trending searches in a given market.

Key params: `location_code`, `language_code`, `limit`

## Ranked data (competitive intelligence)

### `google_ranked_keywords`
All keywords a **domain** currently ranks for in Google, with positions and volume.

Key params:
- `target` (required) — domain or URL
- `location_code`, `language_code`
- `limit` — **start small (50-100)**; 1000+ is expensive
- `filters` — filter by position range, volume, etc.

The core call for competitor research.

### `google_keywords_for_site`
Keywords a specific site ranks for — similar to `ranked_keywords` but returns more SERP context per result.

### `google_historical_keyword_data`
Historical volume/CPC/competition for a keyword over time.

Key params: `keywords`, `location_code`, `language_code`, `date_from`, `date_to`

**Expensive.** Cost scales with date range. Narrow aggressively.

### `google_historical_serp`
Historical SERP data for a keyword — who ranked where on a given date.

Key params: `keyword`, `location_code`, `language_code`, `date_from`, `date_to`

Use to track ranking changes over time without repeated `serp_organic_live_advanced` polling.

### `google_bulk_keyword_difficulty`
Keyword difficulty scores for a batch of keywords.

Key params: `keywords` (array), `location_code`, `language_code`

Prefer this over calling `keyword_overview` in a loop for difficulty-only lookups.

## Competitor analysis

### `google_domain_competitors`
Domains that compete with a target domain (share ranked keywords).

Key params: `target` (domain), `location_code`, `language_code`, `limit`, `filters`

Returns: competing domains with overlap metrics.

### `google_serp_competitors`
Competitors in SERP for specific keywords.

Key params: `keywords` (array), `location_code`, `language_code`, `limit`

Different from `domain_competitors` — this is keyword-specific.

### `google_domain_rank_overview`
Ranking metrics overview for a single domain: total keywords, traffic estimate, rank distribution.

Key params: `target`, `location_code`, `language_code`

The fastest "how strong is this domain" lookup.

### `google_historical_domain_rank_overview`
Historical version of `domain_rank_overview` across a time window.

### `google_subdomains`
List of subdomains ranking under a target root domain, with keyword counts.

Key params: `target`, `location_code`, `language_code`, `limit`

## Intersections

### `google_domain_intersections`
Keywords ranked for by multiple domains — useful for "what do all 3 competitors cover that we don't".

Key params: `targets` (array of domains), `location_code`, `language_code`, `filters`

### `google_page_intersections`
Keywords ranked for by multiple **pages** (more granular than domain).

Key params: `pages` (array of URLs), `location_code`, `language_code`

## Traffic

### `google_bulk_traffic_estimation`
Estimated organic traffic for a batch of domains.

Key params: `targets` (array), `location_code`, `language_code`

### `google_relevant_pages`
Pages on a domain that are most relevant for a keyword.

Key params: `target` (domain), `keyword`, `location_code`, `language_code`

## Meta

### `labs_filters`
Available filter fields for Labs endpoints. Zero params. Reference.

## When to prefer which

| Goal | Tool |
|---|---|
| Everything about one keyword | `google_keyword_overview` |
| What does domain X rank for? | `google_ranked_keywords` |
| Who competes with domain X? | `google_domain_competitors` |
| Keyword difficulty for a batch | `google_bulk_keyword_difficulty` |
| Keyword gap (what do they cover, we don't) | `google_domain_intersections` (include your own domain + competitors) |
| Historical ranking trend | `google_historical_serp` or `google_historical_domain_rank_overview` |
| Seed → keyword list | `google_keywords_ideas` or `google_related_keywords` |
| Traffic estimate | `google_bulk_traffic_estimation` |

## Cost tips

- **`keyword_overview` is king** — use it by default for single-keyword questions.
- `ranked_keywords` with `limit: 1000` is the most common cost mistake. Start at 50, bump if genuinely needed.
- `historical_*` endpoints multiply by date range — narrow `date_from`/`date_to`.
- Bulk endpoints (`bulk_*`) charge per item — passing 100 items = 100× base cost.
- Use `filters` aggressively to pre-narrow results server-side.
