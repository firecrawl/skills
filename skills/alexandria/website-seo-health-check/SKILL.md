---
name: website-seo-health-check
description: "Use when a marketer or founder asks how a website is doing in search, where its traffic comes from and what to fix, without access to its Search Console. Reads referring domains, ranking keywords and top pages, backlinks, traffic and channel mix, and the closest search competitors, then returns a prioritized fix and opportunity list."
metadata:
  title: "Website SEO health check"
  category: "seo"
  source: "https://alexandria.firecrawl.dev/tools/website-seo-health-check"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/website-seo-health-check](https://alexandria.firecrawl.dev/tools/website-seo-health-check). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Website SEO health check

For one domain and, optionally, a market (country) and a short list of known competitors. Third-party tools estimate; they are not the site's own Search Console numbers, so say so in the report.

## 1. Links

1. Read @[DataForSEO · Backlinks summary](alexandria:dataforseo/backlinks/summary) for the domain's rank, backlink spam score and referring domain count.
2. Read @[DataForSEO · Referring domains](alexandria:dataforseo/backlinks/referring-domains): new and lost referring domains are the trend that matters.

## 2. What it ranks for

3. Read @[DataForSEO · Domain overview](alexandria:dataforseo/domains/overview) and @[DataForSEO · Ranked keywords](alexandria:dataforseo/domains/ranked-keywords) for organic keyword count, estimated traffic and the keywords sitting in positions 4 to 20 (the quick wins).
4. Read @[Serpstat · Top pages](alexandria:serpstat/domains/top-pages) for the pages that carry the traffic.

## 3. Traffic and channels

5. Read @[Similarweb · Traffic](alexandria:similarweb/web/traffic) and @[Similarweb · Channel traffic](alexandria:similarweb/channels/traffic) for visits, engagement and how much comes from organic search versus paid, direct, referral and social.

## 4. Competitors and demand

6. Read @[DataForSEO · Competitors](alexandria:dataforseo/domains/competitors) and compare the top three on shared keywords and organic traffic.
7. For the site's main topics, read @[Trends · Interest over time](alexandria:firecrawl-trends/trends/interest_over_time) to see whether demand is rising or falling, and @[DataForSEO · Keyword ideas](alexandria:dataforseo/keywords/ideas) for gaps competitors rank for.

## Write the report

- **Scorecard:** DataForSEO rank (its own link-based score, not Domain Authority), referring domains and their trend, organic keywords and traffic, organic share of visits.
- **Fix first:** pages losing rank or traffic, lost links worth reclaiming.
- **Quick wins:** keywords in positions 4 to 20 with volume, and the page to improve for each.
- **Gaps:** keywords and topics the competitors win that the site has no page for.
- **Sources:** cite each figure to its capability and date; flag that these are third-party estimates.
