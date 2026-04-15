# Keywords Data Module

Search volume, CPC, trends — sourced from Google Ads, Google Trends, and DataForSEO's own trends dataset. 7 tools.

**Module key:** `KEYWORDS_DATA`
**Cost bracket:** $$ — priced per keyword for volume endpoints.

## Google Ads

### `keywords_data_google_ads_search_volume`
Monthly search volume, competition, and CPC for a list of keywords — sourced from Google Ads.

Key params:
- `keywords` (required) — array of keyword strings (batch up to 1000)
- `location_code` (required) — numeric; fetch list from `keywords_data_google_ads_locations`
- `language_code` (required)
- `date_from` / `date_to` — optional historical window
- `search_partners` — include search partner network data

Returns: per keyword, `search_volume`, `cpc`, `competition`, `competition_index`, monthly trends.

**Batch aggressively.** One call with 500 keywords is 500× cheaper than 500 calls.

### `keywords_data_google_ads_locations`
List of supported locations for Google Ads queries with `location_code` values. Zero params. Cache once.

## DataForSEO Trends (proprietary dataset)

### `keywords_data_dataforseo_trends_explore`
DataForSEO's proprietary trend data for a keyword over time — an alternative to Google Trends with broader coverage.

Key params:
- `keywords` (required) — array
- `location_code` — optional
- `date_from` / `date_to`

Returns: trend index over the requested window. Useful when Google Trends data is too sparse.

### `keywords_data_dataforseo_trends_demography`
Demographic breakdown (age, gender) for a keyword's search interest.

Key params: `keywords`, `location_code`, `date_from`, `date_to`

### `keywords_data_dataforseo_trends_subregion_interests`
Subregional interest breakdown (states/provinces) for a keyword.

Key params: `keywords`, `location_code`, `date_from`, `date_to`

Use for geo-targeting research — e.g., "which US states search most for 'electric bike'".

## Google Trends

### `keywords_data_google_trends_explore`
Google Trends interest-over-time for one or more keywords.

Key params:
- `keywords` (required) — array (max 5 per call, per Google Trends limits)
- `location_code`
- `date_from` / `date_to`
- `type` — `"web"`, `"news"`, `"youtube"`, `"images"`, `"froogle"`

Returns: relative interest scores, related queries, related topics, rising queries.

### `keywords_data_google_trends_categories`
List of Google Trends categories for filtering. Zero params. Reference only.

## When to prefer which

| Goal | Tool |
|---|---|
| Search volume + CPC + competition | `keywords_data_google_ads_search_volume` |
| Historical interest trends (Google data) | `keywords_data_google_trends_explore` |
| Historical trends with deeper backfill | `keywords_data_dataforseo_trends_explore` |
| Age/gender split of a keyword's audience | `keywords_data_dataforseo_trends_demography` |
| State-level geo targeting | `keywords_data_dataforseo_trends_subregion_interests` |

## Cost tips

- Batch Google Ads keywords in groups of 500–1000 per call.
- Google Trends is capped at 5 keywords per query — no way around it.
- Trends endpoints are cheap but slow — pre-aggregated data served from cache.
- Prefer `keyword_overview` from Labs if you want volume + difficulty + intent together.
