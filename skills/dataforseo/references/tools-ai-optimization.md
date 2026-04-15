# AI Optimization Module

LLM mention tracking, ChatGPT scraping, AI visibility metrics. 14 tools.

**Module key:** `AI_OPTIMIZATION` (**disabled by default** — set `DATAFORSEO_ENABLED_MODULES` to enable)
**Cost bracket:** $$ — fans out over model × keyword.

## Keyword data (AI-specific)

### `ai_optimization_keyword_data_search_volume`
Search volume for keywords in AI-optimization context (how often they appear in AI-generated content / LLM queries).

Key params: `keywords` (array), `location_code`, `language_code`

### `ai_optimization_keyword_data_locations_and_languages`
Supported locations and languages for the AI Optimization module. Zero params. Reference.

## LLM responses

### `ai_optimization_llm_models`
List of LLM models DataForSEO tracks (GPT-4, Claude, Gemini, etc.).

Zero params. Call once to see what's available.

### `ai_optimization_llm_response`
Raw LLM response data for a given prompt + model combination.

Key params:
- `prompt` (required)
- `model` (required) — from `ai_optimization_llm_models`
- `location_code`, `language_code`

Use for: comparing how different LLMs answer the same question, auditing LLM-generated SERP results.

## LLM mentions (the core AI-visibility workflow)

### `ai_optimization_llm_mentions_search`
Search for mentions of a brand/domain in LLM training data or LLM responses.

Key params:
- `keyword` (required) — brand/domain/entity
- `llm_model` — filter by model
- `limit`, `filters`, `order_by`

Returns: individual LLM outputs that mention the target.

### `ai_optimization_llm_mentions_aggregated_metrics`
Aggregated mention metrics for a target across LLMs: share of voice, mention count, sentiment.

Key params: `keyword`, `llm_model`, `filters`

**The core "how visible is my brand in AI" call.**

### `ai_optimization_llm_mentions_cross_aggregated_metrics`
Cross-LLM comparison — mention metrics broken down by model.

Key params: `keyword`, `filters`

Use for: "which LLM mentions us most" analysis.

### `ai_optimization_llm_mentions_top_domains`
Top domains mentioned by LLMs for a given keyword (competitor AI-visibility).

Key params: `keyword`, `llm_model`, `limit`

### `ai_optimization_llm_mentions_top_pages`
Top specific pages cited by LLMs for a keyword.

Key params: `keyword`, `llm_model`, `limit`

### `ai_optimization_llm_mentions_locations_and_languages`
Supported locations/languages for LLM mention queries. Reference.

### `ai_optimization_llm_mentions_filters`
Available filter fields. Zero params. Reference.

## ChatGPT-specific

### `ai_optimization_chatgpt_scraper`
Scrape ChatGPT responses for a specific prompt.

Key params:
- `prompt` (required)
- `location_code` — where to "query from"
- Optional model version params

**Per query, per model — expensive at scale.**

### `ai_optimization_chatgpt_locations`
Supported locations for ChatGPT queries. Zero params. Reference.

## When to prefer which

| Goal | Tool |
|---|---|
| "Is my brand mentioned in AI responses?" | `ai_optimization_llm_mentions_aggregated_metrics` |
| Compare across LLMs | `ai_optimization_llm_mentions_cross_aggregated_metrics` |
| Who are my AI-visibility competitors? | `ai_optimization_llm_mentions_top_domains` |
| Which of my pages get cited by LLMs? | `ai_optimization_llm_mentions_top_pages` |
| Test a specific ChatGPT prompt | `ai_optimization_chatgpt_scraper` |
| Compare how LLMs answer a question | `ai_optimization_llm_response` across models |

## Cost tips

- `aggregated_metrics` is 10x cheaper than looping `llm_mentions_search` to count manually.
- LLM mention endpoints fan out across all tracked models by default — **always set `llm_model`** to narrow.
- `chatgpt_scraper` is the most expensive — use sparingly and cache results.
- Module is **off by default** because 14 tools + 70 from other modules flirts with Claude's tool limit. Enable only when the user's task is AI-visibility focused.
