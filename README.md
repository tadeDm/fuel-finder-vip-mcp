# Fuel Finder VIP — Remote MCP Server

Public **Model Context Protocol (MCP)** server manifest and documentation for **[Fuel Finder VIP](https://fuelfinder.vip)** — live UK petrol, diesel, biodiesel, and HVO forecourt prices, up to 180 days of per-station price history and trend summaries, alongside public UK EV charging hubs, connector speeds, and VAT-inclusive `p/kWh` tariffs.

- **Remote MCP Endpoint (Streamable HTTP):** `https://fuelfinder.vip/mcp`
- **Authentication:** None required (open, read-only, 60 requests/min per IP)
- **Protocol Version:** `2025-03-26` (JSON-RPC 2.0)
- **Interactive MCP Playground:** [https://fuelfinder.vip/mcp](https://fuelfinder.vip/mcp)
- **AI Agents Hub:** [https://fuelfinder.vip/ai](https://fuelfinder.vip/ai)
- **LLMs Index:** [https://fuelfinder.vip/llms.txt](https://fuelfinder.vip/llms.txt)
- **OpenAPI 3.1 Docs:** [https://fuelfinder.vip/docs/api](https://fuelfinder.vip/docs/api)

---

## Quick Setup

Add the hosted Streamable HTTP endpoint directly to your MCP client — no local installation or API key is required.

### Claude Desktop / Antigravity / Generic MCP JSON

```json
{
  "mcpServers": {
    "fuel-finder-vip": {
      "type": "http",
      "url": "https://fuelfinder.vip/mcp"
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "fuel-finder-vip": {
      "url": "https://fuelfinder.vip/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "fuel-finder-vip": {
      "type": "http",
      "url": "https://fuelfinder.vip/mcp"
    }
  }
}
```

### Quick Test with cURL

```bash
curl -s -X POST "https://fuelfinder.vip/mcp" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

---

## Available Tools (All Read-Only)

All 5 tools are annotated with `readOnlyHint: true`, `destructiveHint: false`, and `idempotentHint: true`.

| Tool | Description | Key Parameters |
| --- | --- | --- |
| `search_fuel_prices` | Find the cheapest or closest UK petrol, diesel, biodiesel, or HVO forecourts near any UK postcode, town, or street. | `query` *(required)*, `fuel_type` (`E10`, `E5`, `B7_Standard`, `B7_Premium`, `B10`, `HVO`), `radius` (1–50 mi), `limit` (1–50), `sort` (`cheapest`, `closest`, `updated`) |
| `get_forecourt_details` | Retrieve all fuel prices, UK update timestamps, up to 180 days of deduplicated price history (`7d`, `14d`, `30d`, `all_available` min/max/avg/net-change summaries + timestamped changes), 7-day opening hours, address, and site amenities for a single station. | `node_id` *(required)*, `history_days` (1–180, default 180) |
| `search_ev_chargers` | Find public UK EV charging hubs by postcode or town, connector type, minimum kW speed, and VAT-inclusive `p/kWh` tariff. | `query` *(required)*, `connector` (`all`, `CCS`, `Type2`, `CHAdeMO`, `Tesla`), `min_kw` (0–350), `radius` (1–50 mi), `limit` (1–50) |
| `get_ev_site_details` | Retrieve connector breakdown, kW outputs, tariffs, contactless support, and live OCPI bay availability for a single EV hub. | `site_id` *(required)* |
| `get_feed_health` | Check GOV.UK fuel sync freshness, active forecourt count, and indexed UK EV charging hub and bay counts. | None (`{}`) |

---

## Machine-Readable Discovery Endpoints

- **MCP Server Card (SEP-1649):** `https://fuelfinder.vip/.well-known/mcp/server-card.json`
- **LLMs Index:** `https://fuelfinder.vip/llms.txt`
- **Search for Agents (Markdown):** `https://fuelfinder.vip/.well-known/search?q=SW1A+1AA&fuel_type=E10`
- **OpenAPI 3.1 Schema:** `https://fuelfinder.vip/openapi.json`
- **API Catalog (RFC 9727):** `https://fuelfinder.vip/.well-known/api-catalog`
- **Agent Skills Index (RFC v0.2.0):** `https://fuelfinder.vip/.well-known/agent-skills/index.json`
- **ARD Capability Manifest:** `https://fuelfinder.vip/.well-known/ai-catalog.json`

---

## Data Sources & Attribution

- **UK Motor Fuel Prices:** Sourced from the official UK Government Fuel Finder Open Data API under the *Motor Fuel Price (Open Data) Regulations 2025* (SI 2025/1356), licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Synced on a rolling 15-minute schedule inside the 30-minute statutory reporting window.
- **UK EV Charging Hubs:** Sourced daily from [Open Charge Map](https://openchargemap.org/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) alongside direct UK Charge Point Operator **OCPI 2.2.1** open-data feeds under the *Public Charge Point Regulations 2023* (SI 2023/1168).
- **Important Notice:** Physical forecourt pump and EV charger screen prices always prevail. Always display reported timestamps alongside retrieved prices.

For full methodology and legal terms, see [https://fuelfinder.vip/data-source/](https://fuelfinder.vip/data-source/) and [https://fuelfinder.vip/terms](https://fuelfinder.vip/terms).

## Support

Questions or higher-volume integration enquiries: `support@fuelfinder.vip`
