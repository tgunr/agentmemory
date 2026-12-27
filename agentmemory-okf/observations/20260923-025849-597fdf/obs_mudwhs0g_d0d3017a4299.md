---
type: CommandRun
title: Failed Odyssey court search via ASP.NET POST with invalid SearchMode
description: Python/curl script POSTed to odyssey.mctx.org Search.aspx testing four SearchMode values
resource: agentmemory://observation/obs_mudwhs0g_d0d3017a4299
tags: ["ASP.NET WebForms ViewState/EventValidation", "curl POST form submission", "Odyssey court case search portal", "SearchMode parameter validation", "commandrun"]
timestamp: 2026-09-23T09:28:37.646740+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A Python script used curl to POST ASP.NET WebForms data to the Odyssey court portal (odyssey.mctx.org), reusing ViewState/EventValidation from temp files and a cookie jar. It attempted party searches for "West James" across many NodeID values with SearchMode set to STD, SOUND, PERSONALNAME, and empty. Every request returned HTTP 200 but only 343 bytes containing server-side validation errors ("SearchMode is invalid" / "StatusType is invalid"), and no case IDs were captured, indicating the request parameters were rejected by the server.

## Facts
- Script read ASP.NET tokens from /tmp/ur_ev.txt and /tmp/ur_vs.txt, used cookie jar /tmp/ody_u2.txt
- Target URL: https://odyssey.mctx.org/Unsecured/Search.aspx?ID=100 with Referer set to same URL
- Search fields: LastName=West, FirstName=James, ExactName=on, SearchBy=1, NameTypeKy=ALIAS, BaseConnKy=DF, CaseStatusType=AllStatusTypes
- NodeID list: 200,205,210,215,220,225,227,228,235,240,245,250,255,260,265,270,1200,2200,5100,6100,15100,25100
- Four modes tested: STD, SOUND, PERSONALNAME, empty; output saved to /tmp/ur_m_<mode>.html
- All responses: HTTP 200, download size 343 bytes
- Server errors returned: "SearchMode is invalid." for STD/SOUND/PERSONALNAME; "StatusType is invalid." for empty mode
- No CaseID values extracted (regex found none), body search index was -1 for all modes

## Concepts
- ASP.NET WebForms ViewState/EventValidation
- curl POST form submission
- Odyssey court case search portal
- SearchMode parameter validation

## Files
- `/tmp/ur_ev.txt`
- `/tmp/ur_vs.txt`
- `/tmp/ody_u2.txt`
- `/tmp/ur_m_STD.html`
- `/tmp/ur_m_SOUND.html`
- `/tmp/ur_m_PERSONALNAME.html`
- `/tmp/ur_m_empty.html`

_Importance: 5 · Confidence: 1_
