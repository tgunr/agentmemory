---
type: CommandRun
title: Odyssey district-court party search for James West returned error page
description: curl POST to Search.aspx?ID=200 with NodeID list and party name parameters
resource: agentmemory://observation/obs_mudtuvyh_54c5aa86b503
tags: ["ASP.NET WebForms POST", "Odyssey court search", "HTTP error response", "commandrun"]
timestamp: 2026-09-23T08:14:50.436816+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

The request reached the Odyssey search endpoint successfully, but the small response contained an ASP.NET exception/error message and no "West" matches. This suggests the submitted WebForms payload or selected NodeID combination was invalid rather than returning search results.

## Facts
- HTTP status code was 200 and downloaded response size was 2843 bytes.
- Response matched "System.Exception" or "Error occurred" once.
- Response contained zero case-insensitive matches for "west".
- Query used SearchType=PARTY, SearchMode=NAME, NameTypeKy=ALIAS, BaseConnKy=DF, LastName=West, FirstName=James, and NodeID=200,210,220,230,240,250,260,270,280.
- Output was saved to ody_res202.html.

## Concepts
- ASP.NET WebForms POST
- Odyssey court search
- HTTP error response

## Files
- `ody_res202.html`

_Importance: 5 · Confidence: 1_
