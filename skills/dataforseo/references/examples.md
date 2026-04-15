# Example Recipes

End-to-end workflows that exercise the modules. Each recipe lists the exact tools to call, in order, with cheap defaults.

## 1. Keyword-gap analysis (me vs competitors)

**Goal:** find keywords competitors rank for that we don't.

1. `google_domain_competitors` with `target: "ourdomain.com"`, `limit: 10` → get top 10 competitors.
2. `google_domain_intersections` with `targets: ["competitor1.com", "competitor2.com", "competitor3.com"]`, `limit: 50`, filter to exclude `ourdomain.com` from the intersection.
3. For promising gaps, `google_keyword_overview` on the top 10 keywords to get volume/difficulty/intent.
4. Output: ranked list of keyword opportunities with metrics.

**Cost:** ~5 calls, most data in one intersection call. Cheap.

## 2. Backlink audit for a domain

**Goal:** assess the link profile and surface risks.

1. `backlinks_summary` with `target: "example.com"` → overview, spam score, anchor distribution.
2. If spam score > 30 or anchor distribution looks skewed: `backlinks_anchor` with `limit: 50` → confirm over-optimization.
3. `backlinks_referring_domains` with `limit: 30`, `order_by: ["rank,desc"]` → top referring sites.
4. `backlinks_timeseries_new_lost_summary` with last 90 days, `group_range: "week"` → detect link-velocity anomalies.
5. Output: summary card + flags for risks.

**Cost:** 3-4 calls. Keep limits tight.

## 3. SERP feature tracking for a keyword

**Goal:** see what SERP features dominate for a target keyword.

1. `serp_organic_locations_list` once (cached) → pick `location_code`.
2. `serp_organic_live_advanced` with `keyword: "your keyword"`, `location_code: 2840`, `language_code: "en"`, `depth: 20`.
3. Parse returned `item_types` — note any `featured_snippet`, `people_also_ask`, `local_pack`, `knowledge_graph`, `video`, `images`.
4. `google_keyword_overview` for volume and difficulty on the same keyword.
5. Output: SERP composition table + feature opportunities.

**Cost:** 1 SERP call + 1 overview call. Cheap.

## 4. Competitor tech stack

**Goal:** know what a competitor is running (CMS, analytics, ads, payment).

1. `domain_technologies_filters` once → see filter syntax.
2. `domain_technologies` with filter `["domain", "=", "competitor.com"]`, `limit: 100`.
3. Group results by category.
4. Optional: `whois_overview` with the same filter to add ownership/registration context.

**Cost:** 1-2 calls. Very cheap.

## 5. Brand-mention monitoring

**Goal:** track how often a brand is discussed and where.

1. `content_analysis_summary` with `keyword: "yourbrand"`, narrowed `language_code` → overview + sentiment split.
2. `content_analysis_phrase_trends` with `date_from: "2026-01-01"`, `date_to: "2026-04-15"` → volume trend.
3. `content_analysis_search` with `negative_keywords: ["yourbrand.com"]`, `limit: 30` → individual unlinked mentions for outreach.
4. Output: trend chart + outreach list.

**Cost:** 3 calls. Cheap.

## 6. Content-gap discovery (which pages should we write?)

**Goal:** find keywords where competitors have content but we don't.

1. `google_ranked_keywords` for each competitor with `limit: 100`, filtered to position 1-10.
2. `google_ranked_keywords` for ourdomain with same filter.
3. Diff the two sets in memory — keywords in competitor set but not ours.
4. `google_keyword_overview` on top 20 gap keywords to filter by volume + intent.
5. Group by intent (informational → blog post, commercial → product page).

**Cost:** 3-5 calls. Mind the `limit` on ranked_keywords.

## 7. Lighthouse audit for key pages

**Goal:** Core Web Vitals scorecard for the 5 most important pages.

1. User provides 5 URLs (or use `backlinks_domain_pages` to auto-pick top pages by backlink count).
2. For each URL: `lighthouse` with `for_mobile: true`, `categories: ["performance", "seo", "accessibility"]`.
3. Aggregate scores into a table.

**Cost:** 5 Lighthouse calls. Cheap per call but each takes 10-30s — confirm with user before starting.

## 8. AI-visibility check (requires `AI_OPTIMIZATION` module enabled)

**Goal:** see how often a brand shows up in LLM responses.

1. `ai_optimization_llm_models` once → pick relevant models.
2. `ai_optimization_llm_mentions_aggregated_metrics` with `keyword: "yourbrand"`, `llm_model: "gpt-4"` → share of voice.
3. `ai_optimization_llm_mentions_cross_aggregated_metrics` → compare across models.
4. `ai_optimization_llm_mentions_top_domains` → who beats us in AI visibility.
5. Output: AI-visibility scorecard.

**Cost:** 3-4 calls. Watch for fan-out if `llm_model` is unset.

## 9. Historical SERP movement

**Goal:** track how rankings changed over 6 months for a key term.

1. `google_historical_serp` with `keyword`, `location_code`, `date_from: "2025-10-15"`, `date_to: "2026-04-15"`.
2. Parse returned rankings by date.
3. Cross-reference with `backlinks_timeseries_summary` for the same domain to see if ranking changes correlate with link changes.

**Cost:** 2 historical calls — pricier than live, but still bounded by date range.

## 10. Keyword research sprint (blog editorial calendar)

**Goal:** generate a batch of 20 keyword ideas with metrics.

1. `google_keywords_ideas` with `keywords: ["seed1", "seed2"]`, `limit: 100` → pool of candidates.
2. Sort by volume / competition client-side.
3. `google_bulk_keyword_difficulty` on top 30 → difficulty scores.
4. `google_search_intent` on top 30 → intent classification.
5. Filter final list to high-volume + low-difficulty + commercial intent.

**Cost:** 3 calls, all bounded. Cheap.

---

## General principles for composing recipes

- **Start cheap.** Summary/overview calls first, drill down only if warranted.
- **Cache locations.** `*_locations_list` calls return metadata — fetch once per session, reuse.
- **Set limits.** Every call that accepts `limit` should have one.
- **Narrow location/language.** Don't default to global.
- **Prefer `live` over `task_*`.** Interactive work should be synchronous.
- **Confirm bulk work.** Any recipe that fans out across >5 targets needs user approval first.
