---
name: hook-swipe-file-for-a-new-vertical
description: "Use when a copywriter or creative strategist starts on a client in an unfamiliar vertical and needs a swipe file of opening hooks that already work. Breaks down which hook archetypes over-index among the vertical's winning Meta ads, pulls the strongest examples, then checks which of those hooks also win organically on TikTok, and writes a swipe file grouped by hook type."
metadata:
  title: "Hook swipe file for a new vertical"
  category: "marketing"
  source: "https://alexandria.firecrawl.dev/tools/hook-swipe-file-for-a-new-vertical"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/hook-swipe-file-for-a-new-vertical](https://alexandria.firecrawl.dev/tools/hook-swipe-file-for-a-new-vertical). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Hook swipe file for a new vertical

For one Meta advertising vertical and the client's core product term. The first line decides whether anyone watches the rest.

## 1. Which hooks win in paid

1. Pick the vertical from @[Upspring · Verticals and categories](alexandria:upspring/taxonomy/verticals), then list its hook archetype and persona ids with @[Upspring · Vertical vocabulary](alexandria:upspring/taxonomy/vertical) (`vertical`).
2. Run @[Upspring · Creative breakdown](alexandria:upspring/ads/breakdown) (`group_by=hook_archetype`, `vertical`) once without filters and once with `min_impressions=4`. Keep the archetypes whose share among winners is higher than overall.
3. For the top three archetypes, list examples with @[Upspring · Browse ads](alexandria:upspring/ads/browse) (`vertical`, `hook_archetype`, `order_by=best`, `limit=10`, `include=descriptors`). Transcribe the opening line of each and note the persona it targets.

## 2. Which also win organically

4. Search @[Oriane · Search TikTok videos](alexandria:oriane/tiktok/posts-search) (`caption` = core product term, `sort=viewsCount:desc`, `projection=default`, `limit=30`). Tag each top video's opening line with the nearest archetype from step 1, or mark it as a new pattern.

## Write the swipe file

- **By archetype:** a one-line definition, three paid examples (ad id), two organic examples (video link), the personas each targets.
- **Over-indexed vs crowded:** archetypes that win more than their share, and ones everyone uses.
- **Untapped:** organic hook patterns no paid ad in the vertical uses yet.
- **First drafts:** five opening lines for the client, each labelled with its archetype.
- **Sources:** cite each example. Upspring covers Meta ads and YouTube video ads, but `min_impressions=4` keeps Meta ads only; Oriane is an index, not a live feed. Say what could not be found rather than guessing.
