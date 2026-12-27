---
type: CommandRun
title: Court case search returned empty result for West, James
description: Posted ASP.NET search form to odyssey.mctx.org; parsed HTML found no CaseID matches
resource: agentmemory://observation/obs_mudwcu24_6dd854eae3db
tags: ["web scraping", "ASP.NET ViewState EventValidation", "curl POST form submission", "HTML case ID extraction", "odyssey.mctx.org court records search", "commandrun"]
timestamp: 2026-09-23T09:24:47.016651+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A search for court case records belonging to James West (DOB 08/10–08/14/1986) was submitted via curl to the Odyssey case management system. The request returned HTTP 200 but only 343 bytes, and subsequent HTML parsing found no CaseID values and no mention of case 15683, indicating the search returned no results or an empty/error page.

## Facts
- Executed curl POST to https://odyssey.mctx.org/Unsecured/Search.aspx?ID=100 with ViewState/EventValidation from us_vs.txt and us_ev.txt
- Search criteria: party LastName=West, FirstName=James, ExactName=on, DOB 08/10/1986 to 08/14/1986, SearchType=PARTY, NodeDesc=All Courts
- HTTP response was 200 with only 343 bytes downloaded
- Python regex found zero CaseID=(\d+) matches in ody_ures2.html
- Case ID 15683 was not found in the response (index -1)
- Cookie file used: ody_u2.txt; output saved to ody_ures2.html

## Concepts
- web scraping
- ASP.NET ViewState EventValidation
- curl POST form submission
- HTML case ID extraction
- odyssey.mctx.org court records search

## Files
- `/tmp/us_vs.txt`
- `/tmp/us_ev.txt`
- `/tmp/ody_u2.txt`
- `/tmp/ody_ures2.html`

_Importance: 5 · Confidence: 1_
