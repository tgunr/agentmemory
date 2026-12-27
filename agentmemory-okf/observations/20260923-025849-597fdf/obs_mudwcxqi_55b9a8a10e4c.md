---
type: CommandRun
title: ASP.NET SearchMode invalid error in ures2 response
description: Terminal compared 47KB ures1 success vs 343B ures2 error from /tmp/ody_ures2.html
resource: agentmemory://observation/obs_mudwcxqi_55b9a8a10e4c
tags: ["ASP.NET WebForms", "SearchMode parameter validation", "HTTP response size comparison", "commandrun"]
timestamp: 2026-09-23T09:24:51.783540+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A terminal command inspected /tmp/ody_ures2.html, revealing that a web request (likely ures2) failed with an ASP.NET System.Exception stating "SearchMode is invalid." The previous ures1 request using EV2 from us_ev.txt succeeded with 47KB of data, but this attempt returned only 343 bytes of error HTML. The error originates in the casesearchresults.aspx render control, suggesting an invalid SearchMode parameter was sent in the request.

## Facts
- Command ran in /tmp, read VS from us_vs.txt and EV from us_ev.txt
- Previous ures1 success used EV2 from us_ev.txt and returned 47KB of data
- Current ures2 response is only 343 bytes, indicating an error page
- Error: System.Exception: SearchMode is invalid
- Stack trace: ASP.casesearchresults_aspx.__Render__control1(HtmlTextWriter __w, Control parameterContainer)
- Error page contains back link to Search.aspx and references CSS/PublicAccess.css
- Error content captured from first 340 characters of /tmp/ody_ures2.html

## Concepts
- ASP.NET WebForms
- SearchMode parameter validation
- HTTP response size comparison

## Files
- `/tmp/ody_ures2.html`
- `/tmp/us_vs.txt`
- `/tmp/us_ev.txt`

_Importance: 4 · Confidence: 1_
