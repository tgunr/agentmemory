---
type: CommandRun
title: Court records search fails with SearchType is invalid error
description: POST to odyssey.mctx.org Search.aspx with LastName=West FirstName=James returned 343-byte error page
resource: agentmemory://observation/obs_mudwdxcd_fcd13ea68a25
tags: ["ASP.NET WebForms ViewState", "web scraping court records", "HTTP POST form submission", "commandrun"]
timestamp: 2026-09-23T09:25:37.930929+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A curl request to the Odyssey court search endpoint submitted party search fields with SearchType=PARTY and SearchMode=STD. The server returned a 343-byte ASP.NET exception page stating SearchType is invalid, and no CaseID values were extracted from the HTML. This indicates the search form still has an invalid parameter combination despite fixing the earlier SearchMode error.

## Facts
- curl POST sent to https://odyssey.mctx.org/Unsecured/Search.aspx?ID=100 with __VIEWSTATE, __VIEWSTATEGENERATOR=08B92D09, __EVENTVALIDATION loaded from files
- Search parameters included SearchMode=STD, SearchType=PARTY, LastName=West, FirstName=James, CaseStatusType=1, SortBy=casenumber, SearchSubmit=Search
- Server responded HTTP 200 with 343 bytes containing System.Exception: SearchType is invalid and a Back link to Search.aspx
- Python regex found zero CaseID matches in response body (CaseIDs: [])
- Prior attempt failed with SearchMode is invalid; fixing SearchMode=STD exposed SearchType validation failure

## Concepts
- ASP.NET WebForms ViewState
- web scraping court records
- HTTP POST form submission

## Files
- `/tmp/ody_ures5.html`
- `/tmp/ur_vs.txt`
- `/tmp/ur_ev.txt`
- `/tmp/ody_u2.txt`

_Importance: 5 · Confidence: 1_
