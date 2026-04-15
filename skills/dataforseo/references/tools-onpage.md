# OnPage Module

Page-level audits: content parsing, instant analysis, Lighthouse scores. 3 tools.

**Module key:** `ONPAGE`
**Cost bracket:** $ — cheapest module. Lighthouse is slowest (10-30s per page).

## `content_parsing`
Parse a webpage for content analysis — extracts title, meta tags, headings, links, images, word count, text content.

Key params:
- `url` (required) — the page to parse
- `custom_js` — optional custom JavaScript to run on page
- `enable_javascript` — render JS before parsing (slower, more accurate for SPAs)

Returns: structured page content and metadata.

**Use for:** content audits, heading structure analysis, meta tag review, word-count checks, SPA content extraction.

## `instant_pages`
Fast on-page signals: status code, meta tags, internal/external link counts, H1/H2, basic SEO checks.

Key params:
- `url` (required)
- `enable_javascript` — boolean
- `custom_user_agent`

Returns: page-level SEO signals and HTTP metadata.

**Use for:** quick "is this page healthy" checks across many URLs. Cheaper and faster than Lighthouse.

## `lighthouse`
Full Google Lighthouse audit for a URL — performance, accessibility, best-practices, SEO, PWA scores.

Key params:
- `url` (required)
- `for_mobile` — boolean (mobile vs desktop)
- `categories` — array of which categories to run (`["performance", "seo", ...]`)

Returns: Lighthouse scores + metric breakdowns (LCP, CLS, TTI, etc.).

**Use for:** Core Web Vitals audits, performance regression checks, full SEO scorecards.

**Expect 10-30s response time per URL.** Not suitable for looping across many pages without warning.

## When to prefer which

| Goal | Tool |
|---|---|
| Extract text/headings/meta from a page | `content_parsing` |
| Quick SEO health check on a URL | `instant_pages` |
| Core Web Vitals / Lighthouse scores | `lighthouse` |
| Audit 50 pages fast | `instant_pages` (loop) |
| Audit 5 pages in depth | `lighthouse` (loop) |
| SPA content extraction (React/Vue) | `content_parsing` with `enable_javascript: true` |

## Cost tips

- `instant_pages` is 10x cheaper than `lighthouse` per call.
- JS rendering (`enable_javascript: true`) roughly doubles cost — only enable for SPAs.
- Lighthouse per-call is slow — warn the user before running it across more than a handful of URLs.
- The full OnPage API (crawl-based auditing with `task_post_*`) is **not** exposed via this MCP — for full-site crawls, call the HTTP API directly.
