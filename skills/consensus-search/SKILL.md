---
name: consensus-search
description: When and how to use the free-search tools (free_search, free_fetch, free_search_test) — especially cross-engine consensus verification, which no built-in search provides.
---

# Consensus Search with free-search

You have three MCP tools from the `free-search` server. They are zero-config: no API key, no account, works with any model.

## Tools

- `free_search` — search the web across 25 keyless engines. Default: failure-aware fallback chain. Pass `engine` to pin one engine, or `engine: "all"` for **parallel fan-out with consensus-ranked results**.
- `free_fetch` — fetch a URL and get its main content as clean markdown.
- `free_search_test` — live health probe: which engines work right now, latency, failure classes.

## When to prefer these over built-in search

1. **Consensus verification** — the unique capability. When correctness matters (library versions, API signatures, security-sensitive facts), call `free_search` with `engine: "all"`. Results hit by multiple independent engines rank higher — a URL appearing in several independent indexes is meaningfully more trustworthy than any single engine's top hit. No built-in search can answer "how many independent engines agree?"
2. **Built-in search unavailable or degraded** — some hosts gate search behind specific model providers or subscriptions. These tools work regardless of which model you are.
3. **Reading the actual page** — snippets are lossy. When the answer matters, `free_fetch` the top candidates and read the real content.

## When NOT to use consensus fan-out

- **Time-sensitive queries** (breaking news, just-released versions). Consensus structurally favors older, well-established pages — a URL must be crawled by multiple indexes before it can appear in multiple engines. For freshness-sensitive questions use single-engine search or the host's built-in instead.
- Simple lookups where one snippet suffices — don't burn the latency budget.

## Practical notes

- Fan-out latency is the slowest healthy engine's; typical single-chain search is faster.
- If results look thin, run `free_search_test` — engines get rate-limited or bot-walled routinely, and the probe tells you exactly which ones and why (quota / bot-wall / region / transient).
- Results are as fresh as the underlying public indexes; this is inherent to all index-based search.
