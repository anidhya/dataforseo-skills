# Cost and Gotchas

**Read this before running bulk work.** DataForSEO is pay-per-call and some endpoints fan out aggressively.

## Core pricing model

- Every API call is metered in DataForSEO credits.
- Cost scales with the number of results returned, not just the number of calls.
- Bulk endpoints (anything with `bulk_` in the name) multiply cost by the number of items in the request.
- Check live pricing at <https://dataforseo.com/pricing>.

## Module cost brackets (rough, order of magnitude)

| Module | Cost bracket | Notes |
|---|---|---|
| Backlinks | **$$$** | Most expensive. `backlinks_*` with large limits burns credits fast. |
| DataForSEO Labs | **$$$** | Historical + bulk endpoints are pricey. Individual `google_keyword_overview` is cheap. |
| SERP | **$$** | Per-query cost; `live_advanced` is pricier than `regular`. |
| Keywords Data | **$$** | `google_ads_search_volume` priced per keyword. |
| AI Optimization | **$$** | LLM mention endpoints fan out over model × keyword. |
| OnPage | **$** | `lighthouse` is single-page; `content_parsing` is cheap. |
| Domain Analytics | **$** | WHOIS is cheap. |
| Content Analysis | **$** | Bounded to the query. |
| Business Data | **$** | Single listing lookups. |

## Universal rules

1. **Set the smallest useful `limit`.** Default 100 is often too big. Start at 10, bump up only when needed.
2. **Narrow location and language.** `location_code: 2840` (US) + `language_code: "en"` beats global scans.
3. **Prefer `live` over `task_post` + `task_get`.** `live` endpoints return synchronously and are simpler. Use `task_post` only for batches >100 or jobs where async is actually useful.
4. **Confirm before looping.** Any `for keyword in [...]: call()` pattern needs explicit user approval.
5. **Use `bulk_` endpoints for batches.** If you need data for 20 domains, `backlinks_bulk_backlinks` is cheaper than 20 individual calls.
6. **Cache in memory.** If you just fetched `backlinks_summary` for `example.com`, reuse that response — don't re-call for the same domain in the same session.

## The filter flags

### `DATAFORSEO_SIMPLE_FILTER=true` (default)

- Flattens nested filter structures so Claude/ChatGPT tool calling works reliably.
- **Side effect:** some response fields are stripped or renamed.
- Leave on unless you observe missing data.

### `DATAFORSEO_FULL_RESPONSE=true`

- Returns raw unmodified DataForSEO API payloads.
- **Warning:** responses balloon — a single `serp_organic_live_advanced` call can be >50KB.
- Only enable when you need fields the simplified response drops (e.g., raw SERP feature metadata, extended backlink attributes).
- Turn it off again once you've extracted what you need.

## Endpoint-specific gotchas

### Backlinks

- `backlinks_backlinks` with no filter can return millions of rows for big domains. **Always** set `limit` (start at 50).
- `backlinks_bulk_*` endpoints charge per target — passing 100 domains = 100x base cost.
- `backlinks_new_lost_*` time-series calls are pricier than plain `backlinks_summary`.
- `filters` arrays accept DataForSEO filter syntax — get the allowed fields from `backlinks_filters`.

### DataForSEO Labs

- `google_ranked_keywords` with `limit: 1000` is a common mistake — that's 1000 keywords billed.
- `google_historical_*` endpoints multiply by the date range. Narrow `date_from`/`date_to`.
- `google_keyword_overview` is the cheapest way to get volume + difficulty + intent in one call — prefer it over calling three separate endpoints.

### SERP

- `serp_organic_live_advanced` returns up to 100 results per call. Use `depth` param to cap.
- YouTube endpoints (`serp_youtube_*`) are separate pricing from Google.
- `serp_organic_locations_list` is free metadata — call it once to pick the right `location_code`, then cache.

### Keywords Data

- `keywords_data_google_ads_search_volume` takes an array of keywords — batch up to 1000 per call.
- `keywords_data_google_trends_*` is cheap but slow (trend data is pre-aggregated).

### OnPage

- `lighthouse` takes 10-30 seconds per page — expect long response times.
- `instant_pages` is much faster if you only need basic on-page signals.

### AI Optimization

- `ai_optimization_chatgpt_scraper` is per-query per-model — multiply accordingly.
- `ai_optimization_llm_mentions_*` fan out over all tracked LLMs by default — filter explicitly.

## Transport gotchas

- **Port 3000 is hardcoded upstream** for HTTP transport. Clashes with Next.js, Rails, Express defaults. Use stdio instead.
- **stdio cold start** adds 2-4s on the first tool call each session (npx fetches the package). Subsequent calls in the same session are fast.
- **`task_get` polling over stdio** can hit MCP timeouts if the task takes >60s. Prefer `live` endpoints.

## Auth gotchas

- Credentials go on every request as Basic auth — never log the MCP server's request history.
- `.env` files must be gitignored; this plugin's `.gitignore` covers the common patterns.
- If you see `401`, you're probably using your **login password** instead of the **API password** from the dashboard.

## Module enablement gotchas

- The upstream server uses uppercase underscore module names: `SERP`, `KEYWORDS_DATA`, etc. Lowercase or hyphen variants silently fail.
- If `ENABLED_MODULES` is empty or unset upstream, **all** modules load — this plugin's `.mcp.json` sets an explicit default to avoid surprises.
- Disabling a module does not save money at call time — it just hides the tools from Claude.

## When to check with the user

Always pause and confirm before:

- Running any `bulk_*` endpoint.
- Calling `backlinks_*` with `limit > 100`.
- Running a loop across >10 keywords or >5 domains.
- Setting `DATAFORSEO_FULL_RESPONSE=true`.
- Calling historical endpoints spanning >6 months.
