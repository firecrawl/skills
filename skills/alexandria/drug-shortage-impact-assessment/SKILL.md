---
name: drug-shortage-impact-assessment
description: "Use when a hospital pharmacy director or supply chain lead learns a drug is short and needs to plan. Reads the FDA shortage entry, finds alternative labelers and presentations, checks recalls at the affected manufacturer, compares the EU shortage picture and lists clinical trials that depend on the drug."
metadata:
  title: "Drug shortage impact assessment"
  category: "healthcare"
  source: "https://alexandria.firecrawl.dev/tools/drug-shortage-impact-assessment"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/drug-shortage-impact-assessment](https://alexandria.firecrawl.dev/tools/drug-shortage-impact-assessment). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Drug shortage impact assessment

For one generic drug. The FDA entry alone does not say how long it will last or what to switch to; recalls, other labelers and the EU picture do.

## 1. The shortage itself

1. Search @[FDA · Drug shortages](alexandria:fda-gov/records/drug_shortages) with generic_name. Keep status, affected presentations, the **company** names, therapeutic category and posting and update dates.

## 2. Why, and what else exists

2. Search @[FDA · Drug recalls](alexandria:fda-gov/records/drug_recalls) with each company from step 1 as recalling_firm over the last 18 months: a quality recall often explains a shortage and its likely length.
3. Search @[FDA · NDC directory](alexandria:fda-gov/records/drug_ndc) with the same generic_name: list every other **labeler**, dosage form, route and package that could substitute.
4. Check the label of the leading substitute with @[FDA · Drug labels](alexandria:fda-gov/records/drug_labels) for dosing or indication differences.

## 3. Is it global

5. Search @[EMA · EMA shortages](alexandria:ema-europa-eu/records/shortages) with the INN: a parallel EU shortage points to an upstream active-ingredient problem rather than one plant.

## 4. Who else depends on it

6. Search @[ClinicalTrials.gov · Trial search](alexandria:clinicaltrials-gov/clinical-trials/search) with the drug as intervention and status recruiting: trials at your sites may need protocol deviations.

## Write the assessment

- **Status:** what is short, since when, which presentations, likely cause.
- **Substitutes:** table of labeler, form, NDC and any label difference.
- **Global signal:** EU status and what it implies for duration.
- **Actions:** conservation, substitution and trial-team notices, most urgent first.
- **Sources:** cite each record id, NDC and NCT number. Say what could not be found.
