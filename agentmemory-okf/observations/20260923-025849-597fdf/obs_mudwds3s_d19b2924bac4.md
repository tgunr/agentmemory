---
type: CommandRun
title: Odyssey court search returned no results
description: POST to Search.aspx with West/James query returned 343 bytes, no CaseIDs found
resource: agentmemory://observation/obs_mudwds3s_d19b2924bac4
tags: ["web scraping", "ASP.NET ViewState", "curl POST form submission", "Odyssey court portal case search", "commandrun"]
timestamp: 2026-09-23T09:25:31.139200+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A POST search was submitted against the Odyssey court portal for case party "James West" across all court nodes using captured ASP.NET ViewState and validation tokens. The server returned HTTP 200 but only 343 bytes of content, and the response contained no CaseID references or the expected case number 15683, indicating either no matching results, a redirect/captcha page, or an invalid session state.

## Facts
- Executed curl POST to https://odyssey.mctx.org/Unsecured/Search.aspx?ID=100 with ASP.NET __VIEWSTATE, __VIEWSTATEGENERATOR=08B92D09, and __EVENTVALIDATION
- Search parameters: LastName=West, FirstName=James, NodeDesc=All Courts, CaseStatusType=1, SortBy=casenumber
- HTTP response: 200 OK, 343 bytes downloaded into /tmp/ody_ures4.html
- Python parse found no '15683' match and zero CaseID=(\d+) matches in response HTML
- Session cookies read from/written to /tmp/ody_u2.txt; VIEWSTATE from /tmp/ur_vs.txt, EVENTVALIDATION from /tmp/ur_ev.txt

## Concepts
- web scraping
- ASP.NET ViewState
- curl POST form submission
- Odyssey court portal case search

## Files
- `/tmp/ody_ures4.html`
- `/tmp/ur_vs.txt`
- `/tmp/ur_ev.txt`
- `/tmp/ody_u2.txt`

_Importance: 5 · Confidence: 1_
