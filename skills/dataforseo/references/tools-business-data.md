# Business Data Module

Business listings from Google Business, Trustpilot, TripAdvisor. 2 tools.

**Module key:** `BUSINESS_DATA` (**disabled by default** — set `DATAFORSEO_ENABLED_MODULES` to enable)
**Cost bracket:** $ — per-listing lookup.

## `business_listings_search`
Search business listings across aggregated sources (Google Business Profile, Trustpilot, TripAdvisor).

Key params:
- `categories` — business category filter (e.g., `["restaurants"]`)
- `description` — free-text search
- `title` — business name filter
- `location_coordinate` — lat/lng + radius
- `is_claimed` — boolean
- `limit`, `order_by`, `filters`

Returns: business listings with name, address, rating, review count, categories, phone, website.

**Use for:** local SEO research, competitor discovery in a geography, review monitoring, GMB audit targets.

## `business_listings_filters`
Available filter fields. Zero params. Reference.

## When to prefer which

| Goal | Tool |
|---|---|
| Find businesses in a category + location | `business_listings_search` with `categories` + `location_coordinate` |
| Check a specific business's listing | `business_listings_search` with `title` filter |
| Competitor discovery for a local business | `business_listings_search` with matching category + radius |
| Review/rating comparison across competitors | `business_listings_search` then sort by `rating` |

## Cost tips

- Tight `limit` — 20 is usually enough for local competitive analysis.
- `location_coordinate` with a small `radius` saves credits and gets more relevant results.
- Module is **off by default** to keep tool count down. Re-enable only when the user's task actually needs business listings.
