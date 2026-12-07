---
name: farm-operating-loan-stress-test
description: "Use when an agricultural loan officer is renewing a farm operating line and wants to stress the borrower's crop revenue. Reads futures prices for the borrower's crops, the interest rate path, season rainfall against normal at the farm, and satellite vegetation indices on key fields, then frames downside scenarios."
metadata:
  title: "Farm operating loan stress test"
  category: "agriculture"
  source: "https://alexandria.firecrawl.dev/tools/farm-operating-loan-stress-test"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/farm-operating-loan-stress-test](https://alexandria.firecrawl.dev/tools/farm-operating-loan-stress-test). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Farm operating loan stress test

For one borrower, their main crops and field locations. CME product ids and field polygons carry into later steps.

## 1. Price outlook

1. Find each crop's futures with @[CME Group · Product search](alexandria:cmegroup-com/fomc-rate-probabilities/product_search) and read @[CME Group · Futures settlements](alexandria:cmegroup-com/fomc-rate-probabilities/futures_settlements) for harvest months this year and next.

## 2. Interest cost

2. Read the bank prime rate with @[FRED · Series observations](alexandria:fred/series/observations) (series_id DPRIME, observation_start two years ago) to show how the line's cost moved.

## 3. Growing conditions

3. Read @[ACIS · Monthly climate history](alexandria:rcc-acis-org/weather-history/monthly_climate_history) for the farm since planting and compare with the same months in earlier years.
4. Read @[Earth Search · Vegetation indices](alexandria:earth-search-aws-element84-com/satellite-imagery/vegetation_indices) for two or three key fields for the latest clear scenes. Compare with the same weeks last year.

## Write the stress test

- **Base case:** harvest-month futures and current conditions.
- **Stress cases:** price down and yield down scenarios using the borrower's own acres and yields.
- **Conditions:** rainfall versus earlier years and NDVI versus last year.
- **Rate exposure:** prime rate path.
- **Covenants to watch:** what to request before renewal.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
