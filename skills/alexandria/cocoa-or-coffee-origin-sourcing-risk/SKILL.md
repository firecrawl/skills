---
name: cocoa-or-coffee-origin-sourcing-risk
description: "Use when a chocolate, coffee or food buyer is planning purchases from one origin country and wants the next quarter's risk in one view. Combines fund positioning in the futures market, rainfall against normal in the growing region, the origin currency, and shipping options from the origin port, returning a sourcing risk brief with timing suggestions."
metadata:
  title: "Cocoa or coffee origin sourcing risk"
  category: "agriculture"
  source: "https://alexandria.firecrawl.dev/tools/cocoa-or-coffee-origin-sourcing-risk"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/cocoa-or-coffee-origin-sourcing-risk](https://alexandria.firecrawl.dev/tools/cocoa-or-coffee-origin-sourcing-risk). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Cocoa or coffee origin sourcing risk

For one commodity and one origin (for example cocoa from Cote d'Ivoire, arabica from Brazil). Region coordinates and the port code set in step 1 are reused throughout.

## 1. Market positioning

1. Find the contract code with @[CFTC · Disaggregated report, futures only](alexandria:cftc/disaggregated/futures-only) (`commodity_name` COCOA or COFFEE on the latest report date; if more than one market comes back, pick the one in `market_and_exchange_names` that matches the product being bought, such as `COFFEE C - ICE FUTURES U.S.` for arabica, and carry its `cftc_contract_market_code`), then read the last twelve weeks for that code. Note managed-money net and producer/merchant hedging; producers hedging less often signals they expect higher prices.

## 2. Growing conditions

2. Pick two or three points in the main growing belt and read the last 24 months with @[NASA POWER · Monthly history](alexandria:power-larc-nasa-gov/weather-history/monthly_history). Compare the current and coming critical months with @[NASA POWER · Climate normals](alexandria:power-larc-nasa-gov/weather-history/climate_normals).
3. Read root-zone wetness for the last 90 days with @[NASA POWER · Soil moisture](alexandria:power-larc-nasa-gov/weather-history/soil_moisture).

## 3. Currency and shipping

4. Read the origin currency against USD and EUR with @[XE · Rate history](alexandria:xe-com/exchange-rates/rate_history) (range 1Y). A weakening origin currency can loosen farmgate supply.
5. Find the origin and destination ports with @[MSC · List ports](alexandria:msc-com/shipment-tracking/list_ports) and list sailings for the next month with @[MSC · Search sailing schedule](alexandria:msc-com/shipment-tracking/search_sailing_schedule). Check @[MSC · List advisories](alexandria:msc-com/shipment-tracking/list_advisories) for surcharges or congestion.

## Write the sourcing brief

- **Positioning:** fund and producer stance with trend.
- **Crop weather:** rainfall and soil moisture versus normal by month.
- **Currency:** one-year range and direction.
- **Logistics:** next sailings, transit times, advisories.
- **Timing:** buy forward, buy spot or split, with reasons. Not trading advice.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
