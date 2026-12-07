---
name: hurricane-gulf-coast-fuel-supply-risk
description: "Use when an active Atlantic storm threatens the US Gulf Coast and a fuel trader, distributor or fleet manager needs to know what it could do to gasoline and diesel supply. Maps the forecast track, then reads Gulf Coast refinery runs, inventories and spot prices plus fund positioning, and returns a supply-risk brief with the exposed numbers."
metadata:
  title: "Hurricane Gulf Coast fuel supply risk"
  category: "energy"
  source: "https://alexandria.firecrawl.dev/tools/hurricane-gulf-coast-fuel-supply-risk"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/hurricane-gulf-coast-fuel-supply-risk](https://alexandria.firecrawl.dev/tools/hurricane-gulf-coast-fuel-supply-risk). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Hurricane Gulf Coast fuel supply risk

Starts from the storm and ends with how much refining and inventory sits in its path.

## 1. Where the storm is going

1. List active systems with @[National Hurricane Center · Active storms](alexandria:nhc-noaa-gov/weather/active_storms) (basin atlantic) and pick the Gulf threat.
2. Read the latest forecast advisory and wind-speed probabilities with @[National Hurricane Center · Storm advisory](alexandria:nhc-noaa-gov/weather/storm_advisory). Note landfall window, intensity and the coastal points with the highest hurricane-force probabilities.

## 2. What sits in the path

3. Find refinery utilisation and weekly stocks routes with @[EIA · Routes](alexandria:eia-gov/energy-data/routes) under `petroleum`. Pull Gulf Coast (PADD 3) refinery utilisation and gasoline and distillate stocks with @[EIA · Route data](alexandria:eia-gov/energy-data/data) (weekly, last eight weeks). Low stocks going in mean less buffer.
4. Pull Gulf Coast gasoline and diesel spot prices from the spot price route for the last month. Compare with New York Harbor to see whether the market has started pricing the risk.

## 3. How the market is positioned

5. Find the RBOB and heating oil (NY Harbor ULSD) contract codes with @[CFTC · Disaggregated report, futures only](alexandria:cftc/disaggregated/futures-only) (`$where` `market_and_exchange_names like 'GASOLINE RBOB%' OR market_and_exchange_names like '%ULSD%'` on a recent report date, reading `cftc_contract_market_code`), then read managed-money positions for each code over the last four reports.

## Write the risk brief

- **Storm:** landfall window, intensity, highest-probability coastal points, advisory time.
- **Exposure:** PADD 3 utilisation, stocks versus the prior four weeks, spot spreads.
- **Positioning:** fund net length and direction.
- **Scenarios:** brief outage versus extended shutdown, described from the data, without inventing volumes.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
