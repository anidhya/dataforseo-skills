# Domain Analytics Module

Who owns a domain and what's running on it. 4 tools.

**Module key:** `DOMAIN_ANALYTICS`
**Cost bracket:** $ — cheap.

## WHOIS

### `whois_overview`
WHOIS registration data for a domain: registrar, registration/expiration dates, nameservers, owner (where available), status codes, backlinks/ranks.

Key params:
- `limit` — cap results
- `filters` — filter by registrar, TLD, registration date, etc.
- `order_by` — sort order

**Note:** This endpoint is **filter-based** — you query WHOIS records by attributes rather than looking up a single domain. To get WHOIS for one domain, pass a filter like `["domain", "=", "example.com"]`.

Returns: WHOIS records matching the filter with backlink metrics joined in.

**Use for:** domain age checks, registrar audits, expiration monitoring, bulk domain intelligence.

### `whois_filters`
Available filter fields for WHOIS queries. Zero params. Call once to see what's filterable.

## Technologies

### `domain_technologies`
Technology stack detected on a domain: CMS, frameworks, analytics, ads, hosting, payment, e-commerce.

Key params:
- `limit`
- `filters` — filter by technology, category, domain
- `order_by`

Also filter-based — to look up a single domain, pass a filter like `["domain", "=", "example.com"]`.

Returns: detected technologies grouped by category.

**Use for:** competitor tech stack analysis, lead generation (e.g., "find WordPress sites with Stripe"), technology adoption research.

### `domain_technologies_filters`
Available filter fields for technology queries. Zero params. Reference only.

## When to prefer which

| Goal | Tool |
|---|---|
| Who owns domain X? | `whois_overview` with domain filter |
| When does domain X expire? | `whois_overview` with domain filter |
| What CMS/tech does domain X use? | `domain_technologies` with domain filter |
| Find all sites using Shopify | `domain_technologies` with technology filter |
| Find domains registered in the last 30 days | `whois_overview` with date filter |

## Cost tips

- Both endpoints return rich data per match — set `limit` to what you actually need.
- Always call `whois_filters` / `domain_technologies_filters` first if unsure about filter syntax.
- For single-domain lookups, the equals-filter pattern is the only way — there's no dedicated "get one" endpoint.
- Use `order_by` to get the most useful rows first rather than fetching more and sorting client-side.
