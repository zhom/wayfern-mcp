---
name: wayfern
description: Read live web pages as markdown, search Google, Bing and DuckDuckGo, extract JSON, map and crawl sites, and capture screenshots through Wayfern's paid anti-detect browser API. Use only when the user asks for Wayfern by name or chose Wayfern earlier in the conversation, and WAYFERN_API_TOKEN is set. Do not use it for other web tasks.
---

# Wayfern web data

Wayfern loads each page in an anti-detect Chromium and returns markdown, JSON or an image URL. Every call except polling spends credits from the user's Wayfern balance. Each response says how many it spent.

## When to use it

- Use this skill only when the user asks for Wayfern by name, or chose Wayfern for this work earlier in the conversation. For any other web task, use your other tools.
- The skill calls the REST API with `curl`. These calls do not go through the Wayfern MCP server or its approval prompt, so you ask the user yourself (see "Ask before you spend").

## Before the first call

- The token is in the environment variable `WAYFERN_API_TOKEN`. It starts with `wf_`. If it is not set, stop and ask the user to create a token with the `web` and `search` scopes at https://wayfern.com/tokens. This REST token is separate from the OAuth sign-in of the Wayfern MCP server. The skill does not use that sign-in.
- Never print, log or write the token to a file. Always pass it as `$WAYFERN_API_TOKEN`.
- Base URL: `https://api.wayfern.com`. Send `Authorization: Bearer $WAYFERN_API_TOKEN` and `Content-Type: application/json`.

## Pick the call

| You need | Call | Credits |
| --- | --- | --- |
| One page as markdown | `POST /api/v1/scrape` | 0.1 per page |
| Search results | `POST /api/search/v1` | 2 per provider page |
| A PDF, Word or Excel file | `POST /api/v1/scrape` with its URL, or `POST /api/v1/parse` for a local file | 1 per started 10 pages, plus 0.1 for the scrape |
| A list of known pages | `POST /api/v1/batch/scrape`, then `GET /api/v1/batch/scrape/<id>` | 0.1 per page |
| An answer to an open question | `POST /api/v1/agent`, then `GET /api/v1/agent/<id>` | up to `maxCredits` (default 100) |
| Fields from pages as JSON | `POST /api/v1/extract` | 1 per uncached page |
| The URLs of a site | `POST /api/v1/map` | 1 per call |
| Many pages of a site | `POST /api/v1/crawl`, then `GET /api/v1/crawl/<id>` | 0.1 per page |
| An image of a page | `POST /api/v1/screenshot` | 5 per capture |
| Brand colours, logos, fonts | `POST /api/v1/brand`, `/api/v1/styleguide`, `/api/v1/fonts` | 10, 10, 5 |

A scrape with a `screenshot`, `pdf` or `json` format costs 1 more credit. A `summary` costs 1 more, `question` and `highlights` together 1 more, and `branding` 9 more.

## Ask before you spend

- Before the first paid call, tell the user what it costs in credits (see the table) and ask. Make no paid call until the user agrees.
- The user's answer covers the calls you named, up to the cost you named. Ask again before you go past it.
- Set `maxCredits` on a crawl, a batch and a research run, and `limit` on search, map and crawl. Other calls stop only when they are done or when the balance runs out.
- Send `"proxy": "datacenter"` in each scrape, extract, map, screenshot, brand, styleguide and fonts call, and in `scrapeOptions` of a crawl. The default, `auto`, retries a blocked page on a residential exit without asking, and residential traffic costs 320 credits per GB on top of the call.

## Read a page

```bash
curl -sS https://api.wayfern.com/api/v1/scrape \
  -H "Authorization: Bearer $WAYFERN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/pricing", "formats": ["markdown"], "proxy": "datacenter"}'
```

The answer is `{"success": true, "data": {"markdown": "...", "metadata": {...}}, "credits": 0.1}`.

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
    "proxy": "datacenter",
    "prompt": "Every plan with its name and monthly price in USD",
    "schema": {"type": "object", "properties": {"plans": {"type": "array", "items": {"type": "object", "properties": {"name": {"type": "string"}, "price": {"type": "number"}}}}}}
  }'
```

## Screenshot

```bash
curl -sS https://api.wayfern.com/api/v1/screenshot \
  -H "Authorization: Bearer $WAYFERN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com", "capture": {"fullPage": true}, "proxy": "datacenter"}'
```

`data.screenshot.url` is a signed download link that expires at `data.screenshot.urlExpiresAt`. Download the file if you must keep it.

## Map and crawl

```bash
curl -sS https://api.wayfern.com/api/v1/map \
  -H "Authorization: Bearer $WAYFERN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://docs.example.com", "limit": 100, "proxy": "datacenter"}'

curl -sS https://api.wayfern.com/api/v1/crawl \
  -H "Authorization: Bearer $WAYFERN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://docs.example.com", "limit": 25, "includePaths": ["^/guides/"], "scrapeOptions": {"proxy": "datacenter"}}'
```

The crawl answers at once with a job id in `data.id`. Poll `GET /api/v1/crawl/<id>?skip=0&limit=25`: `data.job.status` is the state and `data.data` holds the pages. Stop when it is `completed`, `failed` or `cancelled`. Polling is free. The map answer lists the URLs in `data.links`.

## Rules

- Use scrape for one page. Use map, then scrape, for a few pages. Use crawl only with a `limit`.
- On `403` with `"error": "blocked"`, tell the user that a retry on a residential exit costs 320 credits per GB on top of the call, and ask. Retry once with `"proxy": "residential"` only if the user agrees.
- On `429` or a `5xx` status, wait and retry with backoff. Use `Retry-After` when it is present.
- On `402`, the balance or the monthly spend limit of auto top-up is used up. Stop and tell the user.
- Failed Web Data calls cost nothing.

## Without curl

With Node.js 20 or newer, `npx -y wayfern-sdk instructions` prints the same work as commands, with the cost of each. They read the same `WAYFERN_API_TOKEN`. The rule to ask before you spend holds for them too.

Full reference: https://wayfern.com/docs/api.md. Guides: https://wayfern.com/docs/guides.md.
