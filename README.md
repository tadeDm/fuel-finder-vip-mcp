# Fuel Finder VIP Remote MCP Server (v1.1.0)

Hosted **Model Context Protocol (MCP)** server manifest and documentation for **[Fuel Finder VIP](https://fuelfinder.vip)** providing live UK petrol, diesel, biodiesel, and HVO forecourt prices, up to 180 days of per-station price history, UK national market benchmarks, retailer and EV network comparisons, detour and trip cost calculations, route stop planning, and public UK EV charging hubs.

- **Remote MCP Endpoint (Streamable HTTP):** `https://fuelfinder.vip/mcp`
- **Authentication:** None required for all 10 public tools, resources, and prompts (open, read-only, 60 requests/min per IP). Approved account holders can pass an optional `Authorization: Bearer` header for scoped read-only personal tools.
- **Protocol Versions:** `2025-06-18` (with `structuredContent`) and `2025-03-26` (JSON-RPC 2.0)
- **Interactive MCP Playground:** [https://fuelfinder.vip/mcp](https://fuelfinder.vip/mcp)
- **AI Agents Hub:** [https://fuelfinder.vip/ai](https://fuelfinder.vip/ai)
- **LLMs Index:** [https://fuelfinder.vip/llms.txt](https://fuelfinder.vip/llms.txt)
- **OpenAPI 3.1 Docs:** [https://fuelfinder.vip/docs/api](https://fuelfinder.vip/docs/api)

---

## Quick Setup

Add the hosted Streamable HTTP endpoint directly to your MCP client with no local installation or API key needed.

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

### Optional Personal MCP Configuration (Approved Accounts)

Approved users with Personal API access can add an `Authorization` header to unlock scoped read-only access to their own saved garages, vehicles, and preferences:

```json
{
  "mcpServers": {
    "fuel-finder-vip": {
      "type": "http",
      "url": "https://fuelfinder.vip/mcp",
      "headers": {
        "Authorization": "Bearer ffp_YOUR_PERSONAL_TOKEN"
      }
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

## Public Tools (10 Read-Only Tools, Zero Auth)

All public tools carry `readOnlyHint: true`, `destructiveHint: false`, and `idempotentHint: true`, and return both `content` text and typed `structuredContent`.

| Tool | Description | Key Parameters |
| --- | --- | --- |
| `search_fuel_prices` | Find the cheapest or closest UK petrol, diesel, biodiesel, or HVO forecourts near any UK postcode, town, street, or coordinates. | `query` or `lat`/`lng`, `fuel_type`, `radius` (1 to 50 mi), `limit` (1 to 50), `sort`, `brand`, `supermarket_only`, `exclude_motorway`, `open_now`, `amenities` |
| `get_forecourt_details` | Retrieve all fuel prices, UK price-change timestamps, up to 180 days of price history and summaries, 7-day opening hours, address, and site amenities. | `node_id` *(required)*, `history_days` (1 to 180), `include_history` (boolean) |
| `search_ev_chargers` | Find public UK EV charging hubs by postcode, town, or coordinates with connector, kW speed, sort, contactless, 24/7, live availability, and operator filters. | `query` or `lat`/`lng`, `connector`, `min_kw` (0 to 350), `radius`, `limit`, `sort`, `contactless_only`, `open_24_only`, `available_only`, `operator` |
| `get_ev_site_details` | Retrieve connector breakdown, kW outputs, tariffs, contactless support, and live OCPI bay availability for a single EV hub. | `site_id` *(required)* |
| `get_uk_fuel_market_summary` | Retrieve live UK national average and lowest pump prices across all fuel grades, the supermarket vs motorway spread, and national EV averages by speed tier. | None (`{}`) |
| `compare_uk_brands` | Compare UK fuel retailers and supermarkets (Costco, Asda, Tesco, Sainsbury's, Morrisons, BP, Shell, Esso, and more) or drill into one brand's cheapest sites. | `brand`, `supermarkets_only`, `limit` |
| `compare_ev_networks` | Compare UK EV charging networks by hub count, bays, rapid 50 kW+ coverage, peak kW, and average or lowest p/kWh tariffs. | `network`, `rapid_only`, `limit` |
| `calculate_fuel_and_ev_cost` | Deterministic UK motoring calculator for per-mile pence cost, full-tank cost, worth-the-detour verdicts, and petrol/diesel vs home/public EV trip comparisons. | `fuel_type`, `fuel_price_ppl`, `mpg`, `tank_litres`, `extra_miles`, `price_saving_ppl`, `distance_miles`, `ev_mi_per_kwh`, `home_ev_pkwh`, `public_ev_pkwh` |
| `find_stops_along_route` | Find the cheapest off-motorway or corridor petrol/diesel forecourts or rapid/ultra-rapid EV hubs between a UK origin and destination. | `origin` *(required)*, `destination` *(required)*, `mode` (`fuel` or `ev`), `fuel_type`, `connector`, `min_kw`, `corridor_miles`, `exclude_motorway`, `limit` |
| `get_feed_health` | Check GOV.UK fuel sync freshness, active forecourt count, and indexed UK EV charging hub and bay counts. | None (`{}`) |

---

## MCP Resources & Built-In Prompts

### Resources (`resources/list`, `resources/templates/list`, `resources/read`)
- `fuelfinder://uk/market-snapshot` (`application/json`): Live UK fuel and EV national averages.
- `fuelfinder://uk/supermarkets` (`application/json`): Live UK supermarket fuel league table.
- `fuelfinder://uk/ev-networks` (`application/json`): Live UK EV charging network comparison.
- `fuelfinder://guides/{slug}` (`text/markdown`): 8 UK motoring and EV guides.
- `fuelfinder://forecourt/{node_id}` (`application/json`): Single forecourt snapshot.
- `fuelfinder://ev-site/{site_id}` (`application/json`): Single EV charging hub snapshot.

### Prompts (`prompts/list`, `prompts/get`)
- `cheapest-fillup`: Find cheapest open nearby forecourts, check 30-day price trends, and calculate tank savings.
- `ev-trip-charge-plan`: Plan rapid and ultra-rapid EV charging stops along a UK route with 20% to 80% charge time and cost estimates.
- `worth-the-detour`: Compare closest vs cheapest local forecourt and compute net GBP saved after detour fuel burn.
- `uk-fuel-briefing`: Generate a live UK fuel and EV charging market briefing.

---

## Changelog

### v1.1.0 (2026-12-28)
- Added 5 new public tools: `get_uk_fuel_market_summary`, `compare_uk_brands`, `compare_ev_networks`, `calculate_fuel_and_ev_cost`, and `find_stops_along_route`.
- Expanded `search_fuel_prices` (brand, supermarket, non-motorway, open-now, amenities, lat/lng), `search_ev_chargers` (sort, contactless, 24/7, available-only, operator, lat/lng), and `get_forecourt_details` (`include_history`).
- Added full MCP Resources (`resources/list`, `resources/templates/list`, `resources/read`) and built-in Prompts (`prompts/list`, `prompts/get`).
- Added MCP `2025-06-18` protocol negotiation and dual `content` + `structuredContent` tool outputs.
- Added optional scoped Personal MCP API support for approved accounts (`get_my_saved_garages`, `get_my_vehicles`, `get_my_preferences`, and opt-in `lookup_uk_vehicle_mot`).

### v1.0.2
- Added 180-day per-forecourt price history and 7d/14d/30d trend summaries to `get_forecourt_details` plus UK EV charging hub search and details.

---

## Data Sources & Attribution

- **UK Motor Fuel Prices:** Sourced from the official UK Government Fuel Finder Open Data API under the *Motor Fuel Price (Open Data) Regulations 2025* (SI 2025/1356), licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Checked on a rolling 15-minute schedule inside the 30-minute statutory reporting window.
- **UK EV Charging Hubs:** Sourced daily from [Open Charge Map](https://openchargemap.org/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) alongside direct UK Charge Point Operator **OCPI 2.2.1** open-data feeds under the *Public Charge Point Regulations 2023* (SI 2023/1168).
- **Important Notice:** Physical forecourt pump and EV charger screen prices always prevail. Always display reported timestamps alongside retrieved prices.

For full methodology and legal terms, see [https://fuelfinder.vip/data-source/](https://fuelfinder.vip/data-source/) and [https://fuelfinder.vip/terms](https://fuelfinder.vip/terms).

## Support

Questions or integration enquiries: `support@fuelfinder.vip`
