---
name: wayfern
description: Read live web pages as markdown, search Google, Bing and DuckDuckGo, extract JSON, map and crawl sites, and capture screenshots through Wayfern's anti-detect browser API. Use when a task needs current web content, a page that blocks bots, search results, or an image of a page, and WAYFERN_API_TOKEN is set.
---

# Wayfern web data

Wayfern loads each page in an anti-detect Chromium and returns markdown, JSON or an image URL. Every call spends credits from the user's Wayfern balance. Each response says how many it spent.

## Before the first call

- The token is in the environment variable `WAYFERN_API_TOKEN`. It starts with `wf_`. If it is not set, stop and ask the user to create a token with the `web` and `search` scopes at https://wayfern.com/tokens.
- Never print, log or write the token to a file. Always pass it as `$WAYFERN_API_TOKEN`.
- Base URL: `https://api.wayfern.com`. Send `Authorization: Bearer $WAYFERN_API_TOKEN` and `Content-Type: application/json`.

## Pick the call

| You need | Call | Credits |
| --- | --- | --- |
| One page as markdown | `POST /api/v1/scrape` | 1 per page |
| Search results | `POST /api/search/v1` | 2 per provider page |
| Fields from pages as JSON | `POST /api/v1/extract` | 1 per uncached page |
| The URLs of a site | `POST /api/v1/map` | 2 per 10 URLs |
| Many pages of a site | `POST /api/v1/crawl`, then `GET /api/v1/crawl/<id>` | 1 per page |
| An image of a page | `POST /api/v1/screenshot` | 5 per capture |
| Brand colours, logos, fonts | `POST /api/v1/brand`, `/api/v1/styleguide`, `/api/v1/fonts` | 10, 10, 5 |

A scrape with a `screenshot`, `pdf` or `json` format costs 4 more credits; a `summary` format costs 2 more.

## Read a page

```bash
curl -sS https://api.wayfern.com/api/v1/scrape \
  -H "Authorization: Bearer $WAYFERN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/pricing", "formats": ["markdown"]}'
```

The answer is `{"success": true, "data": {"markdown": "...", "metadata": {...}}, "credits": 1}`.

## Search

```bash
curl -sS https://api.wayfern.com/api/search/v1 \
  -H "Authorization: Bearer $WAYFERN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"text": "mcp authorization spec", "engines": ["google", "bing"], "limit": 10}'
```

`engines` takes `google`, `bing` and `duckduckgo`. Filters: `site`, `filetype`, `lang`, `region`, and `date` as `YYYYMMDD..YYYYMMDD`.

## Extract JSON

```bash
curl -sS https://api.wayfern.com/api/v1/extract \
  -H "Authorization: Bearer $WAYFERN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["https://example.com/pricing"],
    "prompt": "Every plan with its name and monthly price in USD",
    "schema": {"type": "object", "properties": {"plans": {"type": "array", "items": {"type": "object", "properties": {"name": {"type": "string"}, "price": {"type": "number"}}}}}}
  }'
```

## Screenshot

```bash
curl -sS https://api.wayfern.com/api/v1/screenshot \
  -H "Authorization: Bearer $WAYFERN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com", "capture": {"fullPage": true}}'
```

`data.screenshot.url` is a signed download link that expires at `data.screenshot.urlExpiresAt`. Download the file if you must keep it.

## Map and crawl

```bash
curl -sS https://api.wayfern.com/api/v1/map \
  -H "Authorization: Bearer $WAYFERN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://docs.example.com", "limit": 100}'

curl -sS https://api.wayfern.com/api/v1/crawl \
  -H "Authorization: Bearer $WAYFERN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://docs.example.com", "limit": 25, "includePaths": ["^/guides/"]}'
```

The crawl answers at once with a job id in `data.id`. Poll `GET /api/v1/crawl/<id>?skip=0&limit=25`: `data.job.status` is the state and `data.data` holds the pages. Stop when it is `completed`, `failed` or `cancelled`. Polling is free. The map answer lists the URLs in `data.links`.

## Rules

- Use scrape for one page. Use map, then scrape, for a few pages. Use crawl only with a `limit`.
- Before a call that can cost more than 50 credits, tell the user the cost and ask.
- On `403` with `"error": "blocked"`, retry once with `"proxy": "residential"`.
- On `429` or a `5xx` status, wait and retry with backoff. Use `Retry-After` when it is present.
- On `402`, the balance or the spend limit is used up. Stop and tell the user.
- Failed Web Data calls cost nothing.

Full reference: https://wayfern.com/docs/api. Guides: https://wayfern.com/docs/guides.
