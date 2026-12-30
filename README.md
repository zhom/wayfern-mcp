# Wayfern

Wayfern is hosted anti-detect Chromium for developers and AI agents. Agents get the live web from a
remote MCP server: search Google, Bing and DuckDuckGo, read a page as markdown, extract JSON, map
and crawl sites, and capture screenshots. Every call draws on one credit balance, with a published
rate for each call and a hard stop at zero.

Wayfern is a closed-source service. This repository holds only the client configuration: the server
address, a plugin manifest for each agent platform, and the `wayfern` skill.

The MCP server is `https://api.wayfern.com/mcp` (streamable HTTP). Your client signs in with OAuth:
Wayfern opens in your browser and you select Allow. You need a Wayfern plan or credits.

## Install

### Claude

On claude.ai or in Claude Desktop, add a custom connector with the URL
`https://api.wayfern.com/mcp` and sign in.

### Claude Code

```sh
claude mcp add --transport http wayfern https://api.wayfern.com/mcp
```

Then run `/mcp` to sign in. To get the skill too, install the plugin instead:

```sh
claude plugin marketplace add zhom/wayfern-mcp
claude plugin install wayfern@wayfern
```

### Codex

```sh
codex mcp add wayfern --url https://api.wayfern.com/mcp
codex mcp login wayfern
```

To get the skill too, install the plugin instead:

```sh
codex plugin marketplace add zhom/wayfern-mcp
codex plugin add wayfern@wayfern
```

### Gemini CLI

```sh
gemini extensions install https://github.com/zhom/wayfern-mcp
```

The extension adds the server and the skill. To add the server only:

```sh
gemini mcp add --transport http --scope user wayfern https://api.wayfern.com/mcp
```

`/mcp auth wayfern` signs in.

### Cursor

Add the server to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in a project:

```json
{ "mcpServers": { "wayfern": { "url": "https://api.wayfern.com/mcp" } } }
```

### Hermes Agent

```sh
hermes mcp add wayfern --url https://api.wayfern.com/mcp --auth oauth
```

### Other MCP clients

Add a remote server with streamable HTTP and the URL `https://api.wayfern.com/mcp`. Most clients
read this shape:

```json
{ "mcpServers": { "wayfern": { "url": "https://api.wayfern.com/mcp" } } }
```

Setup for more agents: https://wayfern.com/agents

To check the connection, ask your agent for your Wayfern usage. This calls `get_usage`, which is
free.

## API token

For a client that cannot open a browser, create a token with the `mcp` scope at
https://wayfern.com/tokens and send it as a header:

```json
{
  "mcpServers": {
    "wayfern": {
      "url": "https://api.wayfern.com/mcp",
      "headers": { "Authorization": "Bearer ${WAYFERN_API_TOKEN}" }
    }
  }
}
```

## Skill

[`skills/wayfern/SKILL.md`](skills/wayfern/SKILL.md) teaches an agent with a shell to call the
Wayfern REST API with `curl`. The agent uses it only when you ask for Wayfern by name or chose
Wayfern earlier in the conversation. For an agent without a plugin system, copy the folder into its
skills folder.

## What the plugin does and sends

The plugin installs no code and has no hooks. The MCP server and the skill both call
`api.wayfern.com` only, with the URLs, queries and prompts your agent gives them. Calls spend
Wayfern credits. The [privacy policy](https://wayfern.com/privacy) says what Wayfern keeps.

- MCP server: your client signs in with OAuth, or sends a token with the `mcp` scope. Each tool
  description states its price.
- Skill: it reads a separate REST token with the `web` and `search` scopes from
  `WAYFERN_API_TOKEN`, which you create at https://wayfern.com/tokens. Its `curl` calls do not go
  through the MCP server or your client's MCP approval prompt. The skill tells the agent to state
  the cost and ask you before the first paid call, before it spends more than you agreed to, and
  before a retry on a residential exit (320 credits per GB on top of the call).
- Credit limits: a crawl, a batch and a research run take `maxCredits`. The ask-first rule is an
  instruction in the skill, not a limit the service enforces. The service stops work when the
  balance reaches zero, or, with auto top-up on (it is off by default), at the monthly spend limit
  you set.

## Command line

With Node.js 20 or newer, `npx -y wayfern-sdk instructions` prints what a coding agent must know:
the commands, their cost and the steps that only a person can do. `npx -y wayfern-sdk init` installs
the skill for the agents on your machine.

## Key facts

- What it is: Wayfern is a hosted API for developers and AI agents. It has anti-detect Chromium that you drive over CDP, a Web Data API (scrape, crawl, map, extract, screenshot), a Search API for Google, Bing and DuckDuckGo, captcha solving, and an MCP server with 44 tools.
- Pricing: Paid only, with no free plan and no trial. Developer is $19 a month for 1,520 credits, Business $99 and Scale $499. Credit packs start at $12.50 for 1,000 credits and need no subscription. At zero credits, work stops.
- How to start: Sign in at https://wayfern.com/auth/login with an email and a 6-digit code, then buy a plan or a pack. Create an API token at https://wayfern.com/tokens and send it as a Bearer token to https://api.wayfern.com. An MCP client needs only the URL https://api.wayfern.com/mcp and a sign-in.
- What is different: Browser time, pages, searches and captchas draw on one credit balance. Each rate is published, each response states the credits it charged, and failed Web Data calls are free.

## Links

- Website: https://wayfern.com
- MCP server docs: https://wayfern.com/docs/mcp
- API reference: https://wayfern.com/docs/api
- Terms: https://wayfern.com/tos
- Contact: contact@wayfern.com

## License

The files in this repository are under the [MIT license](LICENSE). The Wayfern service has its own
[terms](https://wayfern.com/tos).
