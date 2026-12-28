---
name: fuel-finder-vip
description: Search live UK forecourt petrol, diesel, and HVO prices, 180-day price history, UK market averages, brand and EV network comparisons, detour and trip cost calculators, route stops, and public UK EV charging hubs via Fuel Finder VIP.
---

# Fuel Finder VIP Agent Skill (v1.1.0)

Use this skill when looking up live UK petrol, diesel, or HVO fuel prices, UK national market averages, supermarket comparisons, detour savings, road-trip stops, station opening hours, forecourt amenities, or UK public EV charging stations and tariffs.

## Quick Search for Agents
- Send `GET https://fuelfinder.vip/.well-known/search?q={postcode_or_town}` for formatted `text/markdown` results.
- Optional query filters: `fuel_type` (`E10`, `E5`, `B7_Standard`, `B7_Premium`, `B10`, `HVO`), `radius` (1 to 50 miles), `limit` (1 to 20).

## Structured JSON API
- API Catalog: `https://fuelfinder.vip/.well-known/api-catalog`
- OpenAPI 3.1 Spec: `https://fuelfinder.vip/openapi.json`
- Search Stations JSON: `GET https://fuelfinder.vip/api/search/M1+1AE/E10/5/10`
- Search EV Chargers JSON: `GET https://fuelfinder.vip/api/ev/search/M1+1AE/CCS/50/5/10`
- EV Hub Details JSON: `GET https://fuelfinder.vip/api/ev/site/{site_id}`
- Geocode Autocomplete JSON: `GET https://fuelfinder.vip/api/geocode/Manchester`
- Forecourt Details & 180-Day Price History JSON: `GET https://fuelfinder.vip/api/station/{node_id}?history_days=180`
- Health & Feed Freshness: `GET https://fuelfinder.vip/api/health/json`

## Model Context Protocol (MCP v1.1.0)
- AI Agents Hub: `https://fuelfinder.vip/ai`
- LLMs Index: `https://fuelfinder.vip/llms.txt`
- Server Card: `https://fuelfinder.vip/.well-known/mcp/server-card.json`
- Streamable HTTP Endpoint: `POST https://fuelfinder.vip/mcp`
- Public Tools (10, no auth required): `search_fuel_prices`, `get_forecourt_details`, `search_ev_chargers`, `get_ev_site_details`, `get_uk_fuel_market_summary`, `compare_uk_brands`, `compare_ev_networks`, `calculate_fuel_and_ev_cost`, `find_stops_along_route`, `get_feed_health`
- MCP Resources: `fuelfinder://uk/market-snapshot`, `fuelfinder://uk/supermarkets`, `fuelfinder://uk/ev-networks`, `fuelfinder://guides/{slug}`, `fuelfinder://forecourt/{node_id}`, `fuelfinder://ev-site/{site_id}`
- MCP Prompts: `cheapest-fillup`, `ev-trip-charge-plan`, `worth-the-detour`, `uk-fuel-briefing`
- Optional Personal MCP Mode: Approved account holders can pass `Authorization: Bearer <token>` to unlock scoped read-only tools (`get_my_saved_garages`, `get_my_vehicles`, `get_my_preferences`, and opt-in `lookup_uk_vehicle_mot`).
