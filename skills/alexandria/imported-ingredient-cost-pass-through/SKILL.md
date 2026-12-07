---
name: imported-ingredient-cost-pass-through
description: "Use when a food manufacturer's procurement manager is deciding how much of an imported ingredient's cost rise to pass on. Reads consumer and import price indexes for the category, the supplier currency against the dollar, ocean sailing options and transit times from origin, then frames the pass-through decision."
metadata:
  title: "Imported ingredient cost pass-through"
  category: "agriculture"
  source: "https://alexandria.firecrawl.dev/tools/imported-ingredient-cost-pass-through"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/imported-ingredient-cost-pass-through](https://alexandria.firecrawl.dev/tools/imported-ingredient-cost-pass-through). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Imported ingredient cost pass-through

For one ingredient, its origin country and port. Series ids from steps 1 and 2 carry into observation reads.

## 1. What shoppers already pay

1. Find the closest CPI item with @[BLS · Bls series search](alexandria:bls-gov/economic-statistics/bls_series_search) (survey cu) and read @[BLS · Bls series](alexandria:bls-gov/economic-statistics/bls_series) for the last 24 months.

## 2. What importers pay

2. Find the matching import price index with @[FRED · Series search](alexandria:fred/series/search) (search_text) and read it with @[FRED · Series observations](alexandria:fred/series/observations) (series_id, observation_start for the last 24 months, frequency m).

## 3. Currency

3. Read @[XE · Rate history](alexandria:xe-com/exchange-rates/rate_history) for the supplier's currency against USD over the last year.

## 4. Getting it here

4. Find origin and destination ports with @[MSC · List ports](alexandria:msc-com/shipment-tracking/list_ports) and read @[MSC · Search sailing schedule](alexandria:msc-com/shipment-tracking/search_sailing_schedule) for the next sailings and transit times.
5. Read @[MSC · List advisories](alexandria:msc-com/shipment-tracking/list_advisories) for surcharges or disruptions on the lane.

## Write the pass-through note

- **Costs:** import index change, currency move, lane disruptions.
- **Shelf:** CPI change for the category.
- **Gap:** whether retail prices have caught up with import costs.
- **Options:** pass through, absorb or reformulate, with the evidence for each.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
