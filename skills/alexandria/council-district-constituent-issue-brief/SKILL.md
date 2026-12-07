---
name: council-district-constituent-issue-brief
description: "Use when a Seattle city council legislative aide prepares for a constituent meeting or neighbourhood walk. Maps an address to its council district and member, pulls the member's recent statements, counts open 311 and code-violation records nearby from city open data, and adds local demographics, giving the aide a sourced one-pager."
metadata:
  title: "Council district constituent issue brief"
  category: "government"
  source: "https://alexandria.firecrawl.dev/tools/council-district-constituent-issue-brief"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/council-district-constituent-issue-brief](https://alexandria.firecrawl.dev/tools/council-district-constituent-issue-brief). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Council district constituent issue brief

For one address or neighbourhood in Seattle and an upcoming meeting. The aide needs to know whose district it is, what the member has said and what residents keep reporting.

## 1. Whose district

1. Geocode the address with @[OpenStreetMap · Geocode](alexandria:openstreetmap-org/places/geocode). Carry **lat** and **lon**.
2. Map it with @[City of Seattle · Find district](alexandria:seattle-gov/seattle-city-government/find_district): district number and councilmember.
3. Read the member's record with @[City of Seattle · Councilmember](alexandria:seattle-gov/seattle-city-government/councilmember) and recent statements with @[City of Seattle · Council news](alexandria:seattle-gov/seattle-city-government/council_news) (search the neighbourhood or topic).

## 2. What residents report

4. Find Seattle's 311 or code-compliance dataset with @[Socrata · Search datasets](alexandria:socrata-com/open-data/search_datasets) (domain data.seattle.gov, query "customer service requests" or "code complaints").
5. Read its columns with @[Socrata · Describe dataset](alexandria:socrata-com/open-data/describe_dataset), then count recent records near the point by category with @[Socrata · Query dataset](alexandria:socrata-com/open-data/query_dataset) (where on date and location, group by type).

## 3. Who lives there

6. Pull tract-level population, renter share and median income with @[US Census Bureau · Data](alexandria:census-gov/census/data) (acs/acs5) after resolving the tract with @[US Census Bureau · Geographies](alexandria:census-gov/census/geographies).

## Write the brief

- **Header:** district, member, meeting purpose.
- **Top five issues** by 90-day request count, with open versus closed.
- **What the member has said** on those issues, dated.
- **Neighbourhood profile:** population, renter share, income, with ACS vintage.
- **Sources:** dataset ids, query filters, news URLs, ACS tables. Say what could not be found or which datasets were stale.
