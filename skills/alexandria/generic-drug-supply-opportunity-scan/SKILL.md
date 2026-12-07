---
name: generic-drug-supply-opportunity-scan
description: "Use when a generics manufacturer, CDMO or pharma business-development lead is looking for molecules worth entering because supply is fragile. Lines up US and EU shortages for the same ingredient, counts how many labelers and approved applications remain, checks recent quality recalls, and ranks the molecules with the fewest reliable makers."
metadata:
  title: "Generic drug supply opportunity scan"
  category: "healthcare"
  source: "https://alexandria.firecrawl.dev/tools/generic-drug-supply-opportunity-scan"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/generic-drug-supply-opportunity-scan](https://alexandria.firecrawl.dev/tools/generic-drug-supply-opportunity-scan). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Generic drug supply opportunity scan

Starts from shortage lists on both sides of the Atlantic and ends with a short list of molecules where a new entrant could matter.

## 1. What is short, and where

1. List current entries with @[FDA · Drug shortages](alexandria:fda-gov/records/drug_shortages) (status Current). Keep the generic name, presentation, therapeutic category and the companies named.
2. For each generic name, check @[EMA · EMA shortages](alexandria:ema-europa-eu/records/shortages) (query the INN). A molecule short in both the US and EU points to an upstream ingredient problem, not one plant.

## 2. How thin the supply base is

3. Count active US listings with @[FDA · NDC directory](alexandria:fda-gov/records/drug_ndc) (query generic_name): distinct labelers, dosage forms and marketing categories.
4. Read the approval picture with @[FDA · Drug applications](alexandria:fda-gov/records/drug_applications): how many ANDA holders exist and which submissions are recent versus discontinued.
5. Look for quality exits with @[FDA · Drug recalls](alexandria:fda-gov/records/drug_recalls) (query the generic name, last 24 months): recall class, reason and recalling firm. A recall by one of very few labelers is the strongest signal.

## 3. Is the EU market open

6. Confirm EU authorisation status and holders with @[EMA · Medicines](alexandria:ema-europa-eu/records/medicines) where the product is centrally authorised.

## Write the opportunity list

- **Shortlist:** molecule, US status, EU status, active labelers, ANDA holders, recent recalls.
- **Why now:** the dated shortage and recall records that make the case.
- **Caveats:** shortages caused by demand spikes rather than supply, which may close on their own.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
