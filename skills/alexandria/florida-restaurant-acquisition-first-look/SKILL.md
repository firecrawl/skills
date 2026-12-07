---
name: florida-restaurant-acquisition-first-look
description: "Use when a restaurant business broker or multi-unit operator is taking a first look at buying a Florida restaurant. Reads the rating trend and recent Maps reviews, confirms the DBPR food service licence, its status and any published complaints, and pulls Census income and population for the ZIP. Produces a one-page first look with questions for the seller."
metadata:
  title: "Florida restaurant acquisition first look"
  category: "restaurants"
  source: "https://alexandria.firecrawl.dev/tools/florida-restaurant-acquisition-first-look"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/florida-restaurant-acquisition-first-look](https://alexandria.firecrawl.dev/tools/florida-restaurant-acquisition-first-look). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Florida restaurant acquisition first look

For the restaurant's name, city and ZIP.

## 1. How guests see it

1. Find the restaurant with @[Maps · Business search](alexandria:firecrawl-maps/businesses/search) and read @[Maps · Rating trend](alexandria:firecrawl-maps/businesses/rating_trend): a steady decline before a sale is a question for the seller.
2. Read @[Maps · Reviews](alexandria:firecrawl-maps/businesses/reviews) (newest) and tag the repeated themes.

## 2. Licence and record

3. Search @[Florida DBPR · Search licenses](alexandria:myfloridalicense-com/licenses/search_licenses) by `org_name` and `city`. Keep food service and retail beverage licences with status and expiry.
4. Read @[Florida DBPR · Get license detail](alexandria:myfloridalicense-com/licenses/get_license_detail) for each and @[Florida DBPR · License complaints](alexandria:myfloridalicense-com/licenses/get_license_complaints) for published complaints or discipline.

## 3. The trade area

5. Read @[Census · Data](alexandria:census-gov/census/data) (acs/acs5) for the ZIP: population, median household income and median age, plus the same for the county as a baseline.

## Write the first look

- **Snapshot:** rating, trend direction, review themes.
- **Licences:** type, number, status, expiry, any complaints, and whether a beverage licence exists (it affects value).
- **Trade area:** ZIP against county on population, income and age.
- **Questions for the seller:** three to five, each tied to a finding.
- **Sources:** cite each fact to its capability and date. Financials are not public; say what could not be found.
