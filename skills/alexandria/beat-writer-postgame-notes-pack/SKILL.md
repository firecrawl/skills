---
name: beat-writer-postgame-notes-pack
description: "Use when a sports beat writer has minutes after the final whistle to file and needs the notes package. Reads the final score and box score, top performers' season and career numbers, the updated standings and, for baseball, the hardest-hit balls, then lays out notes and milestones worth a line."
metadata:
  title: "Beat writer postgame notes pack"
  category: "sports"
  source: "https://alexandria.firecrawl.dev/tools/beat-writer-postgame-notes-pack"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/beat-writer-postgame-notes-pack](https://alexandria.firecrawl.dev/tools/beat-writer-postgame-notes-pack). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Beat writer postgame notes pack

For one game that just ended. The ESPN event id from step 1 carries into every read.

## 1. The result

1. Find the game on @[ESPN · Scoreboard](alexandria:espn-com/sports-data/scoreboard) (sport, league, date) and carry the event_id.
2. Read @[ESPN · Event](alexandria:espn-com/sports-data/event) for the box score, leaders and scoring plays.

## 2. Context for the stars

3. For the three top performers, read @[ESPN · Player](alexandria:espn-com/sports-data/player) with include_statistics to place tonight against their season and career numbers. Look for career highs and round-number milestones.
4. Read @[ESPN · Standings](alexandria:espn-com/sports-data/standings) for the league to state what the result did to the race.

## 3. Baseball extras

5. For MLB games, read @[Baseball Savant · Search statcast](alexandria:baseballsavant-mlb-com/baseball-statcast/search_statcast) for the game date and team to pull the hardest-hit balls and the fastest pitches.
6. Check any milestone claim against @[Wikipedia · Article](alexandria:wikipedia/articles/lookup) for the player or franchise record.

## Write the notes pack

- **Lede facts:** score, decisive play, top line.
- **Notes:** five to eight bullets, each with its number.
- **Standings:** what changed.
- **Unverified:** any milestone the sources could not confirm.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
