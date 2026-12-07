---
name: competitor-displacement-triggers
description: "Use when a sales rep or founder wants accounts that are hiring people to run a competitor's product. Finds job posts that name the competitor, reads why users complain about it, and finds the hiring manager, producing a trigger list with a pain-point talk track for each account."
metadata:
  title: "Competitor displacement triggers"
  category: "jobs"
  source: "https://alexandria.firecrawl.dev/tools/competitor-displacement-triggers"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/competitor-displacement-triggers](https://alexandria.firecrawl.dev/tools/competitor-displacement-triggers). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Competitor displacement triggers

For one competitor product you replace. Companies from section 1 and review themes from step 6 carry into the final list.

## 1. Who is hiring for it

1. Search posts naming the product with @[Built In · Search](alexandria:builtin-com/jobs/search) (query the product name). Keep job URLs and company slugs.
2. Read each post with @[Built In · Job](alexandria:builtin-com/jobs/job): title, posting date, and how the product is mentioned (migrating to, maintaining, replacing).
3. Resolve each company slug with @[Built In · Company](alexandria:builtin-com/jobs/company): website domain, headcount and industry.
4. Built In lists technology employers only. For the rest, search @[Hirebase · Job search](alexandria:hirebase/jobs/search) with a short role that runs the product in job_titles (1 to 3 words, such as Data Engineer when the product is Snowflake, or Salesforce Administrator), the product name in keywords, its technology slug in technology_slugs (such as snowflake), days_ago 30, hide_recruiting_agencies "true" and limit 10. limit caps the spend: 2 credits per job returned, an empty page is free. Each job carries company_link (the domain), date_posted and a shortened description.
5. Before adding a Hirebase post: skip the product's own vendor and companies already found on Built In (match the domain), collapse the same job posted on several boards (same title, company and location) and keep at most two posts per company. Keep a post only if its description names the product; a match on the technology tag alone does not show how the product is used, so leave it out.

## 2. Why they might switch

6. Find the product on @[PeerSpot · Search](alexandria:peerspot-com/software-reviews/search), then read low-rated reviews with @[PeerSpot · Reviews](alexandria:peerspot-com/software-reviews/reviews). Group complaints into three themes, with reviewer role and company size.

## 3. Who owns the decision

7. For each domain, find the manager of the hiring team with @[Apollo · Person search](alexandria:apollo/people/search) (q_organization_domains_list, person_titles such as Head of Data or VP Engineering).

## Write the trigger list

- **Accounts:** company, role posted, date, how the product is used and the likely owner.
- **Talk track:** the review theme most relevant to each post, in one sentence.
- **Priority:** fresh posts that mention migrating or evaluating first.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
