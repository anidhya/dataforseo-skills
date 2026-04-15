# Content Analysis Module

Brand / phrase mention tracking across the web. 3 tools.

**Module key:** `CONTENT_ANALYSIS`
**Cost bracket:** $ — cheap, bounded by query.

## `content_analysis_search`
Search for citations and brand mentions across DataForSEO's content index.

Key params:
- `keyword` (required) — the phrase or brand to search
- `keyword_fields` — which fields to search (`title`, `main_title`, `snippet`, etc.)
- `page_type` — filter by page type (news, blog, ecommerce, etc.)
- `positive_keywords` / `negative_keywords` — boolean refinement
- `limit`, `order_by`, `filters`

Returns: pages mentioning the phrase with URL, title, snippet, domain rank, date.

**Use for:** brand monitoring, citation discovery, PR tracking, finding unlinked mentions.

## `content_analysis_phrase_trends`
Track mention frequency of a phrase over time.

Key params:
- `keyword` (required)
- `date_from` / `date_to`
- `language_code`, `location_code`

Returns: time-series of mention counts.

**Use for:** brand mention trends, campaign impact measurement, viral topic tracking.

## `content_analysis_summary`
Aggregated summary of mentions: sentiment, total count, top domains, top categories.

Key params: `keyword`, `language_code`, `location_code`, `filters`

Returns: summary stats for the phrase — total mentions, sentiment split, top sources.

**The fastest "how is this brand talked about" call.** Start here before drilling into individual mentions.

## When to prefer which

| Goal | Tool |
|---|---|
| "How many people mention my brand?" | `content_analysis_summary` |
| Mention trend over time | `content_analysis_phrase_trends` |
| List of individual mentions | `content_analysis_search` |
| Find unlinked brand mentions for link-building | `content_analysis_search` + check backlinks per URL |
| PR campaign measurement | `content_analysis_phrase_trends` before/after window |

## Cost tips

- Start with `summary` before `search` — it's cheaper and tells you if deeper drill-down is warranted.
- Use `negative_keywords` to cut noise (e.g., exclude your own domain from brand-mention queries).
- Narrow `language_code` and `location_code` unless you genuinely need global data.
- `phrase_trends` with a wide date range is still cheap — trends are pre-aggregated.
