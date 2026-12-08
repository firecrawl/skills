---
name: national-park-trip-plan
description: "Use when someone is planning a visit to a US national park and wants to know what is open, where to camp, what to do and what the weather will bring. Reads the park's current alerts and closures, hikes and things to do, visitor centers and scheduled events from the National Park Service, campground availability on Recreation.gov for the dates, and the NWS forecast and active alerts for the park. Produces a day-by-day plan with a camping option and a closure and weather check."
metadata:
  title: "National park trip plan"
  category: "travel"
  source: "https://alexandria.firecrawl.dev/tools/national-park-trip-plan"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/national-park-trip-plan](https://alexandria.firecrawl.dev/tools/national-park-trip-plan). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# National park trip plan

For the park name, the dates, the party size and any interests (hikes, ranger programs, photography, accessible trails). Everything here is official public data read at call time; say when each item was read, and never promise a campsite or a permit that the data does not show as available.

## 1. The park

1. Find the park with @[National Park Service · Search national parks](alexandria:national-park-service/parks/search) (`q` the park name, or `stateCode`) and carry its four-letter `parkCode` (yose for Yosemite), its coordinates and its entrance fees and hours.

## 2. What is open and what to do

2. Read @[National Park Service · Park alerts and closures](alexandria:national-park-service/parks/alerts) for the `parkCode`. Closures, danger notices and road or trail restrictions come first in the plan.
3. Read @[National Park Service · Things to do and hikes](alexandria:national-park-service/parks/things-to-do) for the `parkCode`, with `q` set to the party's interest (hike, ranger, accessible). Keep duration, season and whether a reservation or fee is needed.
4. Read @[National Park Service · Park events](alexandria:national-park-service/parks/events) for the `parkCode` with `dateStart` and `dateEnd` set to the trip, for ranger programs and talks on those days.
5. Read @[National Park Service · Park visitor centers](alexandria:national-park-service/parks/visitor-centers) for the `parkCode` and note which are open on the trip dates.

## 3. Where to sleep

6. Read @[National Park Service · Park campgrounds](alexandria:national-park-service/parks/campgrounds) for the `parkCode`: sites, reservation rules and amenities.
7. Find bookable campgrounds with @[Recreation.gov · Search](alexandria:recreation-gov/camping-availability/search), `query` the park name with `start_date` and `end_date` for the stay and `sort` available. For the best two, read @[Recreation.gov · Campground availability](alexandria:recreation-gov/camping-availability/campground_availability) for each calendar month the stay touches (two calls when it crosses a month end) and keep the sites free on every night of the stay.

## 4. Weather

8. Build a GeoJSON Point from the park's coordinates (`[longitude, latitude]`) and read @[National Weather Service · Forecast daily](alexandria:api-weather-gov/weather/forecast_daily) for the days inside the forecast range. Dates beyond it get no forecast; say so.
9. Check @[National Weather Service · Alerts active](alexandria:api-weather-gov/weather/alerts_active) for the same point: heat, winter storm, flood or red flag alerts.

## Write the plan

- **Before you go:** alerts and closures, entrance fee, reservation or permit requirements, and weather alerts.
- **Day by day:** each day's hikes or activities with duration, the ranger events on that day, and the forecast high, low and rain.
- **Camping:** the campgrounds with sites free on every night, with a backup; if none are free, say so and name the nearest alternative from the search.
- **Visitor centers:** which to visit and their hours on the trip dates.
- **Sources:** cite each fact to its capability and the time it was read. Lodging inside the park, shuttle times and trail conditions not in an alert are not covered here; say what could not be found.
