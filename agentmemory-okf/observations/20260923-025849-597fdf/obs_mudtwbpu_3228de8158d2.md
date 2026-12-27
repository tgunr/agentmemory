---
type: CommandRun
title: Odyssey court party search attempt for James West
description: POST to County/Search.aspx?ID=200 returned a 2843-byte page with no System.Exception markers and no WEST matches.
resource: agentmemory://observation/obs_mudtwbpu_3228de8158d2
tags: ["court records search", "Odyssey mctx portal", "ASP.NET WebForms postback", "__VIEWSTATE", "__EVENTVALIDATION", "party name search", "commandrun"]
timestamp: 2026-09-23T08:15:57.519465+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

The agent attempted a focused Odyssey county court party search for James West in District Courts, reusing an existing session and WebForms postback tokens. The endpoint returned a very small success-status page with no exception text and no matching name, suggesting either no results or a non-results page rather than a server error.

## Facts
- Ran in /tmp using curl with saved ASP.NET viewstate/eventvalidation from ody_vs200.txt and ody_ev200.txt and cookie jar ody_c2.txt.
- Used User-Agent 'Mozilla/5.0 Chrome/126' and referer https://odyssey.mctx.org/County/Search.aspx?ID=200, posting to the same Search.aspx?ID=200 endpoint with __VIEWSTATEGENERATOR=C9894ADB.
- Party search parameters included SearchBy=1, NodeID=200, NodeDesc=District Courts, SearchType=PARTY, SearchMode=NAME, NameTypeKy=ALIAS, BaseConnKy=DF, LastName=West, FirstName=James, chkCriminal=true, SortBy=fileddate, and SearchSubmit=Search.
- Other filters set CaseStatusType=0, StatusType=true, AllStatusTypes=true, ShowInactive=false, RequireFirstName=false, with blank middle name, date of birth, driver license, case/citation values, and date-filed range.
- Response was HTTP 200 with 2843 bytes downloaded; grep found 0 occurrences of System.Exception and 0 occurrences of WEST; exit code 0.

## Concepts
- court records search
- Odyssey mctx portal
- ASP.NET WebForms postback
- __VIEWSTATE
- __EVENTVALIDATION
- party name search

## Files
- `/tmp/ody_res203.html`
- `/tmp/ody_vs200.txt`
- `/tmp/ody_ev200.txt`
- `/tmp/ody_c2.txt`

_Importance: 4 · Confidence: 1_
