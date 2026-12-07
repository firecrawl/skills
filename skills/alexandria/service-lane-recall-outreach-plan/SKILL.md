---
name: service-lane-recall-outreach-plan
description: "Use when a dealership service director is planning recall outreach to fill shop capacity. Reads open recall campaigns for the brand's recent model years with their remedies, owner complaint volume by component, and nearby same-brand dealers competing for the same owners, then prioritises campaigns and outreach areas."
metadata:
  title: "Service lane recall outreach plan"
  category: "automotive"
  source: "https://alexandria.firecrawl.dev/tools/service-lane-recall-outreach-plan"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/service-lane-recall-outreach-plan](https://alexandria.firecrawl.dev/tools/service-lane-recall-outreach-plan). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Service lane recall outreach plan

For one brand and the last eight model years. Model names carry into every NHTSA read.

## 1. Open campaigns

1. List models per year with @[NHTSA vPIC · List models](alexandria:vpic-nhtsa-dot-gov/vehicles/list_models) for the make.
2. Read @[NHTSA · Vehicle recalls](alexandria:nhtsa-gov/recalls/vehicle_recalls) for each year and model. For each campaign read @[NHTSA · Recall campaign](alexandria:nhtsa-gov/recalls/recall_campaign) for remedy, parts availability notes and risk.

## 2. Customer pain

3. Read @[NHTSA · Vehicle complaints](alexandria:nhtsa-gov/recalls/vehicle_complaints) for the highest-volume models. Complaints on the recalled component show owners likely to respond.

## 3. Competition for the same owners

4. For Nissan stores, list nearby dealers with @[Nissan USA · Nearby dealers](alexandria:nissanusa-com/vehicles/nearby_dealers) (your coordinates, radius 40) to see who else can do the work and where owners are closer to you.

## Write the outreach plan

- **Campaign priority:** campaign, models, remedy, owner pain, safety risk.
- **Capacity:** labour type per campaign for scheduling.
- **Target areas:** zones closer to you than to rival stores.
- **Message:** what to tell owners per campaign.
- **Unknowns:** owner counts per VIN in your area are not in these sources; use your DMS.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
