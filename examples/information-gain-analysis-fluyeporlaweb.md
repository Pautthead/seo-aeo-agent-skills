# Information Gain Report — fluyeporlaweb.com

**Retrieved:** 2026-12-25. Keyless web search plus `curl` / page reads. No paid SERP.
**Mode:** lite. Three pages, ledger capped, worklist capped at 5.
**Judged, not measured.** Dimension totals are judgements. A lite score is not comparable to the 2026-10-20 full-enough run.

**Indexing precondition:** not scored. This session had no GSC URL Inspection export. The pages appear in the live sitemap and received GSC impressions in the 28-day window; that is not an inspection result.

Queries locked to the week's striking-distance heads: `serp api`, `grok bot`, `hermes agent`.

## 4.1 — "serp api"

**Page:** `/comparativas/serp-api/`
**Baseline read:** [serpapi.com/pricing](https://serpapi.com/pricing) (Starter $25 / 1,000; Production $150 / 15,000), [DataForSEO Google Organic pricing](https://dataforseo.com/pricing/google-serp/google-organic-serp-api) (Live first SERP $4.00 / 1k with poisoned-results check on by default since 2026-12-21; $2.00 / 1k if `resolve_poisoned_results: false`), HackerNoon 12-API benchmark published 2026-12-22.

Settled in the baseline: SERP APIs return Google results as JSON; SerpApi sells monthly search packs; DataForSEO bills per task and now prices the poisoned-results check into the default Live rate.

On the page: a 48-word `Respuesta rápida`; SerpApi, DataForSEO and Apify; prices dated 9 nov 2026. `Scale SERP` is absent. The DataForSEO Live default on the vendor page is no longer the $2.00 figure the October repo text quoted.

| Dim | Score |
|---|---|
| A | 16/30 |
| B | 12/20 |
| C | 0/20 |
| D | 4/12 |
| E | 0/8 |
| F | 4/6 |
| G | 3/4 |
| **Total** | **39 — PARAPHRASE** |

Judgement. No first-hand latency or success-rate measurement on the page.

| Fact to add | Route | Cost | Time |
|---|---|---|---|
| DataForSEO Live default $4.00/1k from 2026-12-21, and the opt-out rate | R4 | 0€ | 15 min |
| Scale SERP row: price, limits, dated source | R4 | 0€ | 20 min |
| Own timed sample of 20 queries against two APIs | R5 | vendor credits | 1 h |

## 4.2 — "grok bot"

**Page:** `/herramientas/grok-bot/`
**Baseline read:** [grok.com/pricing](https://grok.com/pricing) (Free, Plus $8, Premium $30 includes Grok Bot, Super $100, Ultra $200), [docs.grok.com Grok Bot on The X Subscription](https://docs.grok.com/x-subscription/grok-bot) updated 2026-12-09. SuperGrok is still named for existing customers.

Settled: Grok Bot is included from Premium upward on The X Subscription; Plus does not include it; usage draws from a weekly shared pool.

On the page: definition in the first paragraph (51 words); Premium 30 $, Super 100 $, Ultra 200 $; price heading `12 nov 2026`. `SuperGrok` is absent.

| Dim | Score |
|---|---|
| A | 18/30 |
| B | 14/20 |
| C | 0/20 |
| D | 3/12 |
| E | 0/8 |
| F | 5/6 |
| G | 3/4 |
| **Total** | **43 — MARGINAL** |

| Fact to add | Route | Cost | Time |
|---|---|---|---|
| Re-read grok.com/pricing and stamp December 2026 | R4 | 0€ | 10 min |
| SuperGrok path for accounts that have not unified, quoted from the 2026-12-09 doc | R4 | 0€ | 15 min |
| What one real task consumed from the weekly pool | R5 | own account | 30 min |

## 4.3 — "hermes agent"

**Page:** `/herramientas/hermes-agent/`
**Baseline read:** [OpenRouter Hermes Agent tutorial](https://openrouter.ai/blog/tutorials/hermes-agent/) (updated 2026-09-24): MIT agent, any model, OpenRouter as a common backend, 64K context note. GitHub README fetch via a summarising reader returned no usable star count; stars are not cited.

Settled: Hermes Agent is Nous Research's open-source agent; the Hermes models are a separate product; running the agent is free and tokens are not.

On the page: Nous and FlyHermes; first paragraph defines the agent. `OpenRouter` is absent. `/agentes/hermes/` is linked, and that hub links back.

| Dim | Score |
|---|---|
| A | 14/30 |
| B | 12/20 |
| C | 0/20 |
| D | 2/12 |
| E | 0/8 |
| F | 4/6 |
| G | 3/4 |
| **Total** | **35 — PARAPHRASE** |

| Fact to add | Route | Cost | Time |
|---|---|---|---|
| OpenRouter as a backend, with the 64K context constraint and a dated source | R4 | 0€ | 20 min |
| One measured monthly token bill on a named model | R5 | own usage | 1 h |
| Keep definition/price on the ficha and cases on `/agentes/hermes/` | — | 0€ | 10 min |

## Mandatory caveats

**Information gain is not a confirmed Google requirement.** It is modelled from US11354342B2 (answer composition) and an Ahrefs analysis (2026-08-20). Google has not confirmed any information gain requirement. There is active practitioner dissent ([r/SEO, 2026-01-26](https://www.reddit.com/r/SEO/comments/1qngfmm/is_programmatic_seo_still_a_good_move_in_2026/)).

**This score is judged by meaning.** Fact enumeration, baseline matching, and dimension arithmetic are deterministic. Whether a number is informative or is padding is a judgement about meaning and is not reproducible. Treat the score as a structured opinion, not a measurement.

**This is not a citation or traffic forecast.** No study links this score to citation rate. GEO vendor data shows AI visibility can rise while organic traffic falls 66% (Lily Ray). Authority gets sites into the indexes feeding AI products; correlation is not causation.

**Review does not create the original fact.** Lily Ray, *The AI Slop Loop*, 2026-04-14: a human forwarded wrong information and the artefact still arrived wrong. Review catches errors. It does not manufacture the missing fact. Google ran four spam updates in 2026 versus one in 2025; Gary Illyes (Search Central Live Barcelona, 2026-10) says scaled AI content is now a bigger problem than link spam.

**Coverage is a sample.** Full mode reads 3–5 pages. Lite mode reads 3 and stops the ledger at 25 rows. Neither is the source set an AI answer was synthesized from. A lite score is not comparable to a full score. No reliable public source gives a citation-lift window, so do not quote one.
