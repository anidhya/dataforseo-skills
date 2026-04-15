# Backlinks Module

Link intelligence — referring domains, anchor text, new/lost links, spam scores, intersections. **The most expensive module.** 20 tools.

**Module key:** `BACKLINKS`
**Cost bracket:** $$$ — bulk and time-series endpoints can burn credits fast.

**Read [cost-and-gotchas.md](cost-and-gotchas.md) before calling these endpoints.**

## Overview calls (start here)

### `backlinks_summary`
High-level backlink summary for a domain/subdomain/webpage: total backlinks, referring domains, rank, spam score, anchor distribution.

Key params:
- `target` (required) — domain, subdomain, or URL
- `internal_list_limit` — cap returned nested lists
- `include_subdomains` — boolean

**The cheapest way to assess link profile strength.** Always start with this before drilling deeper.

### `backlinks_backlinks`
Raw backlink list for a target.

Key params:
- `target` (required)
- `limit` — **always set this** (default 100 is expensive for big domains). Start at 20–50.
- `filters` — filter by dofollow, domain rank, anchor text, etc.
- `order_by` — sort order
- `mode` — `as_is` / `one_per_domain` / `one_per_anchor`

**Gotcha:** for huge domains, this can theoretically return millions of rows. Filters + limit are mandatory.

### `backlinks_referring_domains`
Unique domains linking to the target.

Key params: `target`, `limit`, `filters`, `order_by`, `mode`

Use when you care about breadth (how many distinct sites) rather than total links.

### `backlinks_referring_networks`
Network-level grouping of referring domains (IPs, subnets, owners).

Key params: `target`, `limit`, `filters`

Useful for spotting link-farm patterns.

## Anchor analysis

### `backlinks_anchor`
Anchor text distribution for backlinks to a target.

Key params: `target`, `limit`, `filters`

Returns: anchor text variants with counts. Useful for over-optimization audits.

## Time-series

### `backlinks_timeseries_summary`
Historical backlinks summary over time.

Key params: `target`, `date_from`, `date_to`, `group_range` (`day`/`week`/`month`/`year`)

### `backlinks_timeseries_new_lost_summary`
New vs lost backlinks aggregated by date.

Key params: `target`, `date_from`, `date_to`, `group_range`

### `backlinks_domain_pages`
Pages on a domain ranked by backlink count.

Key params: `target`, `limit`, `filters`

### `backlinks_domain_pages_summary`
Summary stats for the most-linked pages on a domain.

## Spam score

### `backlinks_bulk_spam_score`
Spam score for a batch of targets.

Key params: `targets` (array of domains/URLs)

Fast way to triage link quality across many domains.

## Bulk endpoints (expensive — cost scales with batch size)

All take `targets` as an array; cost is per target.

- **`backlinks_bulk_backlinks`** — backlink counts for multiple targets
- **`backlinks_bulk_new_lost_backlinks`** — new/lost counts per target
- **`backlinks_bulk_referring_domains`** — referring domain counts per target
- **`backlinks_bulk_new_lost_referring_domains`** — new/lost domain counts per target
- **`backlinks_bulk_ranks`** — domain rank per target
- **`backlinks_bulk_pages_summary`** — page-level summaries per target

**Rule:** if you have <5 targets, prefer individual calls. For 10+, bulk saves calls but not cost.

## Competitor analysis

### `backlinks_competitors`
Domains with similar backlink profiles (competitor link source discovery).

Key params: `target`, `limit`, `filters`

Use to find who else is linked by the same referring domains.

### `backlinks_domain_intersection`
Referring domains that link to multiple target domains.

Key params: `targets` (2-20 domains), `limit`, `filters`

Use for "which sites link to all 3 of our competitors but not us" analysis.

### `backlinks_page_intersection`
Referring pages that link to multiple target pages (page-level intersection).

Key params: `pages` (array of URLs), `limit`, `filters`

## Meta

### `backlinks_filters`
Available filter fields for backlinks endpoints. Zero params. Reference only — check this before constructing complex `filters` arrays.

## When to prefer which

| Goal | Tool |
|---|---|
| "How strong is this domain's link profile?" | `backlinks_summary` |
| List of all backlinks | `backlinks_backlinks` (set `limit`!) |
| List of unique referring sites | `backlinks_referring_domains` |
| Anchor text over-optimization audit | `backlinks_anchor` |
| New/lost links over the past month | `backlinks_timeseries_new_lost_summary` |
| Competitor link source discovery | `backlinks_competitors` + `backlinks_domain_intersection` |
| Spam triage for 20+ domains | `backlinks_bulk_spam_score` |
| Most-linked pages on a domain | `backlinks_domain_pages` |

## Cost tips

- **Always start with `backlinks_summary`.** It's the cheapest call and tells you whether drilling deeper is worth it.
- Set `limit` on every call that accepts it. Start at 20-50, bump only when needed.
- Use `filters` to narrow server-side (e.g., `dofollow: true`, `domain_rank > 30`).
- Bulk endpoints don't save money — they save calls. Cost scales linearly with array size.
- Time-series endpoints with `group_range: "day"` + long date windows are the most expensive variant. Prefer `"month"` for long ranges.
- Never loop `backlinks_backlinks` over competitors without warning the user first.
