---
name: event-attendee-enrichment
description: "Use after a webinar, conference or meetup when the attendee export holds only names and emails. Enriches each attendee and their company, scores fit, and splits the list for sales follow-up."
metadata:
  title: "Event and webinar attendee enrichment"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/event-attendee-enrichment"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/event-attendee-enrichment](https://alexandria.firecrawl.dev/tools/event-attendee-enrichment). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Event and webinar attendee enrichment

For an attendee export (name, email, attended or registered only).

## The attendee

1. Resolve each email with @[FullEnrich · Reverse email lookup](alexandria:fullenrich/contacts/reverse-email) for title and employer; fall back to @[Apollo · Person match](alexandria:apollo/people/match) (email).

## The company

2. Profile each employer with @[Apollo · Company enrichment](alexandria:apollo/companies/enrich) (domain) for industry, headcount and technologies.
3. Note recent funding with @[Fireround · A company's profile and funding](alexandria:fireround/companies/profile) for companies that have raised.

## Write the follow-up list

- **Sales now:** fit accounts whose attendee is a buyer or champion.
- **Nurture:** fit accounts with junior attendees.
- **Ignore:** students, vendors and competitors, with the reason.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
