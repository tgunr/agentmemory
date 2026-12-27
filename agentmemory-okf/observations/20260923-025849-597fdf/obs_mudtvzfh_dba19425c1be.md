---
type: CommandRun
title: Odyssey county search probe for James West
description: POSTed ASP.NET WebForms search and saved response
resource: agentmemory://observation/obs_mudtvzfh_dba19425c1be
tags: ["ASP.NET WebForms postback", "curl form submission", "court records search", "commandrun"]
timestamp: 2026-09-23T08:15:41.594583+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

The command performed a stateful ASP.NET postback search using cookies from ody_c2.txt and form values from the saved page. The small response contained neither an exception nor the searched surname, suggesting no visible matching results or a non-result page.

## Facts
- Extracted __VIEWSTATE and __EVENTVALIDATION from /tmp/ody_s900.html.
- Submitted search to https://odyssey.mctx.org/County/Search.aspx?ID=900 for party name James West across all listed county court nodes and case types.
- HTTP response was 200 with 2843 bytes saved to /tmp/ody_res900.html.
- Case-insensitive grep found 0 occurrences of System.Exception and 0 occurrences of WEST in the response.

## Concepts
- ASP.NET WebForms postback
- curl form submission
- court records search

## Files
- `/tmp/ody_s900.html`
- `/tmp/ody_c2.txt`
- `/tmp/ody_res900.html`

_Importance: 4 · Confidence: 1_
