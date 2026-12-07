---
name: fleet-recall-and-complaint-sweep
description: "Use when a fleet manager wants a quarterly safety sweep of every vehicle in the fleet. Decodes VINs in bulk, lists open recall campaigns and remedies by model, reads owner complaints that point to problems not yet recalled, and pulls crash ratings, then builds a shop schedule and watch list."
metadata:
  title: "Fleet recall and complaint sweep"
  category: "automotive"
  source: "https://alexandria.firecrawl.dev/tools/fleet-recall-and-complaint-sweep"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/fleet-recall-and-complaint-sweep](https://alexandria.firecrawl.dev/tools/fleet-recall-and-complaint-sweep). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Fleet recall and complaint sweep

For the fleet VIN list. Decoded year, make and model carry into every NHTSA read.

## 1. What is in the fleet

1. Decode VINs with @[NHTSA vPIC · Decode vin batch](alexandria:vpic-nhtsa-dot-gov/vehicles/decode_vin_batch) (up to 50 per call). Group units by year, make and model.

## 2. Recalls

2. For each group, read @[NHTSA · Vehicle recalls](alexandria:nhtsa-gov/recalls/vehicle_recalls). For each campaign read @[NHTSA · Recall campaign](alexandria:nhtsa-gov/recalls/recall_campaign) for the component, risk and remedy.

## 3. Problems not yet recalled

3. Read @[NHTSA · Vehicle complaints](alexandria:nhtsa-gov/recalls/vehicle_complaints) for each group. Count complaints by component and flag crashes, fires or injuries.

## 4. Crash protection

4. Read @[NHTSA · Safety ratings](alexandria:nhtsa-gov/recalls/safety_ratings) for each group to note overall and rollover ratings for driver safety policy.

## Write the sweep

- **Shop schedule:** units with open recalls, campaign, remedy.
- **Watch list:** components with clusters of complaints and no recall.
- **Ratings:** groups below your policy minimum.
- **Unknowns:** whether each VIN's recall was already done is not in these sources; check with the dealer.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
