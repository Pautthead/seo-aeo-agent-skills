# Hub test and actions

## Generic-hub test

Apply this after a `3xx`. Fetch the final URL. Read the raw HTML.

The destination is a **generic hub** when **both** of these hold:

1. The final path is a strict parent of the requested path, or is `/`, or is a listing/index URL that the site uses as a section home.
2. The original resource is not named: the last slug's distinctive tokens (split on `-`, drop tokens shorter than 3 characters) are absent from `<title>`, `<h1>` and visible text. If GSC named a query for that page, the query or an obvious inflection is also absent.

If (1) holds and (2) fails — the hub still names the resource — label `redirect-equivalent` and quote the sentence that names it.

If the final path is not a parent, `/`, or a section home, do not call it a hub from path shape alone. Read the title. A redirect from `/old-product/` to `/new-product/` is equivalent when the destination names the product.

This test is a judgement call built on Google's instruction not to redirect to an irrelevant destination ([site move](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes), last updated 2026-08-20; [crawling errors](https://developers.google.com/search/docs/crawling-indexing/troubleshoot-crawling-errors), last updated 2026-12-07). It is not a Google classifier.

Quote the live `<title>` in the reason. "The hub is generic" without that quote is not a finding.

## Actions

Pick exactly one.

### restaurar

Use when the original URL named a specific resource, no live equivalent URL exists, and the current first response is `gone` or `redirect-hub`.

The recommendation names the URL to restore and the query or slug the restored page must cover. It does not draft the page.

### 301 específico

Use when a live URL already covers the same resource and is not a generic hub. Name that URL in full.

Also use when the first response is `404`/`410` and that equivalent URL exists: Google's guidance is to redirect to the replacement rather than leave a known moved URL on `404` ([crawling errors](https://developers.google.com/search/docs/crawling-indexing/troubleshoot-crawling-errors), last updated 2026-12-07).

Do not invent the replacement. If you did not fetch it and see the resource named, you cannot recommend it.

### dejarla así

Use when:

- the current redirect already lands on a specific equivalent URL;
- the URL is `gone`, no equivalent exists, and restoring it would duplicate a live page that already covers the same intent;
- the first response is a deliberate `401`/`403` and the impressions are not a reason to open it.

A `404` on a URL that never existed is `dejarla así`. Google documents `404` as a normal response for missing pages. This skill only sees such a URL if it still earned impressions; say that.

## What not to recommend

- A `301` from many lost URLs onto `/` or onto one section hub.
- `410` as a ranking tactic. Google treats `404` and `410` the same for indexing.
- Restoring a URL whose live equivalent already ranks for the same query. That is cannibalization; hand it to `gsc-striking-distance-audit` if the query is in positions 10–30.
