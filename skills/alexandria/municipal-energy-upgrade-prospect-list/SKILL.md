---
name: municipal-energy-upgrade-prospect-list
description: "Use when an energy services company business developer is building a prospect list of cities and counties likely to fund efficiency or solar upgrades. Reads recent federal energy awards to local governments, open grant programmes they could apply for, local commercial electricity prices and population, then ranks prospects."
metadata:
  title: "Municipal energy upgrade prospect list"
  category: "energy"
  source: "https://alexandria.firecrawl.dev/tools/municipal-energy-upgrade-prospect-list"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/municipal-energy-upgrade-prospect-list](https://alexandria.firecrawl.dev/tools/municipal-energy-upgrade-prospect-list). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Municipal energy upgrade prospect list

For one state or region. Recipient names from step 1 carry into the ranking.

## 1. Who already got money

1. Search @[USAspending · Award search](alexandria:usaspending-gov/awards/award_search) for grants with keywords such as "energy efficiency" or "solar", place of performance in your state, last two fiscal years. List local government recipients and amounts.
2. Read @[USAspending · Award](alexandria:usaspending-gov/awards/award) for the largest to see the programme and period of performance.

## 2. What is open now

3. Search @[Grants.gov · Search](alexandria:grants-gov/opportunities/search) for energy efficiency and resilience programmes with eligibilities 01 (county) and 02 (city). Read @[Grants.gov · Detail](alexandria:grants-gov/opportunities/detail) for deadlines and match requirements.

## 3. Economics

4. Pull commercial electricity price for the state from the retail sales route with @[EIA · Data](alexandria:eia-gov/energy-data/data) (find facets with @[EIA · Facet values](alexandria:eia-gov/energy-data/facet_values)).
5. Read population for each prospect with @[Census Bureau · Data](alexandria:census-gov/census/data) (acs/acs5, B01003_001E).

## Write the prospect list

- **Prospects:** government, recent awards, open programmes it qualifies for, population.
- **Why now:** awards with spend-down deadlines and grants closing soon.
- **Pitch angle:** state power price and the programme to cite.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
