---
name: destination-demand-pulse-for-a-tour-operator
description: "Use when a tour operator, travel agency or destination marketer is deciding which destinations to push for next season. Reads UN Tourism inbound arrivals by origin region, current search interest from the home market, State Department advisory levels and the destination currency's move against the dollar. Produces a ranked destination list with a tailwind or headwind per signal."
metadata:
  title: "Destination demand pulse for a tour operator"
  category: "travel"
  source: "https://alexandria.firecrawl.dev/tools/destination-demand-pulse-for-a-tour-operator"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/destination-demand-pulse-for-a-tour-operator](https://alexandria.firecrawl.dev/tools/destination-demand-pulse-for-a-tour-operator). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Destination demand pulse for a tour operator

For a shortlist of five to ten destination countries and the operator's home market (assumed US here). Official arrivals show the structural trend, search shows what is happening now, and the currency and advisory change what a trip feels like.

## 1. Structural demand

1. Find the arrivals indicator with @[UN Tourism · Indicators](alexandria:untourism-int/statistics/indicators) (`query` inbound arrivals) and take the **indicator_code** for overnight visitors by region of origin.
2. Pull it with @[UN Tourism · Data](alexandria:untourism-int/statistics/data) for the destinations (`countries`, `year_from` five years back, `partner` the Americas). Note the latest year, the change versus pre-pandemic and the **provisional** flag.

## 2. Current intent

3. Read @[Trends · Interest over time](alexandria:firecrawl-trends/trends/interest_over_time) for '<destination> vacation' terms (up to five at once, `geo` US, `time` today 5-y). Compare this year's peak with last year's.

## 3. Friction and value

4. Read @[State Department · Advisory](alexandria:travel-state-gov/travel-advisories/advisory) for each destination: **level** and **updated** date.
5. Read a year of USD to the local currency with @[XE · Rate history](alexandria:xe-com/exchange-rates/rate_history): a stronger dollar makes the destination cheaper for US travellers.

## Write the pulse

- **Table:** destination, latest arrivals and trend, search momentum, advisory level, currency move, overall signal.
- **Ranking:** push, hold or deprioritise, each with the strongest supporting signal.
- **Caveats:** arrival data lags by a year or more and may be provisional.
- **Sources:** cite each series to its capability and edition. Say what could not be found rather than guessing.
