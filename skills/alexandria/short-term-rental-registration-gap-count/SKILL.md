---
name: short-term-rental-registration-gap-count
description: "Use when a city housing policy analyst is estimating how many short-term rentals operate without registering. Counts active Vrbo listings in the city, pulls the official registration counts from the city or state open-data portal, and adds Census housing units for scale. Produces a gap estimate by area with the method spelled out."
metadata:
  title: "Short-term rental registration gap count"
  category: "real-estate"
  source: "https://alexandria.firecrawl.dev/tools/short-term-rental-registration-gap-count"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/short-term-rental-registration-gap-count](https://alexandria.firecrawl.dev/tools/short-term-rental-registration-gap-count). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Short-term rental registration gap count

For the city name and its open-data portal.

## 1. What is listed

1. Resolve the city and its neighbourhoods with @[Vrbo · Locations](alexandria:vrbo-com/vacation-rentals/locations).
2. Run @[Vrbo · Search](alexandria:vrbo-com/vacation-rentals/search) for each region for a near-term weekend and page through results. Count unique listings and note property types.

## 2. What is registered

3. Find the registry with @[Socrata · Search datasets](alexandria:socrata-com/open-data/search_datasets) (query short term rental registrations, `domain` the portal).
4. Read its fields with @[Socrata · Describe dataset](alexandria:socrata-com/open-data/describe_dataset), then count active registrations by area with @[Socrata · Query dataset](alexandria:socrata-com/open-data/query_dataset) (`select` count, `group` by neighbourhood or ZIP).

## 3. Scale

5. Read @[Census · Data](alexandria:census-gov/census/data) (acs/acs5) for total housing units by ZIP.

## Write the estimate

- **Area table:** listings counted, registrations, gap, gap as a share of housing units.
- **Method:** dates searched, how duplicates were removed, and that one platform is a floor not a ceiling.
- **Caveats:** listings that are hotels or exempt types, and areas where Vrbo and registry boundaries differ.
- **Sources:** cite each count to its capability and date. Say what could not be found rather than guessing.
