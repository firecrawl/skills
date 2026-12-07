---
name: vineyard-harvest-timing-and-smoke-risk
description: "Use when, late in the season, a winemaker, vineyard manager or grape buyer must time harvest around ripeness and wildfire smoke risk. Tracks season-to-date heat against normal, reads canopy vigour by block from satellite, checks wildfire risk and active fire-weather alerts, and turns them into a pick-order plan."
metadata:
  title: "Vineyard harvest timing and smoke risk"
  category: "agriculture"
  source: "https://alexandria.firecrawl.dev/tools/vineyard-harvest-timing-and-smoke-risk"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/vineyard-harvest-timing-and-smoke-risk](https://alexandria.firecrawl.dev/tools/vineyard-harvest-timing-and-smoke-risk). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Vineyard harvest timing and smoke risk

For one vineyard with block polygons. Block geometries carry through every step.

## 1. Ripening pace

1. Read growing degree days since budbreak with @[ACIS · Daily weather history](alexandria:rcc-acis-org/weather-history/daily_weather_history) (gdd_base_f 50) and compare the season with prior years using @[ACIS · Monthly climate history](alexandria:rcc-acis-org/weather-history/monthly_climate_history). An ahead-of-normal season brings harvest forward.

## 2. Block differences

2. Find recent clear scenes with @[Earth Search · Search scenes](alexandria:earth-search-aws-element84-com/satellite-imagery/search_scenes) and read @[Earth Search · Vegetation indices](alexandria:earth-search-aws-element84-com/satellite-imagery/vegetation_indices) per block. Lower vigour blocks often ripen sooner and carry less canopy shade.

## 3. Smoke and heat threat

3. Read structural wildfire exposure for the vineyard with @[Wildfire Risk to Communities · Wildfire risk for geometry](alexandria:wildfirerisk-org/wildfire-risk/wildfire_risk_for_geometry).
4. Check @[National Weather Service · Alerts active](alexandria:api-weather-gov/weather/alerts_active) (buffer_km 5) for red flag and heat alerts, then read @[National Weather Service · Forecast daily](alexandria:api-weather-gov/weather/forecast_daily) for the next seven days: heat spikes, wind and minimum humidity.

## Write the pick plan

- **Season pace:** GDD to date versus normal.
- **Block order:** blocks ranked by vigour and expected ripeness, with index values.
- **Threat window:** dates with fire-weather or heat risk.
- **Plan:** which blocks to pick before the threat window and which can hang, with lab sampling dates to confirm.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
