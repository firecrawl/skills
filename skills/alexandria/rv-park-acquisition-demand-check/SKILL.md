---
name: rv-park-acquisition-demand-check
description: "Use when an investor or operator is evaluating the purchase of an RV park or private campground. Reads the target's Campspot listing, site categories and amenities, samples availability and nightly rates across the season as an occupancy proxy, compares nearby Campspot and Hipcamp competitors, and checks climate and wildfire exposure. Produces a demand and risk memo."
metadata:
  title: "RV park acquisition demand check"
  category: "real-estate"
  source: "https://alexandria.firecrawl.dev/tools/rv-park-acquisition-demand-check"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/rv-park-acquisition-demand-check](https://alexandria.firecrawl.dev/tools/rv-park-acquisition-demand-check). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# RV park acquisition demand check

For the target park's name or Campspot URL. Seller numbers need checking against what the public booking calendar shows.

## 1. The target

1. Read @[Campspot · Get park](alexandria:campspot-com/campsite-listings/get_park): **campsite_categories**, **amenities**, **closed_dates**, location and **discounts**.
2. Sample @[Campspot · Get park availability](alexandria:campspot-com/campsite-listings/get_park_availability) for one weekend and one midweek stay in each month the park is open: **campsite_count** available, **average_price_per_night** and **failure_reasons**. Few sites free on future weekends signal strong demand.

## 2. Competition

3. Run @[Campspot · Search parks](alexandria:campspot-com/campsite-listings/search_parks) around the target (`latitude`, `longitude`, `max_radius_miles` 30) for the same dates; keep **starting_price**, **overall_rating** and **ratings_count**.
4. Run @[Hipcamp · Search lands](alexandria:hipcamp-com/campsite-listings/search_lands) at the same point for private-land competition: **bookings_count**, **recommends_percentage** and **available_campsites_count**.

## 3. Season and hazards

5. Read @[NASA POWER · Climate normals](alexandria:power-larc-nasa-gov/weather-history/climate_normals) at the park to explain the season length.
6. Read @[Wildfire Risk to Communities · Wildfire risk for geometry](alexandria:wildfirerisk-org/wildfire-risk/wildfire_risk_for_geometry) at the park for burn probability and exposure.

## Write the memo

- **Demand:** month-by-month sites available versus total and average nightly rate, weekend versus midweek.
- **Competition:** rivals with price, rating and booking signals.
- **Risk:** season length, wildfire class, rival supply.
- **Checks for the seller:** where observed availability conflicts with stated occupancy.
- **Sources:** cite each figure to its capability and query date. Availability is a proxy, not booked revenue; say what could not be found.
