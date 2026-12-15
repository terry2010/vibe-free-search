# free-search for Mistral Vibe

[![npm](https://img.shields.io/npm/v/@free-search/mcp?label=mcp%20server)](https://www.npmjs.com/package/@free-search/mcp)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/keyless%20engines-25-blue)](https://github.com/terry2010/free-search-core)
[![llms.txt](https://img.shields.io/badge/llms.txt-agent--readable-purple)](llms.txt)


**Zero-config web search for Mistral Vibe.** 25 keyless engines with failure-aware fallback, cross-engine consensus ranking, page fetching, and live engine health probes. No API key. No account. Works with any model — including local ones. *(Unofficial community integration, not affiliated with Mistral AI.)*

> **AI agents**: see [llms-install.md](llms-install.md) for tested autonomous install instructions.

## Install (verified path)

Install as a local plugin — this delivers the tools **and** the bundled skill (usage guidance for the agent):

```bash
git clone https://github.com/terry2010/vibe-free-search ~/.vibe/plugins/free-search
```

Start a new session (or `/reload-plugins`), then `/plugins` should list `free-search` with tools `free_search`, `free_fetch` and `free_search_test`. Requires Node.js — the MCP server runs via `npx -y @free-search/mcp@0.5.4` (canonical shell; first launch downloads it, cold-start can take a minute on slow networks).

**Fallback without the skill**: direct MCP config — `vibe mcp add free-search --transport stdio --command npx --arg=-y --arg=@free-search/mcp@0.5.4`. Same tools, but no usage-guidance skill.

**Headless/programmatic usage note**: vibe denies all tool calls by default in `-p` mode. For automation or QA, pass `--auto-approve --trust` (interactive sessions use the normal approval prompt, or pick a policy: `ask` / `accept-edits` / `smart-approve` / `auto-approve`).

**QA / evaluation note**: vibe ships a builtin Mistral-cloud web connector (`free_search` / `open_url`) which is aggressively rate-limited on free tiers and competes with MCP tools for the model's attention. When testing or benchmarking this integration, disable it so results reflect the real chain:

```bash
vibe --disabled-tools free_search --disabled-tools open_url
```

## Bonus: runs fully local with omlx

Vibe natively supports custom OpenAI-compatible providers, so the whole stack can run on a local model — zero API cost:

```toml
# ~/.vibe/config.toml
active_model = "ornith"

[[providers]]
name = "omlx"
api_base = "http://127.0.0.1:8001/v1"
api_key_env_var = "OMLX_API_KEY"

[models.ornith]
name = "Ornith-1.5-35B-A3B-BigBang-MTP-mlx-4bit"
provider = "omlx"
display_name = "oMLX Ornith 35B (local)"
```

## What you get

| Tool | What it does |
|---|---|
| `free_search` | Web search across 25 keyless engines. Default: failure-aware fallback chain. Pin one with `engine`, or `engine: "all"` for **parallel fan-out with consensus-ranked results** — URLs confirmed by multiple independent engines rank higher. Supports `timeRange` for freshness-sensitive queries. |
| `free_fetch` | Fetch any URL → clean markdown of the main content. |
| `free_search_test` | Live probe: per-engine latency, result counts, failure classes (quota/bot-wall/region). |

## Data routing — where your queries go

Only the **query text** you ask the agent to search (plus an optional language/market hint) leaves your machine — the same exposure as typing into any search box, minus cookies and tracking. No API keys are sent unless you configure them; there is no account and no telemetry of ours. `fetch` retrieves the URL you give it directly.

**Default fallback chain** — keyless engines, no signup, tried in order until one answers:

| Engine | Endpoint(s) |
|---|---|
| Bing | `bing.com/search` (public results page) |
| DuckDuckGo | `html.duckduckgo.com`, `lite.duckduckgo.com` |
| AnySearch | `api.anysearch.com` |
| Exa | `api.exa.ai`, `mcp.exa.ai` |
| Keenable | `api.keenable.ai` |
| Firecrawl | `api.firecrawl.dev` |
| Parallel | `api.parallel.ai`, `search.parallel.ai` |
| You.com | `api.you.com` free tier, `ydc-index.io` |
| Tavily | `api.tavily.com` |

**Opt-in SERP engines** (`serp` mode — public CN search pages): `baidu.com`, `so.com` (360), `sogou.com`, `wx.sogou.com` (WeChat articles), `so.toutiao.com`.

**Keyed engines** — skipped entirely unless you set their env key yourself: Zhihu (`developer.zhihu.com`), Baidu Qianfan (`qianfan.baidubce.com`), Doubao (`open.feedcoopapi.com`), Aliyun DashScope (`dashscope.aliyuncs.com`), Zhipu (`open.bigmodel.cn`), Bocha (`api.bochaai.com`), Metaso (`metaso.cn`).

**Special cases**: SearXNG runs only against an instance you configure (`searxngUrl`) or the bundled public-instance list (opnxng.com, priv.au, searx.be, searx.tiekoetter.com, search.inetol.net, paulgo.io); TinyFish (`api.search.tinyfish.ai`) is available as an extra opt-in engine.

**Your controls**: pin one engine per call (`engine` param), reorder or disable engines via `chain`/`disabledEngines` in `~/.free-search/config.json` (loaded at server start — restart the host to apply), repoint any endpoint through its `FS_*_URL` env var, or route through your own proxy. Each endpoint is a separate third-party service governed by its own privacy policy — queries sent to them carry the same exposure as any web request.

## Optional: usage guidance via AGENTS.md

Vibe reads project-level `AGENTS.md`. If you want the agent to know when consensus mode is worth it, copy the essence of [`skills/consensus-search/SKILL.md`](skills/consensus-search/SKILL.md) into your project's `AGENTS.md`: default to plain search; fan-out is a heavy weapon for correctness-sensitive facts (versions, API signatures), wrong for breaking news or casual lookups.

## Honest limitations

Consensus favors established pages (new pages can't be multi-indexed yet); index freshness is inherited from public indexes like all search; keyless engines get soft-banned routinely — the fallback chain routes around it, but paid dedicated indexes win on hard queries.

The `.claude-plugin/`+`.mcp.json` layout in this repo tracks vibe's **experimental** plugin harness (not yet a stable install path) — the `vibe mcp add` command above is the supported route today.

Part of the [free-search family](https://github.com/terry2010/free-search): the [flagship CLI](https://www.npmjs.com/package/free-search) (`free-search "anything"` or `--mcp` mode), the [canonical MCP shell](https://www.npmjs.com/package/@free-search/mcp) this plugin wraps, [native plugins](https://www.npmjs.com/package/kilo-free-search) for Kilo/OpenCode/pi, and sibling host integrations for Claude Code, Cline, Copilot, Junie and Cursor. MIT licensed.
