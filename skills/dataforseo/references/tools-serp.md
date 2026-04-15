# SERP Module

Live search engine result scraping for Google and YouTube. 7 tools.

**Module key:** `SERP` (enable via `DATAFORSEO_ENABLED_MODULES`)
**Cost bracket:** $$ per-query. `live_advanced` is the premium variant.

## Google

### `serp_organic_live_advanced`
Get organic Google search results for a keyword in a target location/language.

Key params:
- `keyword` (required) — the search query
- `location_code` (required) — numeric location code (e.g., `2840` for US). Get the full list from `serp_organic_locations_list`.
- `language_code` (required) — e.g., `"en"`
- `depth` — how many results to return (default 100, cap to 20–30 for cheap runs)
- `device` — `"desktop"` or `"mobile"`
- `se_domain` — override the search engine domain (e.g., `"google.co.uk"`)

Returns: organic positions, titles, URLs, snippets, and any SERP features detected (featured snippet, people-also-ask, local pack, etc.).

**Prefer this over** scraping Google directly — it handles CAPTCHAs, localization, and rate limits.

### `serp_organic_locations_list`
Get the full list of supported Google locations with their `location_code` values.

Zero params. Cache the result — it changes rarely. Use it once to pick `location_code` for subsequent calls.

## YouTube

### `serp_youtube_organic_live_advanced`
Top ~20 blocks of YouTube search results for a keyword.

Key params:
- `keyword` (required)
- `location_code` (required) — YouTube-specific, fetch from `serp_youtube_locations_list`
- `language_code` (required)
- `depth` — number of result blocks

Returns: video titles, channel names, view counts, upload dates, thumbnails.

### `serp_youtube_locations_list`
Supported YouTube locations with `location_code` values. Zero params. Cache it.

### `serp_youtube_video_info_live_advanced`
Metadata for a specific YouTube video.

Key params:
- `video_id` (required) — the 11-char YouTube ID

Returns: title, description, tags, view/like counts, upload date, channel info.

### `serp_youtube_video_comments_live_advanced`
Comments on a specific YouTube video.

Key params:
- `video_id` (required)
- `depth` — how many comments to return

Use for sentiment analysis, community feedback scraping. Expensive for viral videos — cap `depth`.

### `serp_youtube_video_subtitles_live_advanced`
Subtitles/transcript for a YouTube video.

Key params:
- `video_id` (required)
- `language_code` — which subtitle track

Returns: timed subtitle segments. Useful for content summarization without processing the video.

## When to prefer which

| Goal | Tool |
|---|---|
| See who ranks for a keyword | `serp_organic_live_advanced` |
| Check SERP features (snippet, PAA, local pack) | `serp_organic_live_advanced` (features are inline) |
| Find top YouTube videos | `serp_youtube_organic_live_advanced` |
| Get a video's transcript | `serp_youtube_video_subtitles_live_advanced` |
| Mine comments for sentiment | `serp_youtube_video_comments_live_advanced` |
| Get video metadata only | `serp_youtube_video_info_live_advanced` |

## Cost tips

- Set `depth: 20` for most research tasks — 100 is wasteful.
- `live_advanced` is the most expensive SERP variant; there's no `live_basic` in the MCP (upstream server exposes advanced only).
- Cache `locations_list` responses — they're metadata and don't change.
- For repeat keyword tracking over time, prefer Labs `google_historical_serp` over repeated SERP calls.
