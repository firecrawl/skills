---
name: fleet-ev-transition-fit-check
description: "Use when a fleet manager for a delivery, field-service or municipal fleet is deciding whether to replace part of the fleet with electric vehicles at one depot. Prices commercial electricity in the state, maps public chargers near the depot, checks safety ratings and recalls for candidate EVs, and prices used EVs available now, returning a go, pilot or wait call."
metadata:
  title: "Fleet EV transition fit check"
  category: "automotive"
  source: "https://alexandria.firecrawl.dev/tools/fleet-ev-transition-fit-check"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/fleet-ev-transition-fit-check](https://alexandria.firecrawl.dev/tools/fleet-ev-transition-fit-check). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Fleet EV transition fit check

For one depot and one vehicle class. The EV case rests on local electricity cost, chargers within reach for top-ups, and models that are safe and actually purchasable.

## 1. Price the energy

1. Pull @[EIA · Data](alexandria:eia-gov/energy-data/data) on route electricity/retail-sales, monthly, data column price, facet stateid for the depot's state and sectorid COM, last 24 months. Note level and trend in cents per kWh.

## 2. Map public charging

2. Geocode the depot with @[OpenStreetMap · Geocode](alexandria:openstreetmap-org/places/geocode).
3. Search @[OpenStreetMap · Search elements](alexandria:openstreetmap-org/places/search_elements) with tags amenity=charging_station around the depot (for example 10 km). Read socket and capacity tags where present to separate fast DC from slow AC.

## 3. Vet the models

4. For each candidate EV, read @[NHTSA · Safety ratings](alexandria:nhtsa-gov/recalls/safety_ratings) and @[NHTSA · Vehicle recalls](alexandria:nhtsa-gov/recalls/vehicle_recalls), and scan @[NHTSA · Vehicle complaints](alexandria:nhtsa-gov/recalls/vehicle_complaints) for battery, charging and loss-of-power complaints.

## 4. Price acquisition

5. Search @[Hertz Car Sales · Search inventory](alexandria:hertzcarsales-com/vehicles/search_inventory) with fuel_type electric near the depot ZIP for ex-rental EVs, a fast low-cost pilot source. Note price, mileage and count.

## Write the fit check

- **Energy:** commercial price and trend.
- **Charging:** public chargers within range, fast versus slow.
- **Models:** ratings, open recalls and complaint themes for each candidate.
- **Acquisition:** used EV availability and price.
- **Call:** go, pilot (how many, which model), or wait, with the deciding factor.
- **Caveats:** the user's duty cycle and depot charging plan decide final fit; OSM charger data is community-mapped.
- **Sources:** cite EIA periods, OSM element ids, NHTSA campaign numbers and VINs. Say what could not be found.
