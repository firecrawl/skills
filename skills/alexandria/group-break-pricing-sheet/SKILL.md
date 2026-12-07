---
name: group-break-pricing-sheet
description: "Use when a sports card shop owner or breaker is pricing spots in a group break. Reads current group break listings and the sealed box price, values of the main chase cards in the set from the price guide, and recent resale prices, then builds a spot-pricing sheet by team."
metadata:
  title: "Group break pricing sheet"
  category: "sports"
  source: "https://alexandria.firecrawl.dev/tools/group-break-pricing-sheet"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/group-break-pricing-sheet](https://alexandria.firecrawl.dev/tools/group-break-pricing-sheet). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Group break pricing sheet

For one product you plan to break. The product slug from step 1 carries into related reads.

## 1. Product cost

1. Read @[Steel City Collectibles · List group breaks](alexandria:steelcitycollectibles-com/products/list_group_breaks) for breaks of the same product and their spot prices.
2. Read @[Steel City Collectibles · Get product](alexandria:steelcitycollectibles-com/products/get_product) for the sealed box or case price and checklist notes, then @[Steel City Collectibles · Related products](alexandria:steelcitycollectibles-com/products/related_products) for other configurations.

## 2. What the hits are worth

3. Open the set in the PSA price guide and read @[PSA · Values](alexandria:psacard-com/collectibles/values) (url) for the main rookies and chase cards by grade.
4. For cards traded on StockX, find them with @[StockX · Search products](alexandria:stockx-com/products/search_products) and read @[StockX · Get sales](alexandria:stockx-com/products/get_sales) for recent sale prices.

## 3. Price the spots

5. Group chase cards by team. Teams holding the top rookies carry most of the value; the rest share the remainder.

## Write the pricing sheet

- **Cost basis:** box or case price and your margin target.
- **Team table:** chase cards per team, their values, suggested spot price.
- **Comparison:** your prices versus other breakers' spots.
- **Unknowns:** pull rates and checklist odds are not in these sources.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
