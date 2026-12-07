---
name: fantasy-football-start-or-sit-consensus
description: "Use when a fantasy football manager on game week is torn between two or three players for a lineup slot. Pulls sportsbook-implied projections, floor and ceiling ranges and another site's rank, checks official practice participation and stadium weather, and gives a start call with the evidence for each option."
metadata:
  title: "Fantasy football start or sit consensus"
  category: "sports"
  source: "https://alexandria.firecrawl.dev/tools/fantasy-football-start-or-sit-consensus"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/fantasy-football-start-or-sit-consensus](https://alexandria.firecrawl.dev/tools/fantasy-football-start-or-sit-consensus). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Fantasy football start or sit consensus

For two or three players competing for one slot, and your league's scoring (standard, half PPR or PPR). Player names carry through every source.

## 1. What the betting market implies

1. Read @[StartWho · Projections](alexandria:startwho-com/fantasy-sports-rankings/projections) for the position and scoring. Keep each player's projected points, the props behind them and the spread of per-sportsbook projections; a wide spread means the market is unsure.

## 2. Range of outcomes

2. Read @[Draft Sharks · Weekly rankings](alexandria:draftsharks-com/fantasy-sports-rankings/weekly_rankings) for the position: median, floor and ceiling. In a must-win week prefer ceiling; when favoured prefer floor.
3. Read @[FantasyData · Rankings](alexandria:fantasydata-com/fantasy-sports-rankings/rankings) as an independent rank.

## 3. Will they play, and in what

4. Read @[NFL.com · Injury report](alexandria:nfl-com/sports-league-data/injury_report) for each player's team: Wednesday to Friday practice participation and game status. Limited on Friday after a DNP Wednesday is the classic risky pattern.
5. For outdoor stadiums, read @[National Weather Service · Forecast hourly](alexandria:api-weather-gov/weather/forecast_hourly) at the stadium for kickoff hours. Sustained wind above about 15 mph cuts passing and kicking.

## Write the call

- **Comparison:** player, implied projection and sportsbook spread, floor and ceiling, independent rank, practice status, kickoff wind.
- **Start:** the pick and the one factor that decides it.
- **Pivot:** what news before kickoff would flip the call.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
