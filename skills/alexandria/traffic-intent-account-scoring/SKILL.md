---
name: traffic-intent-account-scoring
description: "Use when a team wants to prioritise accounts showing growth or spend. Scores each account on web traffic trend, paid channel mix and advertising activity, then names who to contact at the top accounts."
metadata:
  title: "Traffic intent account scoring"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/traffic-intent-account-scoring"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/traffic-intent-account-scoring](https://alexandria.firecrawl.dev/tools/traffic-intent-account-scoring). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Traffic intent account scoring

For an account list (domains).

## Signals

1. Pull six months of visits with @[Similarweb · Traffic and engagement](alexandria:similarweb/web/traffic) (domain, metrics visits).
2. Read channel mix with @[Similarweb · Marketing channel shares](alexandria:similarweb/channels/share) for paid search and social share.
3. Check advertising activity with @[Upspring · Advertiser by domain](alexandria:upspring/advertisers/by-domain) (domain).

## Contacts

4. For the top-scoring accounts, find the buyer with @[Apollo · Person search](alexandria:apollo/people/search) (q_organization_domains_list, person_titles).

## Write the scores

- **Accounts:** domain, traffic trend, paid share, active ads, score.
- **Top 20:** with the contact and the signal behind each.
- **Method:** how each signal was weighted.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
