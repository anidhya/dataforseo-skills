# Setup

How to get DataForSEO running for this skill.

## 1. Create a DataForSEO account

1. Sign up at [dataforseo.com](https://dataforseo.com).
2. In the dashboard, copy your **API Access** credentials — these are a username (usually an email) and a password (API key). They are **not** your login password.
3. New accounts get sandbox credits — good for testing without burning real credits.

## 2. Export credentials

Add to your shell rc (`~/.zshrc`, `~/.bashrc`, etc.):

```bash
export DATAFORSEO_USERNAME="you@example.com"
export DATAFORSEO_PASSWORD="your_api_password"
```

Re-source (`source ~/.zshrc`) or open a new terminal **before** launching Claude Code — the MCP server reads env vars at startup.

**Never commit these to git.** The plugin's `.gitignore` already excludes `.env`, but if you put credentials in a shell file, keep it out of version control.

## 3. Verify the MCP server is registered

The plugin ships a `.mcp.json` at its root, so `npx skills add anidhya/dataforseo-skills` auto-registers the server. Verify in Claude Code:

```
list dataforseo tools
```

You should see tools prefixed with `serp_`, `keywords_data_`, `dataforseo_labs_`, `backlinks_`, `onpage_`, `whois_`, `domain_`, and `content_analysis_`.

### Manual registration (fallback)

If auto-registration doesn't fire (older Claude Code, custom plugin location), register manually:

```bash
claude mcp add dataforseo -- npx -y dataforseo-mcp-server
```

## 4. Environment variables reference

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `DATAFORSEO_USERNAME` | Yes | — | API username (from dashboard) |
| `DATAFORSEO_PASSWORD` | Yes | — | API password (from dashboard) |
| `DATAFORSEO_ENABLED_MODULES` | No | `SERP,KEYWORDS_DATA,DATAFORSEO_LABS,ONPAGE,BACKLINKS,DOMAIN_ANALYTICS,CONTENT_ANALYSIS` | Comma-separated list of modules to register |
| `DATAFORSEO_SIMPLE_FILTER` | No | `true` | Use simplified filter schemas (needed for Claude / ChatGPT) |
| `DATAFORSEO_FULL_RESPONSE` | No | `false` | Return raw unmodified API responses (big, expensive to read) |
| `ENABLED_PROMPTS` | No | — | Restrict available prompt names — rarely needed |

### Module name values

Use any comma-separated subset:

```
SERP, KEYWORDS_DATA, DATAFORSEO_LABS, ONPAGE, BACKLINKS, DOMAIN_ANALYTICS, CONTENT_ANALYSIS, BUSINESS_DATA, AI_OPTIMIZATION
```

## 5. Presets

Override `DATAFORSEO_ENABLED_MODULES` in your shell rc to change scope:

```bash
# Lean — SERP + keyword research only (~25 tools)
export DATAFORSEO_ENABLED_MODULES="SERP,KEYWORDS_DATA,DATAFORSEO_LABS,ONPAGE"

# Full research (default, ~70 tools)
export DATAFORSEO_ENABLED_MODULES="SERP,KEYWORDS_DATA,DATAFORSEO_LABS,ONPAGE,BACKLINKS,DOMAIN_ANALYTICS,CONTENT_ANALYSIS"

# Everything (~80+ tools — risks Claude's 128-tool ceiling)
export DATAFORSEO_ENABLED_MODULES="SERP,KEYWORDS_DATA,DATAFORSEO_LABS,ONPAGE,BACKLINKS,DOMAIN_ANALYTICS,CONTENT_ANALYSIS,BUSINESS_DATA,AI_OPTIMIZATION"
```

## 6. Transport alternatives (advanced)

Default stdio is best for local Claude Code. Other transports exist:

- **HTTP** — `npm run http` on port **3000** (hardcoded upstream). Collides with dev servers. Avoid unless needed.
- **SSE** — `npm run sse` for streaming HTTP.
- **Cloudflare Workers** — deploy via upstream `npm run worker:deploy`; registers as `type: http` in Claude config.

See upstream README: <https://github.com/dataforseo/mcp-server-typescript>.

## 7. Troubleshooting

| Symptom | Fix |
|---|---|
| `list dataforseo tools` is empty | Env vars not exported before Claude launched — re-source rc and relaunch |
| `401 Unauthorized` | Using login password instead of API password — regenerate in dashboard |
| `port 3000 already in use` | Stop the conflicting server or switch to stdio |
| Responses missing fields | `DATAFORSEO_SIMPLE_FILTER=true` strips nesting — set to `false` if you need full structure |
| `npx` cold start takes 4s | Normal first-call behavior; subsequent calls in the same session are fast |
| Credits draining fast | Stop any loops, re-read [cost-and-gotchas.md](cost-and-gotchas.md), use `live` instead of `task_*` |
