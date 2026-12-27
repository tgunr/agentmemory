---
type: CommandRun
title: Odyssey district court search returned public access error
description: Attempted a district court party search on Odyssey ID=200 after a prior county-ID search succeeded
resource: agentmemory://observation/obs_mudtwxv1_c477d2a9255d
tags: ["Odyssey case search", "ASP.NET Web Forms VIEWSTATE EVENTVALIDATION", "court party search", "HTTP POST cookie session", "public access error", "commandrun"]
timestamp: 2026-09-23T08:16:26.218646+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A district-court party search was attempted on the Odyssey ID=200 endpoint after a county-ID search succeeded. The POST returned HTTP 200 but a small 2843-byte error page indicating Public Access Error, so no case results or Record Count were available. This suggests the district NodeIDs or request parameters were rejected by the public access interface.

## Facts
- Ran a curl POST from /tmp using saved ASP.NET viewstate and eventvalidation values and cookie jar ody_c2.txt with user agent Mozilla/5.0 Chrome/126
- Target was https://odyssey.mctx.org/County/Search.aspx?ID=200 with SearchBy=1, NodeID=200,210,220,230,240,250,260,270,280, NodeDesc=All District Courts, SearchType=PARTY, SearchMode=NAME, NameTypeKy=ALIAS, BaseConnKy=DF, LastName=West, FirstName=James, CaseStatusType=0, StatusType=true, AllStatusTypes=true, ShowInactive=false, SortBy=fileddate, and criminal family civil probate checkboxes all true
- Request label was R206 and the response was HTTP 200 with 2843 bytes downloaded
- grep for System.Exception returned count 0, but the HTML contained Public Access Error and An error occurred while processing your request
- Extracted page text showed Odyssey User, SiteID Configured (PROD2023), Mode ISAPI, Redaction Show All, Location ODY2023PROD, and Transport http:// truncated; no Record Count value was found
- Context: prior R204 county IDs on the ID=200 endpoint worked; this attempt tried district IDs with all case-type checkboxes true

## Concepts
- Odyssey case search
- ASP.NET Web Forms VIEWSTATE EVENTVALIDATION
- court party search
- HTTP POST cookie session
- public access error

## Files
- `/tmp/ody_res206.html`

_Importance: 4 · Confidence: 1_
