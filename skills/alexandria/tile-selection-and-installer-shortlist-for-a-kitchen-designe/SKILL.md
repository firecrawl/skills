---
name: tile-selection-and-installer-shortlist-for-a-kitchen-designe
description: "Use when a kitchen and bath designer is specifying tile for a client and needs price per square foot, local stock and a licensed installer. Searches Floor & Decor by finish and size, checks stock at the nearest store and buyer questions, then finds licensed California tile contractors and their Houzz portfolios. Produces a spec sheet with three tile options and three vetted installers."
metadata:
  title: "Tile selection and installer shortlist for a kitchen designer"
  category: "shopping"
  source: "https://alexandria.firecrawl.dev/tools/tile-selection-and-installer-shortlist-for-a-kitchen-designe"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/tile-selection-and-installer-shortlist-for-a-kitchen-designe](https://alexandria.firecrawl.dev/tools/tile-selection-and-installer-shortlist-for-a-kitchen-designe). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Tile selection and installer shortlist for a kitchen designer

For a design brief (look, size, finish, budget per square foot), square footage and the project ZIP. The installer step covers California licences.

## 1. Tile options in stock

1. Find the nearest store with @[Floor & Decor · Find stores](alexandria:flooranddecor-com/products/find_stores) and carry the store id.
2. Search with @[Floor & Decor · Search products](alexandria:flooranddecor-com/products/search_products) using `category`, `color`, `finish` and `size`. Keep ten candidates.
3. For the best five, read @[Floor & Decor · Get product](alexandria:flooranddecor-com/products/get_product) with the `store_id` for price per square foot, box coverage and local stock.
4. Read @[Floor & Decor · Product questions](alexandria:flooranddecor-com/products/product_questions) for each finalist and note answers about slip rating, wet-area use and variation between boxes.

## 2. Who installs it

5. List licensed tile contractors (classification C-54) near the ZIP with @[California CSLB · Find contractors by location](alexandria:cslb-ca-gov/licenses/find_contractors_by_location), then confirm status, bond and insurance with @[California CSLB · Get license](alexandria:cslb-ca-gov/licenses/get_license).
6. For contractors who also appear on Houzz, read @[Houzz · Profile](alexandria:houzz-com/professionals/profile) for review aggregate and service area.

## Write the spec sheet

- **Tile options:** product, size, finish, price per square foot, boxes needed (square footage plus a waste allowance the designer sets), store stock, notable buyer answers.
- **Installers:** licence number and status, bond, workers' comp, Houzz rating, any complaint disclosure.
- **Sources:** cite each figure to its capability and date. Say what could not be found rather than guessing.
