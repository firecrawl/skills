---
name: fantasy-basketball-streaming-planner
description: "Use when, at the start of each week, a fantasy basketball manager in a category league wants the best free agents to stream for games played. Counts each team's games in the coming week, ranks available players by recent nine-category output and projections, and checks injuries, giving a day-by-day add and drop plan."
metadata:
  title: "Fantasy basketball streaming planner"
  category: "sports"
  source: "https://alexandria.firecrawl.dev/tools/fantasy-basketball-streaming-planner"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/fantasy-basketball-streaming-planner](https://alexandria.firecrawl.dev/tools/fantasy-basketball-streaming-planner). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Fantasy basketball streaming planner

For one public Yahoo league (league id) and the coming week. Available player ids from step 2 carry through.

## 1. Who plays the most

1. For each NBA team, read the coming week with @[ESPN · Team schedule](alexandria:espn-com/sports-data/team_schedule) (sport basketball, league nba). Count games and note back-to-backs and four-game weeks.

## 2. Who is available and producing

2. Read @[Yahoo Fantasy Basketball · List players](alexandria:basketball-fantasysports-yahoo-com/fantasy-basketball-players/list_players) (status A, stat_period S_AL14) for recent nine-category averages, then again with S_PS7 for projections over the next seven days.
3. Cross-check with @[CBS Sports · Projections](alexandria:cbssports-com/fantasy-sports-rankings/projections) (sport basketball, rest-of-season) to avoid one-week flukes.

## 3. Who is playing through or covering for injuries

4. Read @[ESPN · Injuries](alexandria:espn-com/sports-data/injuries) (nba). Bench players covering for an injured starter gain minutes; players listed day-to-day are risky streams.
5. Read the latest note for each finalist with @[Yahoo Fantasy Basketball · Player news](alexandria:basketball-fantasysports-yahoo-com/fantasy-basketball-players/player_news).

## Write the plan

- **Games grid:** finalists by team with games each day.
- **Category fit:** each finalist's strongest categories from the last 14 days.
- **Plan:** which player to add on which day and who to drop, maximising games without wasting roster spots.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
