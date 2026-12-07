---
name: game-day-heat-and-storm-ops-plan
description: "Use when a stadium operations director is planning staffing and safety for an upcoming home game. Reads the home schedule, the hourly forecast and active alerts at the venue, the climate normal for the date, and parking demand around the venue, then writes a game-day weather and logistics plan."
metadata:
  title: "Game-day heat and storm ops plan"
  category: "sports"
  source: "https://alexandria.firecrawl.dev/tools/game-day-heat-and-storm-ops-plan"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/game-day-heat-and-storm-ops-plan](https://alexandria.firecrawl.dev/tools/game-day-heat-and-storm-ops-plan). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Game-day heat and storm ops plan

For one home game in the next week. Stadium coordinates are a GeoJSON Point used in every weather call.

## 1. The game

1. Read @[ESPN · Team schedule](alexandria:espn-com/sports-data/team_schedule) for the home team to confirm date and start time.

## 2. Weather

2. Read @[National Weather Service · Forecast hourly](alexandria:api-weather-gov/weather/forecast_hourly) at the stadium from gates open to two hours after the end. Note temperature, humidity, wind and thunderstorm chance by hour.
3. Read @[National Weather Service · Alerts active](alexandria:api-weather-gov/weather/alerts_active) for the stadium with a 50 km buffer.
4. Read @[NASA POWER · Climate normals](alexandria:power-larc-nasa-gov/weather-history/climate_normals) for the month to say whether the forecast is unusual.

## 3. Arrivals and parking

5. Find the venue with @[SpotHero · Search destinations](alexandria:spothero-com/parking/search_destinations) and read @[SpotHero · Destination events](alexandria:spothero-com/parking/destination_events) for the game. Then read @[SpotHero · Search parking](alexandria:spothero-com/parking/search_parking) around the venue for game hours to see how many spots remain and at what price.

## Write the ops plan

- **Weather timeline:** hourly risk from gates to egress.
- **Triggers:** heat, lightning and wind thresholds from your own policy and when the forecast crosses them.
- **Staffing:** cooling, medical and shelter needs.
- **Parking:** remaining inventory and price level; whether to push transit.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
