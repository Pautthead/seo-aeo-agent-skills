# GSC Striking-Distance Audit — fluyeporlaweb.com

**Captured:** 2026-12-25.
**Input:** pasted weekly dumps (`datos-semana`, generated 2026-12-25 08:40 Madrid; `oportunidades-10-30-2026-12-25.csv`). This session could not re-pull GSC (`auth_state: unavailable`). The dumps state `gsc: ok`.
**HTML:** `curl` of each candidate URL the same day. Raw bodies, not a summarising reader.

## Freshness check — read first

Source: GSC · pasted dump · captured 2026-12-25
Newest data: **2026-12-22** — age **3d** — class **fresh** (L=3)
Window: 2026-11-25 → 2026-12-22 (28 days)
Site totals in that window: 17 clicks · 5,019 impressions · CTR 0.34% · average position 17.7 · 614 queries · 148 pages `[GSC · 2026-12-22]`

The 28-day window, the 10–30 band, the ≥3 impression floor and the Alta/Media/Baja cuts are **judgement calls** of `gsc-striking-distance-audit`. They are not Google thresholds.

The dump reports **197** queries in positions 10–30, **76** of them with ≥3 impressions. This session did not receive the full 614-row export, so those two counts are the dump's, not a recount.

## Live HTML versus the weekly CSV

Every gap below was re-read from the live HTML on 2026-12-25. Three claims in the weekly CSV were already stale:

| CSV claim | Live HTML, 2026-12-25 |
|---|---|
| `/herramientas/hermes-agent/` lacks a link to `/agentes/hermes/` | Link present, anchor `Casos de uso con Hermes Agent`. `/agentes/hermes/` links back (`ficha de Hermes Agent`). Titles already differ: ficha vs `Casos de uso de Hermes Agent…` |
| `/herramientas/cursor/` lacks a link to `/agentes/cursor/` | Bidirectional links present. Row dropped |
| `/herramientas/dataforseo/` repeats the H2 `Alternativas a DataForSEO` four times | Four related headings, not four identical ones: `Alternativas a DataForSEO: tabla rápida`, `Alternativas por caso de uso`, `Alternativas a DataForSEO según lo que necesitas`, `Alternativas a DataForSEO`. `/comparativas/serp-api/` is already linked |

Canonical tags matched the fetched URLs on every candidate that returned 200. `/apify/actors/domain-authority-checker/` returned 200 after redirect to `/apify/`.

## Opportunities after grouping

12 rows. `cursor` dropped: the cannibalization gap the CSV named is closed, and the remaining note (`editor de código` in the first H2) is not a missing-coverage finding — the phrase is already in the HTML.

| Palabra clave | Pos | Impr | Clics | URL | Live gap | Prioridad |
|---|---:|---:|---:|---|---|---|
| serp api | 10.1 | 930 | 0 | `/comparativas/serp-api/` | `Scale SERP` absent. Title still `Comparativa SERP API: SerpApi, DataForSEO y Apify`. Prices dated `9 nov 2026`. A `Respuesta rápida` block is already present (48 words) | Alta |
| grok bot | 15.1 | 68 | 0 | `/herramientas/grok-bot/` | `SuperGrok` absent. Price heading still `12 nov 2026`. First paragraph is 51 words. Plans named are Premium / Super / Ultra of The X Subscription | Alta |
| hermes agent | 11.4 | 43 | 0 | `/herramientas/hermes-agent/` | `OpenRouter` absent. Bidirectional links already exist | Alta |
| squoosh | 27.8 | 26 | 0 | `/webs/squoosh/` | `WebP`, `AVIF`, `TinyPNG`, `MozJPEG`, `WASM` all absent | Alta |
| alternativas a dataforseo | 14.1 | 7 | 0 | `/herramientas/dataforseo/` | Four related alternative headings remain. SerpApi comparison already links out | Media |
| power automate tutorial español | 24.4 | 12 | 0 | `/casos/automatizar-procesos-con-power-automate/` | `implantación` absent | Media |
| copilot para programar | 27.0 | 11 | 0 | `/herramientas/github-copilot/` | `Consulta la web oficial` still shown. `Free` absent | Media |
| que es goose | 10.1 | 8 | 0 | `/herramientas/goose/` | `Block` absent from visible text | Media |
| api de autoridad de dominio | 13.6 | 7 | 0 | `/apify/` | Former actor URL redirects here. `autoridad de dominio` absent | Media |
| zapier premium apps | 30.0 | 5 | 0 | `/herramientas/zapier/` | `Salesforce` and `Shopify` absent | Media |
| swisstransfer | 24.1 | 19 | 0 | `/webs/swisstransfer/` | `Smash` absent. `WeTransfer` present | Baja |
| replit | 17.0 | 6 | 0 | `/herramientas/replit/` | `Consulta la web oficial`. `Starter`, `Core`, `deploy` absent | Baja |

Priority is the skill's judgement table applied to these impression counts and HTML gaps.

Alta 4 · Media 6 · Baja 2.

## CSV

The verified export is [`gsc-striking-distance-audit-fluyeporlaweb.csv`](gsc-striking-distance-audit-fluyeporlaweb.csv). Header matches the skill. One row per canonical opportunity.

## CTR top 10 — 2027-01-01

The 2026-12-25 run above stays as the striking-distance half. This section is the CTR mode, run on 2027-01-01.

This session could not re-pull GSC. The figures below were typed in the request that asked for this mode. No window and no newest date were attached. Class: **unknown**. The skill does not treat them as a current export. Live HTML was fetched the same day and is `observed`.

| URL | Impr | Pos | CTR | Filter if the typed figures were a dated export |
|---|---:|---:|---:|---|
| `/herramientas/zernio/` | 360 | 6.6 | 0.3% | would keep: position 1–10, ≥50 impressions, CTR < 1% |
| `/herramientas/gemini/` | 107 | 4.8 | 0 clicks | would keep: 0/107 = 0% CTR |

Cuts are the skill's judgement calls.

### Live title and meta — `[HTML · observed 2027-01-01]`

`/herramientas/zernio/` returned `200`. Title: `Zernio: qué es, precios y alternativa a su API de redes`. Meta: `Zernio es una API para programar y publicar en redes. 2 cuentas gratis, desde 6 $/mes por cuenta y alternativa Ayrshare o Postiz (16 oct 2026).` JSON-LD `dateModified`: `2026-12-22`. Visible copy still says the provider page was consulted on 16 October 2026.

`/herramientas/gemini/` returned `200`. Title: `Gemini: casos de uso con IA de Google y prompts listos`. Meta: `Gemini, modelo multimodal de Google para texto, audio y hojas de cálculo. Casos de uso en español con prompts listos, qué revisar antes de usarlo.` No date in the title or the meta. Visible facts: plan gratis `Sí`; precio desde `Consulta la web oficial`.

### Proposals

Proposals use only facts the live HTML contains. Google may rewrite the title link and the snippet. No CTR lift is forecast.

| URL | Title propuesto | Meta propuesta |
|---|---|---|
| `/herramientas/zernio/` | Zernio: API de redes, 2 cuentas gratis, desde 6 $/mes | Zernio programa y publica en redes. 2 cuentas gratis, desde 6 $/mes por cuenta. Alternativas Ayrshare o Postiz. Página actualizada 2026-12-22. |
| `/herramientas/gemini/` | Gemini: casos de uso, plan gratis, prompts listos | Gemini, modelo multimodal de Google para texto, audio y hojas de cálculo. Plan gratis: sí. Casos de uso en español con prompts listos. |

Zernio's proposal replaces the 16 oct 2026 meta date with `dateModified` 2026-12-22, which the live HTML states. Gemini's HTML states no date, so the proposal does not invent one. Adding a date there is a content change, not a snippet edit.

## What this run cannot say

- Average position is not a rank tracker.
- The dump has no query×page grain in this session, so landing URLs are the CSV targets after a live canonical check.
- Bing is context only: Squoosh 21 impressions at position 7.0 `[Bing · 2026-12-22]`. It does not change the GSC band.
- No traffic forecast. A content gap is not a ranking prediction.
- The CTR figures typed on 2027-01-01 have no newest date. They illustrate the filter; they are not a current GSC finding.
- A proposed title or meta is not the string Google will show.
