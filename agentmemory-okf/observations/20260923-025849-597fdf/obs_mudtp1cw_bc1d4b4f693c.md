---
type: CommandRun
title: Failed party search returns System.Exception error
description: curl POST to odyssey.mctx.org County Search.aspx returned HTTP 200 with exception
resource: agentmemory://observation/obs_mudtp1cw_bc1d4b4f693c
tags: ["HTTP POST", "ASP.NET ViewState", "web scraping", "court records search", "System.Exception", "commandrun"]
timestamp: 2026-09-23T08:10:17.500531+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

The terminal ran a curl POST request to the Odyssey county search endpoint with party search parameters for James West across multiple court nodes. Despite an HTTP 200 status, the response was only 341 bytes and contained a System.Exception stating "SearchBy is invalid," meaning the search was malformed or rejected by the server. No occurrences of "west" appear in the response body.

## Facts
- Executed curl POST to https://odyssey.mctx.org/County/Search.aspx?ID=100 with party search parameters
- Used __VIEWSTATE and __EVENTVALIDATION loaded from ody_vs.txt and ody_ev.txt
- Searched for LastName=West FirstName=James across nodes 100,105,110,120,130,140,150,160,180
- Response: HTTP 200, 341 bytes downloaded, saved to ody_res4.html
- Body contains "System.Exception: SearchBy is invalid." indicating request was rejected
- grep -ciE 'west' ody_res4.html returned 0 matches

## Concepts
- HTTP POST
- ASP.NET ViewState
- web scraping
- court records search
- System.Exception

## Files
- `ody_res4.html`
- `ody_vs.txt`
- `ody_ev.txt`
- `ody_c2.txt`

_Importance: 5 · Confidence: 1_
