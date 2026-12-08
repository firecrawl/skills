---
name: fresh-job-search
description: "Use when a job seeker or recruiter wants roles posted in the last few days for a title and place, across job boards, employers' own ATS boards and startup boards (Wellfound, Y Combinator), each checked for whether it is still open, with the pay band for the role. Produces a deduplicated shortlist of fresh, open postings with date, source and pay, and the official and market pay range beside it."
metadata:
  title: "Fresh job search"
  category: "jobs"
  source: "https://alexandria.firecrawl.dev/tools/fresh-job-search"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/fresh-job-search](https://alexandria.firecrawl.dev/tools/fresh-job-search). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Fresh job search

For one role, a place or remote, and a freshness window (7 days unless the user gives one). Keep the role to the title itself, 1 to 3 words such as data engineer; skills and seniority go in the shortlist filter, not the search.

## 1. Fresh postings across boards

1. Search with @[Firecrawl · Job postings](alexandria:firecrawl/jobs/auto) (query, location or remote true, posted_within_days, limit 25). Rows read from an employer's own board come back open; the rest are unverified. Read notes: they say when titles were close matches or the query was shortened, and the user must hear it.
2. For each employer the user names, call it again with company (a name or domain) to list that employer's openings from its own ATS board.

## 2. Startup boards

3. Read @[Wellfound · Search jobs](alexandria:wellfound-com/jobs/search_jobs) with the role as a slug (data-engineer) and a location slug or remote true. Keep jobs whose posted time is inside the window.
4. Read @[Y Combinator · Job search](alexandria:ycombinator-com/companies/job_search) with the title words and location, for roles at YC companies. Keep jobs dated inside the window; mark an undated job as not checked for freshness.
5. Deduplicate across every row collected so far: the same posting URL, or the same company, title and location, is one row. Keep the copy read from the employer's own board.

## 3. Still open

6. Send the URLs of unverified rows that make the shortlist to @[Firecrawl · Job postings](alexandria:firecrawl/jobs/auto) as urls, up to 10 a call, and drop rows that come back closed or not_found.

## 4. Pay band

7. Map the title to an occupation code with @[O*NET OnLine · Search occupations](alexandria:onetonline-org/occupations/search_occupations) (match closest) and pick the code whose title fits the role; say so when the nearest code is broader.
8. Read the official wage percentiles (OEWS, about a year old) for the state or ZIP with @[O*NET OnLine · Get local wages](alexandria:onetonline-org/occupations/get_local_wages).
9. For a US city, read current market percentiles with @[ZipRecruiter · Salary](alexandria:ziprecruiter-com/jobs/salary). Only when the user asks for a deeper benchmark, run @[Hirebase · Salary benchmark](alexandria:hirebase/insights/salary-benchmark), which is slow and costs far more.

## Write the shortlist

- **Shortlist:** title, company, location or remote, posted date, open or unverified, pay as posted, source and link, newest first.
- **Pay band:** official p25, median and p75 for the area, market percentiles, and where the posted ranges on the shortlist sit against them.
- **Gaps:** close matches, rows that could not be checked, and boards that returned nothing.
- **Sources:** cite every posting and figure to the capability and record it came from. Say what could not be found rather than guessing.
