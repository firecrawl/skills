---
name: mlb-pitcher-scouting-report
description: "Use when a scout, analyst, fantasy manager or bettor needs a current read on one MLB pitcher. Pulls his pitch mix and outcomes, compares recent velocity and usage with earlier in the season, reads his game logs, and checks injury news, producing a scouting report that flags fatigue or a new pitch."
metadata:
  title: "MLB pitcher scouting report"
  category: "sports"
  source: "https://alexandria.firecrawl.dev/tools/mlb-pitcher-scouting-report"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/mlb-pitcher-scouting-report](https://alexandria.firecrawl.dev/tools/mlb-pitcher-scouting-report). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# MLB pitcher scouting report

For one pitcher and the current season. The MLBAM id from step 1 drives every call.

## 1. Identity and arsenal

1. Resolve the pitcher with @[Baseball Savant · Search players](alexandria:baseballsavant-mlb-com/baseball-statcast/search_players) and confirm with @[Baseball Savant · Get player](alexandria:baseballsavant-mlb-com/baseball-statcast/get_player).
2. Read the season pitch mix with @[Baseball Savant · Get pitch type summary](alexandria:baseballsavant-mlb-com/baseball-statcast/get_pitch_type_summary) (player_type pitcher): usage, velocity, spin and whiff rate by pitch.

## 2. What changed lately

3. Run the same summary for the last 30 days (start_date and end_date) and compare with the season. Lost velocity on the fastball or a usage jump on one pitch is the headline.
4. Pull pitch-level data for his last two starts with @[Baseball Savant · Search statcast](alexandria:baseballsavant-mlb-com/baseball-statcast/search_statcast) (narrow window) to see velocity by inning; late-game fade suggests fatigue.

## 3. Results and health

5. Read @[Baseball Savant · Get player gamelogs](alexandria:baseballsavant-mlb-com/baseball-statcast/get_player_gamelogs) for outcomes by plate appearance in recent starts.
6. Check @[ESPN · Injuries](alexandria:espn-com/sports-data/injuries) (sport baseball, league mlb) for his team.

## Write the report

- **Arsenal table:** pitch, usage season versus last 30 days, velocity, whiff rate.
- **Trend:** velocity by inning in recent starts.
- **Results:** recent game-log summary.
- **Flag:** fatigue, new pitch, injury risk, or stable, with the evidence.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
