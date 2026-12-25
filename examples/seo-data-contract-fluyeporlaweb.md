# SEO Data Contract — fluyeporlaweb.com

**Captured:** 2026-12-25.
**Subject:** fluyeporlaweb.com
**Spend that day:** none. No DataForSEO call.

This session could not authenticate to GSC or Bing. The weekly dumps state `gsc: ok` and `bing: ok`. A pasted dump is a complete keyless input; `unavailable` does not floor the class.

## Evidence gate

| Dataset | Newest date inside the data | Class | Role |
|---|---|---|---|
| GSC Performance, 28d | 2026-12-22 | fresh (age 3d, L=3) | evidence |
| Bing Webmaster, 28d | 2026-12-22 (window end stated by the dump; daily rows not in the paste) | fresh if that date is the newest row; otherwise not scored | evidence |
| Sitemap `sitemap-0.xml` | lastmod max 2026-12-23 | observed | evidence |
| Page / robots / edge fetch | 2026-12-25 | observed | evidence |
| Labs volumes | not pulled | not scored | — |

GSC window 2026-11-25 → 2026-12-22: **17** clicks, **5,019** impressions, CTR **0.34%**, average position **17.7**, **614** queries, **148** pages `[GSC · 2026-12-22]`.

Bing: **2** clicks, **177** impressions `[Bing · 2026-12-22]`.

Sitemap observed 2026-12-25: **172** URLs. **162** carry `lastmod`. **10** do not: three `/apify/actors/…` URLs and `/webs/arteontools/`, `/webs/cobalt/`, `/webs/excalidraw/`, `/webs/generador-de-letras/`, `/webs/photopea/`, `/webs/squoosh/`, `/webs/swisstransfer/`. Oldest lastmod 2026-10-16, newest 2026-12-23.

## What changed since the 2026-10-20 example

- Sitemap grew from 89 URLs to 172. Ten URLs now lack `lastmod`; the October file recorded a lastmod on every URL.
- `/sitemap.xml` now 301s to `/sitemap-index.xml`. The October 404 is closed.
- `http://fluyeporlaweb.com/` now 301s to HTTPS. The October run left that check not scored because port 80 did not answer.

## Figures that stay labelled

The 197 / 76 striking-distance counts live in the weekly plan, not in a 614-row export attached to this session. They are the dump's counts, class fresh, not a recount.
