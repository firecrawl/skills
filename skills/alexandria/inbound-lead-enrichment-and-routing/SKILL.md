---
name: inbound-lead-enrichment-and-routing
description: "Use when demo requests or sign-ups arrive with only an email. Turns the email into a person, a company and a fit score, then names the owner or queue the lead should go to."
metadata:
  title: "Inbound lead enrichment and routing"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/inbound-lead-enrichment-and-routing"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/inbound-lead-enrichment-and-routing](https://alexandria.firecrawl.dev/tools/inbound-lead-enrichment-and-routing). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Inbound lead enrichment and routing

For a batch of inbound emails, with your ideal customer profile (industries, headcount bands, regions) and routing rules.

## Who wrote in

1. Resolve each email with @[FullEnrich · Reverse email lookup](alexandria:fullenrich/contacts/reverse-email) (email) for name, title and employer. For free-mail addresses with no match, mark the lead as personal and stop.
2. Fill gaps with @[Apollo · Person match](alexandria:apollo/people/match) (email) for seniority and department.

## The company

3. Profile the employer with @[Apollo · Company enrichment](alexandria:apollo/companies/enrich) (domain): industry, headcount, location and technologies.
4. Check momentum with @[Fireround · A company's profile and funding](alexandria:fireround/companies/profile) for recent funding, and with @[Similarweb · Traffic and engagement](alexandria:similarweb/web/traffic) (domain, latest three published months, metrics visits; through the 10th UTC stop two months back) for traffic trend.

## Route the leads

- **Fit:** strong, partial or none against each profile criterion.
- **Priority:** hot (fit plus funding or growth), warm or nurture.
- **Route:** the owner or queue from your rules, with the field that decided it.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
