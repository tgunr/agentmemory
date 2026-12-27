---
type: CommandRun
title: Odyssey party search returned 422-byte response, zero 'west' matches
description: POST to odyssey.mctx.org/County/Search.aspx?ID=100 searching party West, James
resource: agentmemory://observation/obs_mudtpsa5_7585b8177ca3
tags: ["HTTP POST", "ASP.NET ViewState", "EventValidation", "web scraping", "case management system", "Odyssey portal", "commandrun"]
timestamp: 2026-09-23T08:10:52.390746+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A POST request was sent to the Odyssey case management search endpoint with ASP.NET ViewState and EventValidation tokens from prior files, searching for party "West, James" as an alias across nine county court nodes with criminal, family, civil, and probate case types enabled. The server returned HTTP 200 but only 422 bytes and zero occurrences of "west", indicating the response was likely an error page, session redirect, or empty result rather than actual search results.

## Facts
- HTTP status 200, 422 bytes downloaded to ody_res7.html
- grep -ciE 'west' ody_res7.html returned 0 matches
- No System.Exception or title match lines printed before the count
- Search parameters: NameTypeKy=ALIAS, LastName=West, FirstName=James, NodeID=100,105,110,120,130,140,150,160,180
- Court types checked: Criminal, Family, Civil, Probate
- Used __VIEWSTATE and __EVENTVALIDATION read from ody_vs.txt and ody_ev.txt; cookies stored in ody_c2.txt

## Concepts
- HTTP POST
- ASP.NET ViewState
- EventValidation
- web scraping
- case management system
- Odyssey portal

## Files
- `/tmp/ody_vs.txt`
- `/tmp/ody_ev.txt`
- `/tmp/ody_c2.txt`
- `/tmp/ody_res7.html`
- `https://odyssey.mctx.org/County/Search.aspx?ID=100`

_Importance: 4 · Confidence: 1_
