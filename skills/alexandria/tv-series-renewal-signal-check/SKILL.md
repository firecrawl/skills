---
name: tv-series-renewal-signal-check
description: "Use when a showrunner's agent, a rival network's development team or an entertainment reporter wants to judge whether a streaming or network series is likely to be renewed. Reads air dates and episode counts, cross-market availability, podcast chart presence, search interest decay after premiere, and audience reviews, and gives a renewal signal score."
metadata:
  title: "TV series renewal signal check"
  category: "entertainment"
  source: "https://alexandria.firecrawl.dev/tools/tv-series-renewal-signal-check"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/tv-series-renewal-signal-check](https://alexandria.firecrawl.dev/tools/tv-series-renewal-signal-check). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# TV series renewal signal check

For one series and its latest season. The TMDB id from step 1 and the premiere date drive every later step.

## 1. The season

1. Resolve the show with @[TMDB · Search](alexandria:themoviedb-org/films/search) (media_type tv) and read @[TMDB · Get title](alexandria:themoviedb-org/films/get_title). Read the latest season with @[TMDB · Get season](alexandria:themoviedb-org/films/get_season): episode count and air dates. Short seasons and long gaps are weak signals on their own.

## 2. Reach

2. Read @[JustWatch · Title offers](alexandria:justwatch-com/streaming-availability/title_offers) across five big markets. A show licensed widely abroad has extra revenue behind it.

## 3. Attention after premiere

3. Read @[Trends · Interest over time](alexandria:firecrawl-trends/trends/interest_over_time) from two weeks before premiere to today. Compare week four with week one; steep decay is the usual cancellation pattern.
4. Check whether the show sits on the podcast TV chart with @[Particle · Entity chart edition](alexandria:particle/charts/chart) (category tv-series), and where.

## 4. What audiences say

5. Find the show with @[Google Play · Search](alexandria:play-google-com/media/search) (collection movies) and read recent @[Google Play · Reviews](alexandria:play-google-com/media/reviews) (item_type tv_show) for tone.

## Write the signal check

- **Signals:** episode count and cadence, markets streaming, interest decay ratio, podcast chart rank, review tone.
- **Score:** likely renewed, toss-up, or at risk, with the two strongest signals.
- These are public signals only; viewership data is not available here. Say so.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
