---
name: sportsbook-prop-line-market-check
description: "Use when a sportsbook trader is posting NFL player prop lines and wants to check them against the market before they go live. Reads the consensus prop lines and per-book odds behind projections, the official injury report and injury list, and the player's recent output, then flags lines that sit off the market."
metadata:
  title: "Sportsbook prop line market check"
  category: "sports"
  source: "https://alexandria.firecrawl.dev/tools/sportsbook-prop-line-market-check"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/sportsbook-prop-line-market-check](https://alexandria.firecrawl.dev/tools/sportsbook-prop-line-market-check). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Sportsbook prop line market check

For this week's slate of player props you plan to post. Player names from step 1 match across sources.

## 1. Market consensus

1. Read @[StartWho · Projections](alexandria:startwho-com/fantasy-sports-rankings/projections) for each position and week. Each player carries prop markets with the consensus line, odds and per-sportsbook lines.

## 2. Availability

2. Read @[NFL.com · Injury report](alexandria:nfl-com/sports-league-data/injury_report) for the week for practice participation and game status.
3. Cross-check with @[StartWho · Injury report](alexandria:startwho-com/fantasy-sports-rankings/injury_report) for players the official report lists late.

## 3. Form

4. For players where your line differs from consensus, find them with @[ESPN · Search](alexandria:espn-com/sports-data/search) and read @[ESPN · Player](alexandria:espn-com/sports-data/player) with include_statistics for recent games.
5. Read @[StartWho · Weekly results](alexandria:startwho-com/fantasy-sports-rankings/weekly_results) for last week to see how the consensus projections held up.

## Write the line check

- **Off-market lines:** player, market, your line, consensus line, gap.
- **Injury risk:** lines on questionable or limited players.
- **Form notes:** recent output that supports or contradicts the consensus.
- **Action:** move, hold or remove each flagged line. Not betting advice.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
