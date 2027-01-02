# Lost URL Redirect Audit — fluyeporlaweb.com

**Captured:** 2027-01-01.
**HTTP:** `curl` of the named URL the same day. First request without following redirects. Raw headers, not a summarising reader.
**GSC:** this session could not re-pull Search Console (`auth_state: unavailable`). Two impression figures are in play, and they are not the same input.

## Freshness check — read first

The skill stops when GSC freshness is `stale`, `expired` or `unknown`. This run does that for the current window, then records the live HTTP finding, which is `observed` and does not need a GSC date.

| Input | Newest date inside the data | Class | What this run may do with it |
|---|---|---|---|
| Typed figures in the 2027-01-01 request: `/apify/actors/domain-authority-checker/`, query «api de autoridad de dominio», 13 impressions, position 12.7 | none stated | **unknown** | Label as a guess. Do not treat as a current 28-day export |
| Previous worked dump, newest date 2026-12-22: same query, 7 impressions, position 13.6, landing URL recorded as `/apify/` after redirect | 2026-12-22 | **stale** on 2027-01-01 (age 10d, L=3, 2L=6) | Historical context only. Not a current GSC finding |
| Live HTTP of the actor URL and of `/apify/` | 2027-01-01 | **observed** | Full HTTP finding |

A complete pages export for the last 28 days was not attached. Page-row counts for the site are **not scored**. The rest of this file is the HTTP half of the skill, applied to the URL the request named, plus the dated dump as history.

## Live HTTP — 2027-01-01

First request, redirects not followed:

```
HTTP/2 301
location: /apify/
```

Followed:

```
code=200 final=https://fluyeporlaweb.com/apify/ bytes=40900 hops=1
```

`/apify/` itself returns `200`. Live `<title>`: `Apify en español: qué es, Actors y casos de uso reales`. Canonical: `https://fluyeporlaweb.com/apify/`. `[HTTP · observed 2027-01-01]`

Token check on the destination HTML: `autoridad de dominio`, `domain authority`, `domain-authority` and `moz` are absent. The last slug `domain-authority-checker` is not named. `[HTTP · observed 2027-01-01]`

The actor URL is absent from `sitemap-0.xml` the same day (185 URLs). Three sibling actor URLs remain in the sitemap and return `200` with no redirect: `/apify/actors/google-maps-scraper/`, `/apify/actors/instagram-scraper/`, `/apify/actors/youtube-transcript/`. Sitemap presence is context, not a GSC finding.

Class: **`redirect-hub`**. The final path `/apify/` is a parent/section home of `/apify/actors/domain-authority-checker/`, and the destination does not name the actor. Hub classification is the skill's judgement test, labelled as such.

## Recommendation

| URL | Impr | First status | Final URL | Class | Action | Reason |
|---|---:|---|---|---|---|---|
| `/apify/actors/domain-authority-checker/` | guess: 13 typed; dump 7 as of 2026-12-22 (stale) | 301 → `/apify/` | `/apify/` | redirect-hub | restaurar | Live 301 lands on the Apify hub, whose title does not name the actor and whose HTML lacks `autoridad de dominio`. No equivalent actor URL was found. Restore the specific page, or publish one and then 301 to that URL — not to `/apify/` |

`301 específico` is available only after a specific replacement URL exists and has been fetched. `/apify/` is not that replacement.

`dejarla así` would keep sending a specific actor URL to a hub that does not answer the query the dumps associated with it. Google's site-move note is the reason: an irrelevant destination can be treated as a soft 404.

## What this run cannot say

- The typed 13 impressions and position 12.7 have no window and no newest date. They are guesses.
- The 2026-12-22 dump is stale on 2027-01-01. It shows the same redirect was already visible on 2026-12-25; it does not date today's impressions.
- Without a pages export, this run cannot list other URLs that earned impressions and now redirect or 404.
- Average position is not a rank tracker.
- No traffic forecast. Restoring a URL is not a ranking prediction.
