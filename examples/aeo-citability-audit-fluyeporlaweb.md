# AEO Citability Audit — fluyeporlaweb.com

**Fetched:** 2026-12-25, `curl` only.
**Sample:** 10 URLs. Top 5 by GSC page impressions in the 2026-11-25 → 2026-12-22 window, plus 5 random from the 172-URL sitemap, seed `20261225`.
**Score:** PASS / (20 − N/A).
**Mean:** **79/100** (78.7 unrounded).

X-02 is N/A on all 10: raw HTML only, no rendered snapshot. W-02 is N/A: no operator fact list. E-02 is N/A: inbound links cannot be scored from one fetch, and `casos` is a generic first path segment. W-07 is N/A on the two index pages (`/`, `/casos/`).

The page×query export was not in this session. Rung 1 is used only when a sitewide GSC query names the page (`zernio`, `concat`, `implantacion power automate`, `chatbot whatsapp`). The other six use rung 2, the H1.

X-01, W-03 and W-06 include a labelled judgement (does the opening answer the query; is a quotation attributed; is a sentence a definition). The character and count halves are mechanical.

Organization.name on the fichas is `Fluye por la Web`. E-01 fails wherever `<title>`, `<h1>` and the first block do not carry that string.

| Page | Query | Rung | Score | Fails |
|---|---|---|---:|---|
| `/herramientas/zernio/` | zernio | 1 | 14/17 = 82 | W-03, W-04, E-01 |
| `/herramientas/concat/` | concat | 1 | 14/17 = 82 | W-03, W-04, E-01 |
| `/casos/automatizar-procesos-con-power-automate/` | implantacion power automate | 1 | 15/17 = 88 | W-03, E-01 |
| `/casos/auditar-la-seguridad-de-tu-wifi-con-ia/` | H1 | 2 | 14/17 = 82 | W-03, W-04, E-01 |
| `/` | H1 | 2 | 11/16 = 69 | W-03, W-06, E-01, E-03, E-05 |
| `/comparativas/hermes-vs-openclaw/` | H1 | 2 | 14/17 = 82 | W-03, W-04, E-01 |
| `/casos/` | H1 | 2 | 7/16 = 44 | X-03, X-04, X-06, W-03, W-04, W-05, E-01, E-03, E-05 |
| `/casos/generar-leads-por-senales-de-intencion/` | H1 | 2 | 14/17 = 82 | W-04, W-06, E-01 |
| `/casos/chatbot-whatsapp-ia-atencion-clientes/` | chatbot whatsapp | 1 | 15/17 = 88 | W-03, E-01 |
| `/casos/memoria-entre-sesiones-para-agentes-con-claude-mem/` | H1 | 2 | 15/17 = 88 | W-04, E-01 |

W-04 counted outbound hosts in `<article>` or `<main>`, excluding sitewide social hosts (`instagram.com`, `tiktok.com`, `x.com`, `youtube.com`, `t.me`). Several fichas have two content hosts, not three.

`/casos/` has a single `<h1>` and no further headings in main, almost no semantic-block text, no table and no list. That is a hub, scored as fetched.

The October sample was 10 fichas and a different query ladder. These two means are not a before/after measurement.
