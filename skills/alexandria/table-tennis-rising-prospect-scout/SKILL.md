---
name: table-tennis-rising-prospect-scout
description: "Use when a national federation coach, equipment sponsor or agent wants to find youth table tennis players moving up fast. Reads youth and senior ITTF rankings, the events a prospect has played, their match cards against ranked opponents, and their social reach, and returns a prospect shortlist with results-based evidence."
metadata:
  title: "Table tennis rising prospect scout"
  category: "sports"
  source: "https://alexandria.firecrawl.dev/tools/table-tennis-rising-prospect-scout"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/table-tennis-rising-prospect-scout](https://alexandria.firecrawl.dev/tools/table-tennis-rising-prospect-scout). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Table tennis rising prospect scout

For one event (for example U19 men's singles) and optionally one association. ITTF ids from step 1 carry through.

## 1. Who is climbing

1. Read @[World Table Tennis · Rankings](alexandria:worldtabletennis-com/table-tennis/rankings) (category YOU, age_group, event). Keep players with the largest jumps from previous rank to current rank.
2. Read the senior list for the same event and note any youth player already ranked there.

## 2. Who have they beaten

3. List this season's events with @[World Table Tennis · Events](alexandria:worldtabletennis-com/table-tennis/events) (year) and keep those the prospects entered.
4. Read @[World Table Tennis · Event results](alexandria:worldtabletennis-com/table-tennis/event_results) for those events (sub_event, include_scores). Record wins over higher-ranked opponents and game scores.
5. For the standout wins, read the card with @[World Table Tennis · Match](alexandria:worldtabletennis-com/table-tennis/match) for per-game points; deciding-game wins against seniors are the best signal.

## 3. Sponsor value

6. Look up the players' public profiles with @[Oriane · Search Instagram profiles](alexandria:oriane/instagram/profiles-search) (displayName) for follower count and posting activity.

## Write the shortlist

- **Prospects:** player, association, youth rank and jump, senior rank if any, best wins with opponent rank and score.
- **Profile:** follower count where found.
- **Recommendation:** top three to watch or approach, with the deciding result.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
