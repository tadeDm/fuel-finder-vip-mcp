---
name: fuel-finder-vip
description: Search live UK forecourt petrol, diesel, and HVO prices, up to 180-day price history and changes, opening hours, amenities, and public UK EV charging hubs via Fuel Finder VIP.
---

# Fuel Finder VIP Agent Skill

Use this skill when looking up live UK petrol, diesel, or HVO fuel prices, station opening hours, forecourt amenities, or UK public EV charging stations and tariffs.

## Quick Search for Agents
- Send `GET https://fuelfinder.vip/.well-known/search?q={postcode_or_town}` for formatted `text/markdown` results.
- Optional query filters: `fuel_type` (`E10`, `E5`, `B7_Standard`, `B7_Premium`, `B10`, `HVO`), `radius` (1-50 miles), `limit` (1-20).

## Structured JSON API
- API Catalog: `https://fuelfinder.vip/.well-known/api-catalog`
- OpenAPI 3.1 Spec: `https://fuelfinder.vip/openapi.json`
- Search Stations JSON: `GET https://fuelfinder.vip/api/search/M1+1AE/E10/5/10`
- Search EV Chargers JSON: `GET https://fuelfinder.vip/api/ev/search/M1+1AE/CCS/50/5/10`
- EV Hub Details JSON: `GET https://fuelfinder.vip/api/ev/site/{site_id}`
- Geocode Autocomplete JSON: `GET https://fuelfinder.vip/api/geocode/Manchester`
- Forecourt Details & 180-Day Price History JSON: `GET https://fuelfinder.vip/api/station/{node_id}?history_days=180`
- Health & Feed Freshness: `GET https://fuelfinder.vip/api/health/json`

## Model Context Protocol (MCP)
- AI Agents Hub: `https://fuelfinder.vip/ai`
- LLMs Index: `https://fuelfinder.vip/llms.txt`
- Server Card: `https://fuelfinder.vip/.well-known/mcp/server-card.json`
- Streamable HTTP Endpoint: `POST https://fuelfinder.vip/mcp` (`search_fuel_prices`, `get_forecourt_details`, `search_ev_chargers`, `get_ev_site_details`, `get_feed_health`)
