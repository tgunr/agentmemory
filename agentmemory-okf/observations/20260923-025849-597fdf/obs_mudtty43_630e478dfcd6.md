---
type: CommandRun
title: Court records search returned no results for James West
description: POST to Odyssey case search endpoint with VIEWSTATE validation
resource: agentmemory://observation/obs_mudtty43_630e478dfcd6
tags: ["web form scraping", "ASP.NET VIEWSTATE validation", "court records search", "cURL POST request", "commandrun"]
timestamp: 2026-09-23T08:14:06.577696+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A POST request was submitted to the Montgomery County Odyssey case search portal searching for party records matching "James West" across all district courts. The request included ASP.NET viewstate validation and search form fields. The server returned HTTP 200 with a small 2843-byte response containing no occurrences of "west", indicating zero search results were returned.

## Facts
- HTTP 200 response with 2843 bytes from https://odyssey.mctx.org/County/Search.aspx?ID=200
- Case-insensitive grep for 'west' in response returned 0 matches
- Search parameters: LastName=West, FirstName=James, NameTypeKy=ALIAS, courts 200-250
- VIEWSTATE and EVENTVALIDATION tokens read from ody_vs200.txt and ody_ev200.txt
- Response saved to ody_res200.html, session cookies via ody_c2.txt

## Concepts
- web form scraping
- ASP.NET VIEWSTATE validation
- court records search
- cURL POST request

## Files
- `/tmp/ody_vs200.txt`
- `/tmp/ody_ev200.txt`
- `/tmp/ody_c2.txt`
- `/tmp/ody_res200.html`

_Importance: 5 · Confidence: 1_
