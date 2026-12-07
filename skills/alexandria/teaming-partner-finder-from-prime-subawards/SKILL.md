---
name: teaming-partner-finder-from-prime-subawards
description: "Use when a small-business capture manager needs a prime to team with, or a prime needs proven subs, for an upcoming federal requirement. Reads which primes hold the work, who they actually subcontract to through FSRS subaward data, how big those subs are, and which new notices are coming, then returns a ranked teaming call list."
metadata:
  title: "Teaming partner finder from prime subawards"
  category: "government"
  source: "https://alexandria.firecrawl.dev/tools/teaming-partner-finder-from-prime-subawards"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/teaming-partner-finder-from-prime-subawards](https://alexandria.firecrawl.dev/tools/teaming-partner-finder-from-prime-subawards). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Teaming partner finder from prime subawards

For one agency and NAICS or PSC area. Prime award totals show who wins; subaward rows show who primes trust to deliver. That second list is the teaming list.

## 1. Find the primes holding the work

1. Search @[USAspending · Award search](alexandria:usaspending-gov/awards/award_search) with contract award_type_codes, the agency, naics_codes and keywords over the last three fiscal years. Keep the top primes by obligation and each **generated_unique_award_id**.
2. For any IDV (CONT_IDV_), list live task orders with @[USAspending · IDV children](alexandria:usaspending-gov/awards/idv_children) (relationship child_awards) so you work from the orders that carry money.

## 2. Read who the primes subcontract to

3. For each award or order, pull @[USAspending · Subawards](alexandria:usaspending-gov/awards/subawards): sub-recipient name, amount, action date and description. Count subs that recur across several primes; those are the market's trusted specialists.
4. Profile each recurring sub. If it is also a prime, read @[USAspending · Recipient](alexandria:usaspending-gov/recipients/recipient) for business types (8(a), WOSB, SDVOSB, HUBZone) and total obligations. Otherwise use @[People Data Labs · Company enrichment](alexandria:people-data-labs/company/enrich) for headcount and location.

## 3. Match to what is coming

5. Search @[SAM.gov · Opportunity search](alexandria:sam-gov/opportunities/search) for sources sought and presolicitations with the same agency and NAICS. Open matches in @[SAM.gov · Opportunity detail](alexandria:sam-gov/opportunities/detail) for **set_aside** and response date, and note which primes lose eligibility under that set-aside.

## Write the call list

- **Primes:** top five with obligations, award end dates and how much they sub out.
- **Proven subs:** name, primes they work for, subaward dollars, socio-economic status.
- **Fit for the next notice:** who can prime under the set-aside, and who should sub.
- **Gaps:** primes with no reported subawards (FSRS reporting is incomplete, not proof of no subs).
- **Sources:** cite award ids and subaward numbers. Say what could not be found.
