# HelloSafe Travel Insurance MCP server

A hosted [Model Context Protocol](https://modelcontextprotocol.io) server that prices a trip
against HelloSafe's multi-insurer travel insurance catalogue and returns comparable offers.

Nothing to install and no API key: the server is remote and open.

## Connect

```
https://hellosafe.com/api/mcp-travel
```

Transport is Streamable HTTP.

<details>
<summary>Claude Desktop / any client using <code>mcpServers</code></summary>

```json
{
  "mcpServers": {
    "hellosafe-travel-insurance": {
      "type": "streamable-http",
      "url": "https://hellosafe.com/api/mcp-travel"
    }
  }
}
```

</details>

## Tools

| Tool | What it does |
| --- | --- |
| `get_quote` | Prices one trip and returns priced offers with their guarantees. |

Give it a destination, dates and the travellers' ages. It answers with offers from the
catalogue, cheapest first, each carrying its premium, its guarantee ceilings and links to the
policy documents. Trip types include tourism, Schengen, working holiday, studies, expat,
digital nomad, cruise, group travel and annual multi-trip.

Results render as a comparison table in clients that support MCP Apps widgets.

## Good to know

- **Read-only.** Nothing is stored and no policy is bought through this server. Turning an
  offer into a sale happens in the HelloSafe funnel, which the quote links out to.
- **Prices are indicative** until the funnel re-rates them at subscription time. Do not cache
  a premium and present it as final.
- **Multi-market.** Quotes are localised by country of residence and currency.

## For distributors

If you sell travel, the same catalogue is available as a REST API with an OpenAPI 3.1
specification, an embeddable widget and tracked links that pay commission on each sale:
[atlas.hellosafe.com/platform/api](https://atlas.hellosafe.com/platform/api).

## Links

- Registry entry: [`io.github.HelloSafe/travel-insurance`](https://registry.modelcontextprotocol.io/v0/servers?search=hellosafe)
- HelloSafe: [hellosafe.com](https://hellosafe.com)

## License

The server is operated by HelloSafe. This repository documents how to connect to it.

## Claude plugin

[`claude-plugin/`](claude-plugin/) is a plugin for Claude: it pairs this server with two skills, one for
travel insurance quotes and one for checking the travel cover of a bank card. It is licensed under
Apache-2.0 (see [`claude-plugin/LICENSE`](claude-plugin/LICENSE)).
