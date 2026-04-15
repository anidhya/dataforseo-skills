# dataforseo-skills

A Claude Code skill plugin that wraps the [DataForSEO MCP server](https://github.com/dataforseo/mcp-server-typescript) — exposing ~80 SEO tools across 9 modules (SERP, Keywords, Backlinks, DataForSEO Labs, OnPage, Domain Analytics, Content Analysis, Business Data, AI Optimization) to Claude with built-in guidance on cost, tool selection, and workflow.

## What's in the box

| Module | Tools | Default | Use for |
|---|---:|:---:|---|
| **SERP** | 7 | ✅ | Live Google / YouTube search results |
| **Keywords Data** | 7 | ✅ | Google Ads volume, Google Trends, DataForSEO Trends |
| **DataForSEO Labs** | 22 | ✅ | Ranked keywords, competitors, keyword ideas, historical SERP |
| **OnPage** | 3 | ✅ | Content parsing, Lighthouse, instant page analysis |
| **Backlinks** | 20 | ✅ | Referring domains, anchor text, new/lost, spam score |
| **Domain Analytics** | 4 | ✅ | WHOIS, tech stack detection |
| **Content Analysis** | 3 | ✅ | Brand/phrase mention tracking |
| **Business Data** | 2 | ⚪ | Google Business / Trustpilot / TripAdvisor |
| **AI Optimization** | 14 | ⚪ | LLM mentions, ChatGPT scraping, AI visibility |

Business Data and AI Optimization are disabled by default to stay well under Claude's tool-count ceiling. Opt in via `DATAFORSEO_ENABLED_MODULES`.

## Install

```bash
npx skills add anidhya/dataforseo-skills
```

Or clone manually:

```bash
git clone https://github.com/anidhya/dataforseo-skills ~/.claude/plugins/dataforseo-skills
```

## Credentials

1. Sign up at [dataforseo.com](https://dataforseo.com) and copy your **API Access** username + password from the dashboard (not your login password — the API password).
2. Export them in your shell rc (`~/.zshrc` / `~/.bashrc`):

   ```bash
   export DATAFORSEO_USERNAME="you@example.com"
   export DATAFORSEO_PASSWORD="your_api_password"
   ```

3. Re-source the file (`source ~/.zshrc`) or open a new terminal **before** launching Claude Code.

## Verify

In Claude Code:

```
list dataforseo tools
```

You should see ~70 tools prefixed with `serp_`, `keywords_data_`, `dataforseo_labs_`, `backlinks_`, `onpage_`, `whois_`, `domain_`, `content_analysis_`.

If the list is empty, see the troubleshooting section below.

## Module presets

Override `DATAFORSEO_ENABLED_MODULES` in your shell rc to change scope:

```bash
# Lean — SERP + keyword research only (~25 tools)
export DATAFORSEO_ENABLED_MODULES="SERP,KEYWORDS_DATA,DATAFORSEO_LABS,ONPAGE"

# Full research (default, ~70 tools)
export DATAFORSEO_ENABLED_MODULES="SERP,KEYWORDS_DATA,DATAFORSEO_LABS,ONPAGE,BACKLINKS,DOMAIN_ANALYTICS,CONTENT_ANALYSIS"

# Everything (~80+ tools — risks 128-tool ceiling with other MCPs)
export DATAFORSEO_ENABLED_MODULES="SERP,KEYWORDS_DATA,DATAFORSEO_LABS,ONPAGE,BACKLINKS,DOMAIN_ANALYTICS,CONTENT_ANALYSIS,BUSINESS_DATA,AI_OPTIMIZATION"
```

## ⚠️ Cost warning

DataForSEO is **pay-per-call**. Some endpoints (Backlinks bulk, Labs historical) can burn credits fast. The skill's `SKILL.md` instructs Claude to:

- Always set the smallest useful `limit`.
- Prefer `live` endpoints over `task_post` + `task_get`.
- Warn before running bulk or loop-based work.
- Read [cost-and-gotchas.md](skills/dataforseo/references/cost-and-gotchas.md) before expensive operations.

Still, **keep an eye on your credit balance** — check the [DataForSEO dashboard](https://app.dataforseo.com/) regularly.

## How it works

- The plugin ships a `.mcp.json` at its root that auto-registers the DataForSEO MCP server via `npx -y dataforseo-mcp-server` on stdio.
- Claude Code reads env vars (`DATAFORSEO_USERNAME`, `DATAFORSEO_PASSWORD`, etc.) from your shell and passes them into the MCP server process.
- The skill at `skills/dataforseo/SKILL.md` activates whenever the user asks about SEO, SERP, keywords, backlinks, or anything else in the trigger list, and guides Claude to the right tool via progressive-disclosure reference files.

### Manual MCP registration (fallback)

If auto-registration doesn't fire:

```bash
claude mcp add dataforseo -- npx -y dataforseo-mcp-server
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `list dataforseo tools` is empty | Env vars weren't exported before Claude launched — re-source rc and relaunch |
| `401 Unauthorized` | Using dashboard login password instead of the API password — regenerate in dashboard |
| `port 3000 already in use` | Only affects HTTP transport; this plugin uses stdio, so it shouldn't hit you |
| Responses missing fields | Set `DATAFORSEO_SIMPLE_FILTER=false` in your shell (but expect bigger responses) |
| `npx` cold start slow on first call | Normal — npx fetches the package on first use. Subsequent calls in the same session are fast. |
| Credits draining | Stop loops, re-read [cost-and-gotchas.md](skills/dataforseo/references/cost-and-gotchas.md), use `live` instead of `task_*` |

## Repository layout

```
dataforseo-skills/
├── .claude-plugin/plugin.json    Plugin metadata
├── .mcp.json                     MCP server auto-registration
├── README.md                     This file
├── LICENSE                       MIT
└── skills/dataforseo/
    ├── SKILL.md                  Lean index + module pointers
    └── references/
        ├── setup.md              Credential & env var setup
        ├── cost-and-gotchas.md   Cost discipline, pitfalls
        ├── examples.md           10 end-to-end recipes
        └── tools-*.md            One per-module tool catalog
```

## Related

- Upstream MCP server: [dataforseo/mcp-server-typescript](https://github.com/dataforseo/mcp-server-typescript)
- DataForSEO pricing: <https://dataforseo.com/pricing>
- DataForSEO API docs: <https://docs.dataforseo.com>
- Skills ecosystem: <https://skills.sh>

## License

MIT — see [LICENSE](LICENSE).

## Contributing

Issues and PRs welcome. If you notice an upstream tool change or want to adjust cost guidance, open a PR against `skills/dataforseo/references/`.
