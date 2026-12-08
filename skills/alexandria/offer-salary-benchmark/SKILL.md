---
name: offer-salary-benchmark
description: "Use when a recruiter, hiring manager or candidate needs to price a job offer for a specific title and city. Combines marketplace salary percentiles, the pay range on live postings and official occupational wage data, adjusted for inflation, to produce a defensible range with the evidence behind each number."
metadata:
  title: "Offer salary benchmark"
  category: "jobs"
  source: "https://alexandria.firecrawl.dev/tools/offer-salary-benchmark"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/offer-salary-benchmark](https://alexandria.firecrawl.dev/tools/offer-salary-benchmark). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Offer salary benchmark

For one title in one US city. The normalised title and location from steps 1 and 2 are used in every later call.

## 1. Normalise

1. Map the title to the form ZipRecruiter knows with @[ZipRecruiter · Suggest titles](alexandria:ziprecruiter-com/jobs/suggest_titles).
2. Map the city to the City, ST form with @[ZipRecruiter · Suggest locations](alexandria:ziprecruiter-com/jobs/suggest_locations).

## 2. Market pay

3. Read percentiles for that title and city with @[ZipRecruiter · Salary](alexandria:ziprecruiter-com/jobs/salary).
4. Pull 30 days of live postings with @[ZipRecruiter · Search jobs](alexandria:ziprecruiter-com/jobs/search_jobs) (posted_within_days 30) and record each posted pay range. Note the median of posted ranges and how many postings show pay.

## 3. Official wages

5. Map the title to an occupation code with @[O*NET OnLine · Search occupations](alexandria:onetonline-org/occupations/search_occupations) (match closest). Pick the code whose title fits the role best, and say so when the nearest code is broader.
6. Read the Occupational Employment and Wage Statistics percentiles with @[O*NET OnLine · Get local wages](alexandria:onetonline-org/occupations/get_local_wages), passing the city's ZIP code for its metro area (or the state code for a state row), and label the figure metro or state. These lag by about a year.
7. Read CPIAUCSL with @[FRED · Series observations](alexandria:fred/series/observations) (units pc1) to age the BLS figures to today.

## Write the benchmark

- **Range:** recommended low, mid and high, and which source anchors each.
- **Evidence table:** source, figure, date and sample size.
- **Caveats:** title mismatches and posting pay that covers several levels.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
