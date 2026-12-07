---
name: feedlot-placement-margin-check
description: "Use when a feedlot cattle buyer is deciding whether to place feeder cattle now. Reads feeder and live cattle futures for the placement and finish months, corn futures for feed cost, fund positioning in cattle, and pasture conditions in cow-calf regions that drive feeder supply, then lays out the margin inputs."
metadata:
  title: "Feedlot placement margin check"
  category: "agriculture"
  source: "https://alexandria.firecrawl.dev/tools/feedlot-placement-margin-check"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/feedlot-placement-margin-check](https://alexandria.firecrawl.dev/tools/feedlot-placement-margin-check). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Feedlot placement margin check

For one placement month and expected finish month. CME product ids from step 1 carry into every settlement read.

## 1. Cattle prices

1. Find feeder cattle and live cattle futures with @[CME Group · Product search](alexandria:cmegroup-com/fomc-rate-probabilities/product_search) and read @[CME Group · Futures settlements](alexandria:cmegroup-com/fomc-rate-probabilities/futures_settlements) for the placement and finish months.

## 2. Feed cost

2. Read corn futures settlements for the months the cattle will be on feed with @[CME Group · Futures settlements](alexandria:cmegroup-com/fomc-rate-probabilities/futures_settlements).

## 3. Positioning

3. Find the feeder and live cattle codes with @[CFTC · Disaggregated report, futures only](alexandria:cftc/disaggregated/futures-only) (`commodity_name` FEEDER CATTLE and LIVE CATTLE, reading `cftc_contract_market_code`) and read managed money for each code over the last eight weeks.

## 4. Supply coming

4. For two or three cow-calf regions you buy from, read @[NASA POWER · Monthly history](alexandria:power-larc-nasa-gov/weather-history/monthly_history) for rainfall and compare with @[NASA POWER · Climate normals](alexandria:power-larc-nasa-gov/weather-history/climate_normals). Dry pasture pushes calves to market early.

## Write the margin check

- **Inputs:** feeder price at placement, live cattle at finish, corn for the feeding period.
- **Spread:** live minus feeder per hundredweight; plug in your own weights, conversion and yardage.
- **Funds:** crowded long or short.
- **Supply:** pasture rainfall versus normal.
- Not trading advice.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
