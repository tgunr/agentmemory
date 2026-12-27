---
type: CommandRun
title: Odyssey ID=200 retry with county court NodeIDs
description: Post-tool attempt to search party James West across county courts using Odyssey WebForms tokens
resource: agentmemory://observation/obs_mudtwjtn_93018254c6bc
tags: ["ASP.NET WebForms postback", "__VIEWSTATE and __EVENTVALIDATION tokens", "curl cookie jar", "Odyssey court case search", "NodeID filtering", "commandrun"]
timestamp: 2026-09-23T08:16:08.023215+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A retry was issued against Odyssey's ID=200 county-courts endpoint using persisted WebForms postback tokens and a cookie jar. The POST targeted party name James West across nine NodeIDs. The server returned a small 200 page with no exception marker and one WEST occurrence, but the 4499-byte size suggests the search may not have produced substantive results.

## Facts
- Ran from /tmp with curl using a 60-second HTTP timeout and User-Agent Mozilla/5.0 Chrome/126.
- Loaded ASP.NET __VIEWSTATE from /tmp/ody_vs200.txt and __EVENTVALIDATION from /tmp/ody_ev200.txt, and used /tmp/ody_c2.txt as both cookie jar and session cookie.
- POSTed to https://odyssey.mctx.org/County/Search.aspx?ID=200 with SearchBy=1, NodeID list 100,105,110,120,130,140,150,160,180, NodeDesc All County Courts, SearchType PARTY, SearchMode NAME, NameTypeKy ALIAS, BaseConnKy DF, and status flags enabled.
- Search criteria included LastName West, FirstName James, criminal/family/civil/probate checkboxes true, SortBy fileddate, and included __VIEWSTATEGENERATOR value C9894ADB.
- Response was HTTP 200 with 4499 bytes downloaded to /tmp/ody_res204.html.
- Page checks reported 0 System.Exception matches and 1 WEST match; the small page size does not by itself confirm substantive case results.

## Concepts
- ASP.NET WebForms postback
- __VIEWSTATE and __EVENTVALIDATION tokens
- curl cookie jar
- Odyssey court case search
- NodeID filtering

## Files
- `/tmp/ody_vs200.txt`
- `/tmp/ody_ev200.txt`
- `/tmp/ody_c2.txt`
- `/tmp/ody_res204.html`

_Importance: 5 · Confidence: 1_
