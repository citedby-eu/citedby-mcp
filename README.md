# CitedBy MCP server

By [CitedBy](https://citedby.eu). Ask your AI tool to check whether a website can be found and cited by AI assistants and search engines. Free, no account, read-only.

Server address: `https://citedby.eu/mcp` (MCP Streamable HTTP, no sign-in). Page with the same instructions: https://citedby.eu/mcp-server

No AI tool at hand? The AI crawler check runs free in the browser: https://citedby.eu/tools/ai-crawler-check?utm_source=github&utm_medium=referral&utm_campaign=hero_links_202612&utm_content=gh_mcp

## Tools

| Tool | What you get |
|---|---|
| `check_page` | One page, fetched as [CitedBot](https://citedby.eu/bot) (robots.txt respected): what is wrong for AI answers and search, each finding with why it matters and the exact fix. Deterministic checks only. |
| `check_ai_crawler_access` | For GPTBot, OAI-SearchBot, ChatGPT-User, PerplexityBot, ClaudeBot, Google-Extended, Bingbot and Googlebot: allowed by robots.txt, and answered by the server, or not. |
| `check_llms_txt` | Whether `/llms.txt` exists, whether its links work, whether `/llms-full.txt` exists. |
| `backlinks` | How many domains link to a domain, and the strongest ones, from the Common Crawl web graph. Says when a domain is not in the data. |

When a site refuses the crawler or does not answer, the tool says so. It does not score what it could not read.

## Install

**Claude Code**

```
claude mcp add --transport http citedby https://citedby.eu/mcp
```

or install the plugin, which also adds a skill that picks the right tool for the question:

```
/plugin marketplace add citedby-eu/citedby-mcp
/plugin install citedby@citedby
```

**Claude on the web and desktop:** Settings, Connectors, Add custom connector, paste `https://citedby.eu/mcp`.

**Cursor:** [add CitedBy to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=citedby&config=eyJ1cmwiOiJodHRwczovL2NpdGVkYnkuZXUvbWNwIn0=), or add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "citedby": { "url": "https://citedby.eu/mcp" } } }
```

**Codex**

```
codex mcp add citedby --url https://citedby.eu/mcp
```

**Any other MCP client:** add a remote server with the address above.

## Ask it like this

- "Check https://example.com/pricing with CitedBy and tell me what to fix first."
- "Can GPTBot and PerplexityBot read example.com?"
- "Does example.com have a working llms.txt?"
- "Which domains link to example.com?"

## Before you deploy (Lovable, Bolt, Cursor, Claude Code)

Sites built with AI site builders often ship pages AI crawlers cannot read (an empty `<div id="root">`, a robots.txt that blocks GPTBot, no `llms.txt`). Add CitedBy to your tool, then paste this prompt before you publish or hand the site to a client:

```
Before we deploy, use the CitedBy tools on <your preview or live URL>:
1. check_page on the home page and on the most important landing page.
2. check_ai_crawler_access on the domain.
3. check_llms_txt on the domain.
Give me the findings as a short list, worst first, each with the exact fix. Apply the fixes you can make in this project, then run the same checks again and tell me what changed. Say plainly what a tool could not check.
```

Notes, so the result is honest:

- The checks run on our server and fetch a public address. `localhost` and sign-in-protected previews cannot be checked; use the published preview URL.
- CitedBot obeys robots.txt. If your preview disallows all crawlers, the tool says so instead of scoring the page. That is itself a finding for a site you want found.
- `check_page` reads one page. Run it on each page that matters, or use the whole-site audit linked below.
- For a CI gate instead of a prompt, use [citedby-check](https://github.com/citedby-eu/citedby-check) (the same crawler-access check as a GitHub Action).

## Limits

40 checks an hour from one address; a result is reused for up to 6 hours (1 hour for a page check). `check_page` is one page. A whole-site audit, with every page up to your plan's limit and the exact fix for each, is at https://citedby.eu/plans.

Check your own site in the browser, free, no account (up to 10 pages): https://citedby.eu/?utm_source=github&utm_medium=referral&utm_campaign=citedby_202611&utm_content=mcp_readme

Also from CitedBy: [citedby-check](https://github.com/citedby-eu/citedby-check), the same AI-crawler check as a command-line tool and GitHub Action.

Partner programme: 30% of what each client you send pays, excl. VAT, 12 months on plans: [citedby.eu/partners](https://citedby.eu/partners?utm_source=github&utm_medium=directory&utm_campaign=partners_202612&utm_content=res17187_03)

Questions: hello@citedby.eu. MIT licence.
