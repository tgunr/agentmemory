---
type: CommandRun
title: Odyssey county court search POST returns ASP.NET form page
description: curl POST to odyssey.mctx.org/County/Search.aspx?ID=100 with NodeID/NodeDesc; HTTP 200, 158204 bytes saved to ody_s100b.html
resource: agentmemory://observation/obs_mudtn4n8_f06ab86a3bfe
tags: ["HTTP POST", "ASP.NET WebForms", "web scraping", "odyssey.mctx.org", "court records system", "commandrun"]
timestamp: 2026-09-23T08:08:48.449021+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A POST request was sent to the Odyssey court search endpoint mimicking a LaunchSearch with county court NodeIDs. The server returned a 200 with a large ASP.NET WebForms page containing standard viewstate/eventvalidation fields and court-type checkboxes, but no 'SearchCriteria' string. This indicates the response is the search form shell rather than filtered results, useful for understanding the target site's form structure for further automation.

## Facts
- Command ran in /tmp with UA 'Mozilla/5.0 Chrome/126', cookie jar ody_c2.txt, referer https://odyssey.mctx.org/County/default.aspx
- POST body: NodeID=100,105,110,120,130,140,150,160,180 and NodeDesc=All County Courts
- Response: HTTP 200, 158204 bytes downloaded, output written to ody_s100b.html
- grep -c 'SearchCriteria' returned 0 matches
- Extracted unique id attributes include __VIEWSTATE, __EVENTVALIDATION, __EVENTTARGET, __EVENTARGUMENT, __VIEWSTATEGENERATOR, AllOption, CaseSearchTable, CaseTypeIDs, chkCivil, chkCriminal, chkFamily, chkProbate variants

## Concepts
- HTTP POST
- ASP.NET WebForms
- web scraping
- odyssey.mctx.org
- court records system

## Files
- `/tmp/ody_s100b.html`
- `/tmp/ody_c2.txt`

_Importance: 5 · Confidence: 1_
