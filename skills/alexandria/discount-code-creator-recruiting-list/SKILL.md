---
name: discount-code-creator-recruiting-list
description: "Use when an affiliate or partnerships marketer wants creators who already sell with discount codes, ideally for competitors, before launching a creator affiliate program. Finds Instagram and TikTok posts that tag rival brands alongside codes, sizes each creator, checks whether the rival also runs creator content as paid ads, and writes a recruiting list with suggested terms."
metadata:
  title: "Discount-code creator recruiting list"
  category: "marketing"
  source: "https://alexandria.firecrawl.dev/tools/discount-code-creator-recruiting-list"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/discount-code-creator-recruiting-list](https://alexandria.firecrawl.dev/tools/discount-code-creator-recruiting-list). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Discount-code creator recruiting list

For one brand and two or three rivals with Instagram and TikTok handles. A creator who already drives code redemptions for a rival has proven they can sell.

## 1. Who already sells for rivals

1. Search @[Oriane · Search Instagram posts and reels](alexandria:oriane/instagram/posts-search) (`caption` = "@rivalhandle", `sort=likesCount:desc`, `projection=default`, `limit=30`). Keep posts whose caption carries a code, a percentage off or a link-in-bio. Keep the **handle** and likes.
2. Repeat on TikTok with @[Oriane · Search TikTok videos](alexandria:oriane/tiktok/posts-search) (`caption` = rival name, `sort=viewsCount:desc`, `projection=default`, `limit=30`).
3. For handles that appear more than once, read @[Oriane · Look up Instagram profile](alexandria:oriane/instagram/profile-lookup) (`url` = profile URL) for followers and bio links.

## 2. Are they proven converters

4. Resolve each rival with @[Upspring · Advertiser by domain](alexandria:upspring/advertisers/by-domain) (`domain`), then list its live ads with @[Upspring · Browse ads](alexandria:upspring/ads/browse) (`advertiser_id`, `is_active=true`, `order_by=best`). Creators whose content the rival also runs as paid ads are the ones its team trusts to convert.

## Write the recruiting list

- **Table:** creator, platform, followers, likes or views on code posts, rivals they promote, whether a rival runs them as ads.
- **Tiers:** A (codes for several rivals, used in paid), B (codes for one rival), C (organic mentions only), with a suggested commission or flat-fee range to test.
- **Flags:** creators who look exclusive to one rival, or whose engagement is far above peers.
- **Sources:** cite each post and ad. Oriane is an index, not a live feed; say what could not be found rather than guessing.
