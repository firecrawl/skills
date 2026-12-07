---
name: priority-account-direct-dials
description: "Use when a short list of top accounts needs phone numbers for a calling block. Tries mobile and direct-dial sources in order and records which answered, for named contacts only."
metadata:
  title: "Priority account direct dials"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/priority-account-direct-dials"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/priority-account-direct-dials](https://alexandria.firecrawl.dev/tools/priority-account-direct-dials). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Priority account direct dials

For a short list of named contacts at priority accounts (name, company domain, LinkedIn URL). Reveal personal email or phone only where your policy and the contact's jurisdiction allow it.

## Confirm

1. Confirm each contact still works there with @[FullEnrich · Person lookup](alexandria:fullenrich/people/lookup).

## Find the number

2. Ask @[FullEnrich · Mobile number](alexandria:fullenrich/contacts/mobile) (first_name, last_name, domain, linkedin_url).
3. For rows still empty that had no LinkedIn URL, resolve it with @[Apollo · Person match](alexandria:apollo/people/match) (name, domain), then ask FullEnrich mobile again with that URL. Apollo returns no phone numbers.
4. For rows still empty, try @[Data Legion · Person enrichment (base-with-contact)](alexandria:datalegion/people/enrich-base-with-contact) (full_name, company, min_confidence 0.8).

## Write the call sheet

- **Rows:** name, title, account, number, number type, source.
- **Coverage:** share found per source.
- **Do not call:** contacts in jurisdictions your policy excludes.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
