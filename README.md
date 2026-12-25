# HOF Partners MCP server

Connect an AI assistant to [HOF Partners](https://www.hof-partners.com/), an accounting and tax firm in Business Bay, Dubai. It can look up services, UAE fees and answers, and send a consultation request once you agree.

- Address: `https://www.hof-partners.com/mcp/` (keep the trailing slash)
- Transport: streamable HTTP
- Sign-in: none, and it is free
- Official MCP Registry name: `com.hof-partners.www/accounting`
- Setup guide: https://www.hof-partners.com/ai-connector/

The server is hosted by HOF Partners. This repository holds its description and connection settings, not its source code.

## Add it

**Claude**: Settings, Connectors, add a custom connector, paste the address and leave sign-in empty.

**Claude Code**

```sh
claude mcp add --transport http hof-partners https://www.hof-partners.com/mcp/
```

**ChatGPT**: turn on developer mode (on plans that allow custom connectors) and add a connector with the address and no authentication.

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "hof-partners": { "url": "https://www.hof-partners.com/mcp/" }
  }
}
```

## Tools

| Tool | What it does | Sends anything? |
| --- | --- | --- |
| `list_services` | Lists every service by country: UAE, Saudi Arabia, UK, US, Canada | No |
| `search_services` | Finds services by words such as "UAE corporate tax registration" | No |
| `get_service` | Returns one service: overview, what is included and FAQs | No |
| `get_fees` | Returns published UAE fees in AED | No |
| `get_faqs` | Searches answers on deadlines, penalties and documents | No |
| `get_company_info` | Returns contact details, address and licence number | No |
| `request_consultation` | Sends a consultation request to the team | Yes, only after the person agrees |

## Try asking

- What does HOF Partners charge for VAT registration and quarterly returns?
- Which documents do I need for goAML registration in the UAE?
- Ask HOF Partners for a free consultation about monthly bookkeeping.

## Good to know

Answers are general information, not advice for your case. Audits are done through a partner audit firm. See the [privacy policy](https://www.hof-partners.com/privacy-policy/) for how personal data is handled.

Questions: info@hof-partners.com
