---
name: austender-incumbent-and-contract-history-read
description: "Use when a bid manager at an Australian consultancy weighs an open AusTender approach to market. Reads the ATM, finds the agency's published contract notices for similar work, identifies the incumbent and contract values, and checks the incumbent's ownership through GLEIF, giving a short brief on whether to respond."
metadata:
  title: "AusTender incumbent and contract history read"
  category: "government"
  source: "https://alexandria.firecrawl.dev/tools/austender-incumbent-and-contract-history-read"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/austender-incumbent-and-contract-history-read](https://alexandria.firecrawl.dev/tools/austender-incumbent-and-contract-history-read). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# AusTender incumbent and contract history read

For one open approach to market (ATM) on AusTender. Contract notices are public; using them before writing the response is the edge.

## 1. The opportunity

1. Find the ATM with @[AusTender · Atm search](alexandria:tenders-gov-au/public-tenders/atm_search) (keyword) and open it with @[AusTender · Atm detail](alexandria:tenders-gov-au/public-tenders/atm_detail): agency, category, close date, panel or open tender, conditions for participation.

## 2. Prior contracts

2. List contract notices from the same agency and category with @[AusTender · Contracts by date](alexandria:tenders-gov-au/public-tenders/contracts_by_date) (from and to over the last three years; filter rows by agency and description).
3. Open the closest matches with @[AusTender · Contract detail](alexandria:tenders-gov-au/public-tenders/contract_detail) (cn_id): supplier, value, start and end, procurement method, amendments. An end date just before this ATM marks the likely incumbent.

## 3. Who the incumbent is

4. Search the incumbent with @[GLEIF · Search](alexandria:gleif-org/entities/search) (name, country AU). If an LEI exists, read @[GLEIF · Ultimate parent](alexandria:gleif-org/entities/ultimate_parent): a global parent can mean deep bench strength or a conflict to raise.

## Write the brief

- **Opportunity summary:** scope, method, close date.
- **History table:** cn_id, supplier, value, dates, method, amendments.
- **Incumbent read:** tenure, value growth through amendments, parent group.
- **Recommendation:** respond, partner or pass, with reasons.
- **Sources:** ATM id, cn_ids, LEI. Say what could not be found.
