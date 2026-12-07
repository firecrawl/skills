---
name: diesel-procurement-hedge-check
description: "Use when a fuel procurement manager for a trucking or delivery fleet is deciding whether to lock in diesel prices. Reads retail diesel by region, distillate inventories, the ULSD futures curve and fund positioning, then sets out whether the market looks tight and what locking in now would mean against the curve."
metadata:
  title: "Diesel procurement hedge check"
  category: "energy"
  source: "https://alexandria.firecrawl.dev/tools/diesel-procurement-hedge-check"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/diesel-procurement-hedge-check](https://alexandria.firecrawl.dev/tools/diesel-procurement-hedge-check). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Diesel procurement hedge check

For the fleet's fuelling regions. EIA area codes from step 1 carry into the stocks read.

## 1. Pump prices

1. Pull weekly retail diesel for the US and your PADD regions from route petroleum/pri/gnd with @[EIA · Data](alexandria:eia-gov/energy-data/data) (find area codes with @[EIA · Facet values](alexandria:eia-gov/energy-data/facet_values)). Compare with the same weeks last year.

## 2. Supply

2. Pull distillate stocks for the same regions from the weekly stocks route with @[EIA · Data](alexandria:eia-gov/energy-data/data) and compare with last year.

## 3. Forward prices

3. Find NY Harbor ULSD futures with @[CME Group · Product search](alexandria:cmegroup-com/fomc-rate-probabilities/product_search) and read @[CME Group · Futures settlements](alexandria:cmegroup-com/fomc-rate-probabilities/futures_settlements) for the next 12 months.
4. Read volume and open interest with @[CME Group · Futures volume](alexandria:cmegroup-com/fomc-rate-probabilities/futures_volume) to see where liquidity sits.

## 4. Positioning

5. Find the NY Harbor ULSD market code with @[CFTC · Disaggregated report, futures and options combined](alexandria:cftc/disaggregated/combined) (`$where` `market_and_exchange_names like '%ULSD%'` on a recent report date, reading `cftc_contract_market_code`) and read managed money positions for that code.

## Write the hedge check

- **Prices:** pump price by region versus last year; futures strip.
- **Supply:** distillate stocks versus last year.
- **Funds:** positioning direction.
- **Choices:** lock a share now, layer monthly or stay floating, with what each means against the curve. Not trading advice.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
