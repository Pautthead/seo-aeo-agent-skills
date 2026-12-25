# Bot Access Audit — fluyeporlaweb.com

**Date:** 2026-12-25.
**Method:** keyless (`curl`).
**Vantage:** single. Cloudflare colo IAD, `warp=off`, IP 3.41.220.87. One network is not a global verdict.

## Verdict

**OPEN — 100/100.**

Rule 11 does not fire. `robots.txt` now names `Claude-SearchBot` and `Claude-User` with `Allow: /`, beside `ClaudeBot`.

## What was checked

- `robots.txt` returned 200. `User-agent: *` / `Allow: /`.
- Named allows: GPTBot, OAI-SearchBot, ClaudeBot, Claude-SearchBot, Claude-User, PerplexityBot, Google-Extended, Applebot-Extended, Bingbot. `Sitemap: https://fluyeporlaweb.com/sitemap-index.xml`.
- Edge: 16 user-agents × 5 pages (`/`, `/comparativas/serp-api/`, `/herramientas/grok-bot/`, `/herramientas/hermes-agent/`, `/webs/squoosh/`), all 200, `text/html`. No `cf-mitigated`.
- Inner pages: identical bytes across those user-agents. Homepage: 16 distinct hashes, same length (36,643 bytes). Each homepage body contains one Cloudflare `__cf_email__` / `data-cfemail` token. That rotation is not a bot block.
- `sitemap-index.xml` and `sitemap-0.xml` returned 200. **172** URLs. 10 lack `lastmod`.
- `/sitemap.xml` returned **301** to `/sitemap-index.xml`.
- `http://` → `https://` returned **301**.
- `llms.txt` returned 200. It is not scored as a citation lever.
- No server logs in the session.

## Warnings that stay

- Single vantage.
- No origin logs.
- Ten sitemap URLs without `lastmod`. Advisory, not a robots fail.

## Versus 2026-10-20

That run printed 100, then 95 under rule 11, because `Claude-SearchBot` had no group. The group is present now. The sitemap had 89 URLs then and 172 now.
