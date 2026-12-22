---
type: CommandRun
title: Odyssey court search returns System.Exception error
description: cURL POST to odyssey.mctx.org/County/Search.aspx failed with invalid SearchBy
resource: agentmemory://observation/obs_mudtoij8_c7f9618211e1
tags: ["ASP.NET WebForms __VIEWSTATE and __EVENTVALIDATION", "Court case management system scraping", "cURL HTTP POST session cookie handling", "commandrun"]
timestamp: 2026-09-23T08:09:53.103351+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A cURL command submitted a party record search to the Odyssey case management system at odyssey.mctx.org, targeting James West across multiple county court nodes. The server returned HTTP 200 but only 341 bytes containing a System.Exception stating "SearchBy is invalid," meaning the POST payload lacked a required search parameter or the view state/session was not accepted. No usable search results were extracted; the response was an error page saved to ody_res2.html.

## Facts
- Executed cURL POST to https://odyssey.mctx.org/County/Search.aspx?ID=100 with __VIEWSTATE and __EVENTVALIDATION loaded from ody_vs.txt and ody_ev.txt
- Cookies managed via ody_c2.txt (-b and -c flags); Referer set to the same Search.aspx URL
- POST payload searched for party LastName=West, FirstName=James across NodeIDs 100,105,110,120,130,140,150,160,180 with criminal, family, civil, and probate checkboxes enabled
- Server returned HTTP 200 with only 341 bytes; output saved to ody_res2.html
- grep found System.Exception: SearchBy is invalid in the response, indicating missing or invalid required search parameter

## Concepts
- ASP.NET WebForms __VIEWSTATE and __EVENTVALIDATION
- Court case management system scraping
- cURL HTTP POST session cookie handling

## Files
- `ody_vs.txt`
- `ody_ev.txt`
- `ody_c2.txt`
- `ody_res2.html`

_Importance: 5 · Confidence: 1_
