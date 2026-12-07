---
name: used-combine-and-tractor-trade-quote
description: "Use when a used equipment manager at a farm equipment dealership is quoting a trade-in on a tractor or combine. Reads recent auction lots and results for the same make and model, current competing listings on equipment marketplaces, bid activity on regional auctions, and crop prices that drive farmer demand, then sets a trade range."
metadata:
  title: "Used combine and tractor trade quote"
  category: "agriculture"
  source: "https://alexandria.firecrawl.dev/tools/used-combine-and-tractor-trade-quote"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/used-combine-and-tractor-trade-quote](https://alexandria.firecrawl.dev/tools/used-combine-and-tractor-trade-quote). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Used combine and tractor trade quote

For one machine: make, model, year and hours. Lot ids from step 1 carry into detail reads.

## 1. Auction results

1. Search @[AuctionTime · Search auction lots](alexandria:auctiontime-com/equipment-auctions/search_auction_lots) by manufacturer and model. Read three to five comparable lots with @[AuctionTime · Get auction lot](alexandria:auctiontime-com/equipment-auctions/get_auction_lot) for hours, options, location and bids.

## 2. Competing supply

2. Read @[IronPlanet · List equipment](alexandria:ironplanet-com/equipment-auctions/list_equipment) filtered by make for the same model to count units coming up.
3. Search @[HiBid · Search lots](alexandria:hibid-com/online-auctions/search_lots) for the model near you and read @[HiBid · Lot bids](alexandria:hibid-com/online-auctions/lot_bids) on the closest match to see bidder depth.

## 3. Demand backdrop

4. Read corn and soybean futures with @[CME Group · Product search](alexandria:cmegroup-com/fomc-rate-probabilities/product_search) and @[CME Group · Futures settlements](alexandria:cmegroup-com/fomc-rate-probabilities/futures_settlements). Weak crop prices soften demand for big equipment.

## Write the appraisal

- **Comparables:** lot, year, hours, price or current bid, location.
- **Adjustments:** hours, options and region versus the trade.
- **Trade range:** low and high, leaving room for reconditioning and margin.
- **Market note:** supply coming to auction and crop price backdrop.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
