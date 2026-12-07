---
name: dealership-acquisition-market-screen
description: "Use when a dealer group's corporate development director is screening a franchised dealership for acquisition. Reads same-brand dealer density around the target, the target's inventory depth, county population, income and unemployment, and customer review ratings and trend, then frames the market's strengths and risks."
metadata:
  title: "Dealership acquisition market screen"
  category: "automotive"
  source: "https://alexandria.firecrawl.dev/tools/dealership-acquisition-market-screen"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/dealership-acquisition-market-screen](https://alexandria.firecrawl.dev/tools/dealership-acquisition-market-screen). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Dealership acquisition market screen

For one target store. The target's coordinates and county carry into every step.

## 1. Brand coverage

1. For Nissan stores, list dealers within 50 miles with @[Nissan USA · Search dealers](alexandria:nissanusa-com/vehicles/search_dealers). Note distance between same-brand points.
2. Read the target's inventory with @[Nissan USA · List dealer inventory](alexandria:nissanusa-com/vehicles/list_dealer_inventory) (dealer_id) for new and used counts.

## 2. The market

3. Read population, households and median household income for the county with @[Census Bureau · Data](alexandria:census-gov/census/data) (acs/acs5, B01003_001E, B11001_001E, B19013_001E).
4. Read the county unemployment rate over three years with @[BLS · Bls unemployment rate](alexandria:bls-gov/economic-statistics/bls_unemployment_rate).

## 3. Reputation

5. Find the target with @[Maps · Search](alexandria:firecrawl-maps/businesses/search), read @[Maps · Rating trend](alexandria:firecrawl-maps/businesses/rating_trend) and recent @[Maps · Reviews](alexandria:firecrawl-maps/businesses/reviews). Separate sales and service complaints.

## Write the screen

- **Coverage:** same-brand stores nearby and the target's open area.
- **Market:** population, income, unemployment trend.
- **Store:** inventory depth and review trend.
- **Questions for diligence:** what the data cannot answer (sales volume, franchise terms, real estate).
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
