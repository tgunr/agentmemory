---
type: CommandRun
title: Odyssey Unsecured court search returned no CaseIDs
description: POST to odyssey.mctx.org/Unsecured/Search.aspx for West James cases
resource: agentmemory://observation/obs_mudweays_363ef274b280
tags: ["Odyssey case management system court records search", "HTTP POST form submission with __VIEWSTATE/__EVENTVALIDATION", "HTML CaseID extraction via regex scraping", "commandrun"]
timestamp: 2026-09-23T09:25:55.584331+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A Python script invoked curl to POST an unsecured court case search to the Odyssey system for the name "West James" across multiple court districts. The server returned HTTP 200 with ~158KB of HTML, but the target CaseID 15683 was absent and no CaseIDs were parseable, indicating the query did not surface the expected results. This forms part of an iterative parameter-tuning effort to replicate a previously working 47KB search result against the Unsecured search endpoint.

## Facts
- HTTP 200 response, 158190 bytes downloaded to /tmp/ody_ures6.html
- Search targeted court NodeIDs 200-270, 1200-6100, 15100, 25100 with LastName=West FirstName=James ExactName=on
- CaseID 15683 not found in response (index -1); zero CaseIDs extracted from HTML
- Request reused res13-style parameters (SearchBy=1, SearchMode=STD, NameTypeKy=STD, StatusType=AllStatusTypes, SortBy=FileDate) without SearchType
- __EVENTVALIDATION read from /tmp/ur_ev.txt; cookies stored in /tmp/ody_u2.txt

## Concepts
- Odyssey case management system court records search
- HTTP POST form submission with __VIEWSTATE/__EVENTVALIDATION
- HTML CaseID extraction via regex scraping

## Files
- `/tmp/ody_ures6.html`
- `/tmp/ur_ev.txt`
- `/tmp/ody_u2.txt`
- `https://odyssey.mctx.org/Unsecured/Search.aspx?ID=100`

_Importance: 5 · Confidence: 1_
