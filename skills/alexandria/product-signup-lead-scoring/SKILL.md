---
name: product-signup-lead-scoring
description: "Use when a product-led company wants to know which free sign-ups to route to sales. Enriches each sign-up's company and scores it on fit and buying signals."
metadata:
  title: "Product sign-up lead scoring"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/product-signup-lead-scoring"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/product-signup-lead-scoring](https://alexandria.firecrawl.dev/tools/product-signup-lead-scoring). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Product sign-up lead scoring

For a sign-up export (email, sign-up date, usage events if held).

## Who signed up

1. Resolve each work email with @[FullEnrich · Reverse email lookup](alexandria:fullenrich/contacts/reverse-email) for name, title and employer.

## Score the company

2. Profile the employer with @[Apollo · Company enrichment](alexandria:apollo/companies/enrich) (domain) for headcount and industry.
3. Check funding with @[Fireround · A company's funding rounds](alexandria:fireround/companies/rounds) (company) for recent rounds.
4. Check hiring with @[Apollo · Company job postings](alexandria:apollo/companies/job-postings) for roles in the team that would use your product.

## Write the scored list

- **Sign-ups:** person, title, company, headcount, funding, relevant hiring, usage.
- **Score:** product-qualified, sales-assist or self-serve, with the reason.
- **Route:** owner for each product-qualified lead.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
