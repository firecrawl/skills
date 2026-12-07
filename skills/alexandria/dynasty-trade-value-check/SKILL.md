---
name: dynasty-trade-value-check
description: "Use when a dynasty fantasy football manager is offered a trade and wants to know if it is fair. Compares players across dynasty rankings, current average draft position, rest-of-season and season projections, and career production, and returns a value ledger for each side with a counter-offer suggestion."
metadata:
  title: "Dynasty trade value check"
  category: "sports"
  source: "https://alexandria.firecrawl.dev/tools/dynasty-trade-value-check"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/dynasty-trade-value-check](https://alexandria.firecrawl.dev/tools/dynasty-trade-value-check). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Dynasty trade value check

For every player on both sides of the offer and your league format (superflex or not, scoring). Player names carry through.

## 1. Long-term value

1. Read dynasty and rookie rankings with @[Fantasy Football Calculator · Rankings](alexandria:fantasyfootballcalculator-com/fantasy-sports-rankings/rankings) (format dynasty) for each position involved.
2. Read average draft position with @[Fantasy Football Calculator · Adp](alexandria:fantasyfootballcalculator-com/fantasy-sports-rankings/adp) for this season and last season. A rising ADP shows the market's direction.

## 2. This season

3. Read @[Draft Sharks · Ros rankings](alexandria:draftsharks-com/fantasy-sports-rankings/ros_rankings) (superflex as your league) and @[StartWho · Season projections](alexandria:startwho-com/fantasy-sports-rankings/season_projections). A contender should weight these more.

## 3. Track record

4. Resolve each player with @[ESPN · Search](alexandria:espn-com/sports-data/search) and read @[ESPN · Player](alexandria:espn-com/sports-data/player) (include_statistics) for age and year-by-year production. Running backs past 26 and receivers past 29 usually lose dynasty value quickly.

## Write the ledger

- **Ledger:** player, dynasty rank, ADP now and last year, ROS rank, season projection, age, three-year production trend.
- **Verdict:** which side wins for a contender and for a rebuilder.
- **Counter:** the smallest change that makes it fair.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
