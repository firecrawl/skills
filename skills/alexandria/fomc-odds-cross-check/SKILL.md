---
name: fomc-odds-cross-check
description: "Use in the days before a Federal Reserve meeting, when someone asks what the market expects. Compares futures-implied FedWatch probabilities with prediction market prices and with what Fed officials have said since the last meeting, against the latest inflation and jobs data, producing a preview that names where the three disagree."
metadata:
  title: "FOMC odds cross-check"
  category: "finance"
  source: "https://alexandria.firecrawl.dev/tools/fomc-odds-cross-check"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/fomc-odds-cross-check](https://alexandria.firecrawl.dev/tools/fomc-odds-cross-check). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# FOMC odds cross-check

For the next scheduled FOMC meeting. The meeting date from step 1 sets the window for every later step.

## 1. What futures price

1. Get the next meeting date and current probabilities with @[CME FedWatch · FedWatch meetings](alexandria:cmegroup-com/fomc-rate-probabilities/fedwatch_meetings).
2. Read how those odds moved since the last meeting with @[CME FedWatch · FedWatch probability history](alexandria:cmegroup-com/fomc-rate-probabilities/fedwatch_probability_history) (meeting_date from step 1).

## 2. What the crowd prices

3. Find the matching decision market with @[Polymarket · Query](alexandria:polymarket/search/query) (query Fed decision plus the meeting month).
4. Read each outcome's price and volume with @[Polymarket · Markets get](alexandria:polymarket/markets/get). Convert prices to probabilities and line them up with FedWatch.

## 3. What the Fed has said

5. List speeches since the last meeting with @[Federal Reserve · Speeches](alexandria:federalreserve-gov/central-bank-communications/speeches) (from the last meeting date).
6. Read the three most recent from voting members with @[Federal Reserve · Speech](alexandria:federalreserve-gov/central-bank-communications/speech); note each one's lean on the next move, quoting one sentence.

## 4. The data they are watching

7. Read the latest CPIAUCSL (units pc1) and UNRATE with @[FRED · Series observations](alexandria:fred/series/observations).

## Write the preview

- **Odds table:** cut, hold and hike from FedWatch and Polymarket, with the gap.
- **Fed-speak:** one line per official, tagged hawkish, neutral or dovish.
- **Where they disagree:** the mispricing, if any, and the data point that would settle it.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
