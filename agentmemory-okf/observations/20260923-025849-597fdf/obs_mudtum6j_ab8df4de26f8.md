---
type: CommandRun
title: Court records search for James West in Montgomery County (ID=200) returned error
description: POST to odyssey.mctx.org/County/Search.aspx?ID=200 with NameTypeKy=ALIAS
resource: agentmemory://observation/obs_mudtum6j_ab8df4de26f8
tags: ["web scraping", "ASP.NET WebForms postback", "Odyssey court records portal", "commandrun"]
timestamp: 2026-09-23T08:14:37.767872+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

A POST search for criminal cases involving "James West" against Montgomery County's Odyssey portal returned an error page rather than results. The 2843-byte response contained an exception/error indicator and no "west" string, suggesting the NameTypeKy=ALIAS parameter or another form field is invalid.

## Facts
- HTTP 200, downloaded 2843 bytes to ody_res201.html
- Page contains "System.Exception" or "Error occurred" (1 match)
- No occurrence of "west" in response (0 matches), indicating no search results returned
- Search parameters: LastName=West, FirstName=James, SearchType=PARTY, SearchMode=NAME, NameTypeKy=ALIAS, BaseConnKy=DF, chkCriminal=true

## Concepts
- web scraping
- ASP.NET WebForms postback
- Odyssey court records portal

## Files
- `/tmp/ody_res201.html`

_Importance: 3 · Confidence: 1_
