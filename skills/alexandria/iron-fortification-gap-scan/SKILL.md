---
name: iron-fortification-gap-scan
description: "Use when a food fortification program manager or public health nutritionist decides which staple foods to target for iron fortification. Compares anaemia prevalence across countries from WHO, ranks iron content of common staples in food composition tables from the US, Australia and Canada, and gathers trial evidence, producing a sourced shortlist of vehicles and countries."
metadata:
  title: "Iron fortification gap scan"
  category: "healthcare"
  source: "https://alexandria.firecrawl.dev/tools/iron-fortification-gap-scan"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/iron-fortification-gap-scan](https://alexandria.firecrawl.dev/tools/iron-fortification-gap-scan). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Iron fortification gap scan

For a set of countries and the staple foods people there eat most. Need comes from anaemia data; vehicle choice comes from what the staple already contains.

## 1. Where need is

1. Find anaemia indicators with @[WHO GHO · Indicators](alexandria:who-int/indicators/indicators) (query anaemia women reproductive age, anaemia children).
2. Pull the latest values with @[WHO GHO · Data](alexandria:who-int/indicators/data) (spatial_dims ISO3). Rank countries.

## 2. What staples carry now

3. Rank foods by iron with @[USDA FoodData Central · Search foods by nutrient](alexandria:fdc-nal-usda-gov/foods/search_foods_by_nutrient) (nutrient_id for iron from @[USDA FoodData Central · List nutrients](alexandria:fdc-nal-usda-gov/foods/list_nutrients)) and read staples such as wheat flour, maize flour and rice with @[USDA FoodData Central · Get food](alexandria:fdc-nal-usda-gov/foods/get_food), comparing fortified and unfortified entries.
4. Cross-check with @[AFCD · Foods by nutrient](alexandria:afcd-foodstandards-gov-au/foods/foods_by_nutrient) (nutrient_id FE) and @[Canadian Nutrient File · Search foods by nutrient](alexandria:food-nutrition-canada-ca/foods/search_foods_by_nutrient). Differences between fortified and plain entries show how much iron fortification adds.

## 3. Evidence

5. Search @[PubMed · Search](alexandria:pubmed-ncbi-nlm-nih-gov/publications/search) (iron fortification plus vehicle plus anaemia, randomized or systematic review) and read with @[PubMed · Article](alexandria:pubmed-ncbi-nlm-nih-gov/publications/article) for effect and iron compound used.

## Write the shortlist

- **Country table:** anaemia prevalence by group and year.
- **Vehicle table:** staple, iron per 100 g plain versus fortified, by database.
- **Evidence:** vehicle, compound, effect, PMID.
- **Recommendation:** top vehicles per country with reasons from cited data.
- **Sources:** WHO codes, fdc_ids, AFCD and CNF codes, PMIDs. Say that national consumption data is not in these sources and what could not be found.
