---
name: anime-title-licensing-demand-check
description: "Use when an anime licensing manager at a distributor is deciding whether to bid for a series in Western markets. Reads the show's details, where it already streams by country, how much fan activity it gets on Bilibili, and search interest by country, then lists open territories with demand evidence."
metadata:
  title: "Anime title licensing demand check"
  category: "entertainment"
  source: "https://alexandria.firecrawl.dev/tools/anime-title-licensing-demand-check"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/anime-title-licensing-demand-check](https://alexandria.firecrawl.dev/tools/anime-title-licensing-demand-check). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Anime title licensing demand check

For one series. The TMDB id from step 1 links streaming offers; Bilibili ids carry into detail reads.

## 1. The series

1. Resolve the show with @[TMDB · Search](alexandria:themoviedb-org/films/search) (media_type tv) and read @[TMDB · Get title](alexandria:themoviedb-org/films/get_title) for seasons, studio, genres and user score.

## 2. Current licences

2. Read @[JustWatch · Title offers](alexandria:justwatch-com/streaming-availability/title_offers) by tmdb_id for your target countries. Mark each as licensed (which service), rent/buy only, or absent.

## 3. Fan demand

3. Search @[Bilibili · Search videos](alexandria:bilibili-com/videos/search_videos) for the title (order by views). Read the top results with @[Bilibili · Video detail](alexandria:bilibili-com/videos/video_detail) for views, likes and danmaku counts. Fan edits and reaction videos show depth of fandom.
4. Read @[Trends · Interest by region](alexandria:firecrawl-trends/trends/interest_by_region) for the title at country resolution over 12 months, and @[Trends · Interest over time](alexandria:firecrawl-trends/trends/interest_over_time) to see whether a new season is lifting it.

## Write the demand check

- **Territory table:** country, current holder or open, search interest.
- **Fandom depth:** Bilibili view and engagement figures for the top videos.
- **Bid case:** open markets with the strongest interest.
- **Unknowns:** licence end dates and rights holders are not in these sources.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
