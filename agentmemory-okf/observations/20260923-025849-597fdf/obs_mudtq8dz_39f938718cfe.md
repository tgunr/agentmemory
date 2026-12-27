---
type: CommandRun
title: Odyssey court case search returned invalid StatusType error
description: POST to odyssey.mctx.org/County/Search.aspx with form data
resource: agentmemory://observation/obs_mudtq8dz_39f938718cfe
tags: ["web form scraping", "ASP.NET ViewState", "court records search", "HTTP POST", "commandrun"]
timestamp: 2026-09-23T08:11:13.270508+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A curl POST request was made to the Odyssey county court search endpoint with form data for a party name search (West, James). The server returned HTTP 200 but only 343 bytes containing a System.Exception about an invalid StatusType, indicating the search parameters were rejected. No matching results were found (0 occurrences of 'west'), suggesting the query failed before returning any case data.

## Facts
- HTTP response: 200 OK, 343 bytes downloaded
- Response contains System.Exception: StatusType is invalid error from ASP.casesearchresult
- Zero occurrences of 'west' found in response body
- Request used ViewState, EventValidation, and ViewStateGenerator from saved files
- Search parameters included LastName=West, FirstName=James, multiple case types checked
- Referer header set to https://odyssey.mctx.org/County/Search.aspx?ID=100

## Concepts
- web form scraping
- ASP.NET ViewState
- court records search
- HTTP POST

## Files
- `/tmp/ody_vs.txt`
- `/tmp/ody_ev.txt`
- `/tmp/ody_c2.txt`
- `/tmp/ody_res9.html`

_Importance: 5 · Confidence: 1_
