---
type: CommandRun
title: Court search POST returned NameTypeKy error
description: curl POST to odyssey.mctx.org County Search.aspx
resource: agentmemory://observation/obs_mudtph1n_f6c335b14e10
tags: ["HTTP POST", "ASP.NET ViewState", "web scraping", "court records search", "NameTypeKy validation error", "commandrun"]
timestamp: 2026-09-23T08:10:37.831479+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A curl POST was sent to the Odyssey court search endpoint with party search parameters for James West. The server returned HTTP 200 but with a System.Exception stating NameTypeKy is invalid, and no matches for west were found in the 346-byte response, indicating the search failed due to a missing or invalid hidden form field.

## Facts
- POSTed to https://odyssey.mctx.org/County/Search.aspx?ID=100 with __VIEWSTATE, __EVENTVALIDATION, __VIEWSTATEGENERATOR from saved files
- Search parameters: LastName=West, FirstName=James, NodeIDs 100,105,110,120,130,140,150,160,180, Criminal/Family/Civil/Probate checkboxes enabled
- Response: HTTP 200, body size 346 bytes, saved to ody_res5.html
- HTML contained System.Exception: NameTypeKy is invalid.
- grep -ci west returned 0 matches in ody_res5.html
- Used cookies ody_c2.txt, referer Search.aspx?ID=100, UA Mozilla/5.0 Chrome/126

## Concepts
- HTTP POST
- ASP.NET ViewState
- web scraping
- court records search
- NameTypeKy validation error

## Files
- `ody_vs.txt`
- `ody_ev.txt`
- `ody_c2.txt`
- `ody_res5.html`

_Importance: 5 · Confidence: 1_
