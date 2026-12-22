---
type: CommandRun
title: curl POST search to Odyssey county records portal
description: Submitted ASP.NET Web Forms search for LastName=West FirstName=James to odyssey.mctx.org
resource: agentmemory://observation/obs_mudtnlig_fbd861d7cf4c
tags: ["web scraping", "ASP.NET Web Forms postback (__VIEWSTATE, __EVENTVALIDATION)", "curl HTTP POST with session cookies", "consulta de registros judiciales del condado", "commandrun"]
timestamp: 2026-09-23T08:09:10.306692+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A curl command performed an authenticated ASP.NET Web Forms postback to the Odyssey county portal search page, submitting a name search for James West. The small 343-byte response with zero occurrences of "west" suggests the result was likely a login/redirect page or an empty/no-results page rather than a populated search results list.

## Facts
- Command read __VIEWSTATE from ody_vs.txt and __EVENTVALIDATION from ody_ev.txt, reused cookies from ody_c2.txt
- POST sent to https://odyssey.mctx.org/County/Search.aspx?ID=100 with SearchMode=LastName, LastName=West, FirstName=James, SearchSubmit=Search
- Response saved to ody_res.html; HTTP status 200, download size 343 bytes
- grep for <title> returned no match; grep -ciE 'west' returned 0 occurrences

## Concepts
- web scraping
- ASP.NET Web Forms postback (__VIEWSTATE, __EVENTVALIDATION)
- curl HTTP POST with session cookies
- consulta de registros judiciales del condado

## Files
- `/tmp/ody_vs.txt`
- `/tmp/ody_ev.txt`
- `/tmp/ody_c2.txt`
- `/tmp/ody_res.html`

_Importance: 5 · Confidence: 1_
