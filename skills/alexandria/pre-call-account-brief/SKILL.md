---
name: pre-call-account-brief
description: "Use before a discovery or sales call. Builds a one-page brief on the account and the people on the call: what the company does, its momentum, and each attendee's role and background."
metadata:
  title: "Pre-call account brief"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/pre-call-account-brief"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/pre-call-account-brief](https://alexandria.firecrawl.dev/tools/pre-call-account-brief). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Pre-call account brief

For one account domain and the names of the people on the call.

## The company

1. Profile the company with @[Apollo · Company enrichment](alexandria:apollo/companies/enrich) (domain).
2. Add funding with @[Fireround · A company's profile and funding](alexandria:fireround/companies/profile) and news from the last 90 days with @[Apollo · Company news search](alexandria:apollo/companies/news).
3. Add traffic trend with @[Similarweb · Traffic and engagement](alexandria:similarweb/web/traffic) (domain, latest six published months, metrics visits; through the 10th UTC stop two months back).

## The people

4. Profile each attendee with @[FullEnrich · Person lookup](alexandria:fullenrich/people/lookup) (person_name with company_domain): title, tenure, past employers.

## Write the brief

- **Company:** what it does, size, funding, momentum, three recent events.
- **Attendees:** role, tenure, background, likely priorities.
- **Questions:** five discovery questions this suggests.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
