---
type: CommandRun
title: Fetched ASP.NET County search page and extracted VIEWSTATE/EVENTVALIDATION tokens
description: curl to odyssey.mctx.org with cookie jar, saved HTML, parsed hidden form fields via Python regex
resource: agentmemory://observation/obs_mudtt6p6_0a583fcb9e72
tags: ["ASP.NET WebForms", "__VIEWSTATE", "__EVENTVALIDATION", "HTML hidden form field extraction", "commandrun"]
timestamp: 2026-09-23T08:13:31.046345+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Executed a terminal command that requested an ASP.NET WebForms county search page using curl with a browser user-agent and cookie persistence. The response HTML was saved and parsed with Python regular expressions to extract the __VIEWSTATE and __EVENTVALIDATION hidden field values, which were written to separate text files for reuse in subsequent postbacks.

## Facts
- HTTP GET to https://odyssey.mctx.org/County/Search.aspx?ID=200 returned HTTP 200, 157954 bytes
- Cookies stored in /tmp/ody_c2.txt, HTML saved to /tmp/ody_s200.html
- __VIEWSTATE length 164 characters saved to /tmp/ody_vs200.txt
- __EVENTVALIDATION length 48 characters saved to /tmp/ody_ev200.txt
- Command completed with exit code 0 and no errors

## Concepts
- ASP.NET WebForms
- __VIEWSTATE
- __EVENTVALIDATION
- HTML hidden form field extraction

## Files
- `/tmp/ody_c2.txt`
- `/tmp/ody_s200.html`
- `/tmp/ody_vs200.txt`
- `/tmp/ody_ev200.txt`

_Importance: 5 · Confidence: 1_
