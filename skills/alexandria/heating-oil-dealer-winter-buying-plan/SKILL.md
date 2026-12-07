---
name: heating-oil-dealer-winter-buying-plan
description: "Use when a heating oil or propane distributor is deciding how much winter supply to buy forward and when. Reads residential heating oil and propane prices, regional distillate stocks, how cold the service area normally gets and the coming forecast, and the heating oil futures curve, then frames the buying decision."
metadata:
  title: "Heating oil dealer winter buying plan"
  category: "energy"
  source: "https://alexandria.firecrawl.dev/tools/heating-oil-dealer-winter-buying-plan"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/heating-oil-dealer-winter-buying-plan](https://alexandria.firecrawl.dev/tools/heating-oil-dealer-winter-buying-plan). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Heating oil dealer winter buying plan

For one service area and the coming heating season. EIA facet codes from step 1 carry into later reads.

## 1. Retail and wholesale prices

1. Find the weekly heating oil and propane price route with @[EIA · Routes](alexandria:eia-gov/energy-data/routes) (path petroleum/pri) and the state codes with @[EIA · Facet values](alexandria:eia-gov/energy-data/facet_values).
2. Pull residential heating oil and propane prices for your state for this and last season with @[EIA · Data](alexandria:eia-gov/energy-data/data) (weekly).

## 2. Supply

3. Pull distillate stocks for your PADD from the weekly stocks route (petroleum/stoc) with @[EIA · Data](alexandria:eia-gov/energy-data/data), compared with the same weeks last year.

## 3. Demand

4. Read @[NASA POWER · Climate normals](alexandria:power-larc-nasa-gov/weather-history/climate_normals) (T2M) for the service area to see how cold each winter month normally is.
5. Read @[National Weather Service · Forecast daily](alexandria:api-weather-gov/weather/forecast_daily) for the next week and estimate heating degree days against 65F.

## 4. Forward prices

6. Find NY Harbor ULSD futures with @[CME Group · Product search](alexandria:cmegroup-com/fomc-rate-probabilities/product_search) and read @[CME Group · Futures settlements](alexandria:cmegroup-com/fomc-rate-probabilities/futures_settlements) for the winter months.

## Write the buying plan

- **Prices:** retail now versus last season; winter futures strip.
- **Supply:** regional stocks versus last year.
- **Demand:** normal winter cold and the near-term forecast.
- **Options:** buy forward now, layer purchases or wait, with the trade-offs. Not trading advice.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
