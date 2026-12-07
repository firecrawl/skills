---
name: campsite-booking-with-fallback-and-hazard-check
description: "Use when someone is planning a camping trip to a US public-land area and wants a site that is actually free on their dates, a private fallback, and a check for wildfire risk and active weather alerts. Chains Recreation.gov availability, Hipcamp quotes, wildfire risk and NWS alerts. Produces a booking plan with a backup."
metadata:
  title: "Campsite booking with fallback and hazard check"
  category: "travel"
  source: "https://alexandria.firecrawl.dev/tools/campsite-booking-with-fallback-and-hazard-check"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/campsite-booking-with-fallback-and-hazard-check](https://alexandria.firecrawl.dev/tools/campsite-booking-with-fallback-and-hazard-check). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Campsite booking with fallback and hazard check

For a destination (park or forest), dates, party size and equipment (tent, RV length). The campground's coordinates carry from step 2 into every later step.

## 1. Federal campgrounds

1. Resolve the destination with @[Recreation.gov · Suggest](alexandria:recreation-gov/camping-availability/suggest) to coordinates or an area id.
2. Search campgrounds with @[Recreation.gov · Search](alexandria:recreation-gov/camping-availability/search) near those coordinates for the dates: **campground_id**, **name**, coordinates, **rating**.
3. For the top three, read @[Recreation.gov · Campground availability](alexandria:recreation-gov/camping-availability/campground_availability) for the month: which **sites** are open for every night of the stay, and which are walk-up or not reservable.

## 2. Private fallback

4. Search nearby private land with @[Hipcamp · Search lands](alexandria:hipcamp-com/campsite-listings/search_lands) at the campground coordinates for the same dates and party: keep three **masked_id**s.
5. Quote each with @[Hipcamp · Land sites](alexandria:hipcamp-com/campsite-listings/land_sites): **available sites**, **nightly price**, **fees**, **total**.

## 3. Is it safe to go

6. Read wildfire risk at the chosen campground point with @[Wildfire Risk to Communities · Wildfire risk for geometry](alexandria:wildfirerisk-org/wildfire-risk/wildfire_risk_for_geometry): **burn probability** and the county's **percentile rank**.
7. Within a week of the trip, check @[National Weather Service · Alerts active](alexandria:api-weather-gov/weather/alerts_active) at the same point for red flag, flood or heat warnings.

## Write the plan

- **Primary:** campground, site numbers, nightly fee, booking window note.
- **Fallback:** Hipcamp land, total price, cancellation.
- **Hazards:** wildfire risk class and any active alerts, with what would trigger a switch.
- **Sources:** availability is a snapshot; cite capability and time. Say what could not be found.
