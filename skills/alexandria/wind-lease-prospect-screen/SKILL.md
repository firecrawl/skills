---
name: wind-lease-prospect-screen
description: "Use when a wind developer's land agent is deciding which landowners to approach for lease options. Reads long-term wind speed at hub-relevant height, nearby substations and transmission lines from map data, wildfire hazard for the parcels, and any county GIS layers on zoning or setbacks, then ranks prospects."
metadata:
  title: "Wind lease prospect screen"
  category: "energy"
  source: "https://alexandria.firecrawl.dev/tools/wind-lease-prospect-screen"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/wind-lease-prospect-screen](https://alexandria.firecrawl.dev/tools/wind-lease-prospect-screen). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Wind lease prospect screen

For a short list of candidate parcels or a county. Parcel centroids and a bounding box carry into every step.

## 1. The wind

1. Read @[NASA POWER · Climate normals](alexandria:power-larc-nasa-gov/weather-history/climate_normals) (WS50M) for each parcel centroid. Note the annual and seasonal wind speed.

## 2. The grid

2. List substations in the area with @[OpenStreetMap · Search elements](alexandria:openstreetmap-org/places/search_elements) (tags power substation, bbox). Note voltage and operator.
3. List high-voltage lines with @[OpenStreetMap · Search elements](alexandria:openstreetmap-org/places/search_elements) (tags power line). Measure rough distance from each parcel to the nearest substation.

## 3. Hazards and rules

4. Read @[Wildfire Risk to Communities · Wildfire risk for geometry](alexandria:wildfirerisk-org/wildfire-risk/wildfire_risk_for_geometry) for each parcel.
5. Search for county or state layers on wind ordinances, setbacks or protected areas with @[ArcGIS · Search datasets](alexandria:arcgis-com/gis-layers/search_datasets), then check parcels with @[ArcGIS · Query layer](alexandria:arcgis-com/gis-layers/query_layer) (point).

## Write the prospect screen

- **Ranking:** parcel, wind speed, nearest substation and voltage, distance, wildfire class, rule conflicts.
- **Approach first:** strong wind, close grid, no conflicts.
- **Unknowns:** interconnection queue position and capacity are not in these sources.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
