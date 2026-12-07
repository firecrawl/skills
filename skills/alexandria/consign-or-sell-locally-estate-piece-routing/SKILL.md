---
name: consign-or-sell-locally-estate-piece-routing
description: "Use when an estate sale company owner must decide, piece by piece, whether to consign to a major auction house or sell through a local online auction. Compares Sotheby's and Christie's past lots and estimates for the maker or artist with what similar pieces realised on HiBid regional auctions. Produces a routing sheet with the expected value band and channel for each piece."
metadata:
  title: "Consign or sell locally: estate piece routing"
  category: "shopping"
  source: "https://alexandria.firecrawl.dev/tools/consign-or-sell-locally-estate-piece-routing"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/consign-or-sell-locally-estate-piece-routing](https://alexandria.firecrawl.dev/tools/consign-or-sell-locally-estate-piece-routing). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Consign or sell locally: estate piece routing

For a short list of pieces described by maker or artist, object type and approximate size or date.

## 1. Top-tier comparables

1. Search each maker with @[Sotheby's · Search](alexandria:sothebys-com/auctions/search) and open the closest matches with @[Sotheby's · Lot](alexandria:sothebys-com/auctions/lot): estimate, result where shown, sale date and description.
2. Search the same maker with @[Christie's · Search lots](alexandria:christies-com/auction-lots/search_lots) and read close matches with @[Christie's · Get lot](alexandria:christies-com/auction-lots/get_lot). Carry estimate low and high and the sale location.

## 2. Regional comparables

3. Find completed local sales with @[HiBid · Search auctions](alexandria:hibid-com/online-auctions/search_auctions) (`archived` true, the maker as query, plus a date range, which the archive requires), then read realised prices with @[HiBid · Search lots](alexandria:hibid-com/online-auctions/search_lots) (`archived` true, `auction_id`).
4. For open lots of the same maker, read @[HiBid · Lot bids](alexandria:hibid-com/online-auctions/lot_bids) to see how much competition a live listing draws.

## Write the routing sheet

- **Per piece:** best comparable from each channel with link, estimate or realised price, and how close the match is (maker only, maker and form, near identical).
- **Route:** consign when major-house estimates for close matches are well above the regional realised range and the piece fits a sale category; sell locally otherwise. State the reason in one line.
- **Timing:** next relevant major-house sale names found in the results.
- **Sources:** cite each figure to its capability and date. Never present an estimate as a sale price, and say which pieces had no comparable.
