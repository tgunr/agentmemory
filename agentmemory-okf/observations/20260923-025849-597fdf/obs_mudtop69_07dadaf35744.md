---
type: CommandRun
title: Odyssey court case search returns invalid SearchMode error
description: POST to odyssey.mctx.org County Search.aspx with ViewState/EventValidation tokens
resource: agentmemory://observation/obs_mudtop69_07dadaf35744
tags: ["ASP.NET ViewState and EventValidation", "web scraping / HTTP POST automation", "Odyssey case management system", "court record search", "session cookie handling", "commandrun"]
timestamp: 2026-09-23T08:10:01.709635+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A curl POST was executed against the Odyssey county case search portal to look up party "West James". Despite a 200 status, the response was a 343-byte error page stating "System.Exception: SearchMode is invalid," and no occurrences of "west" were found in the body, indicating the automated search failed before returning results.

## Facts
- Target URL: https://odyssey.mctx.org/County/Search.aspx?ID=100
- Searched party: LastName=West, FirstName=James across NodeIDs 100,105,110,120,130,140,150,160,180 (All County Courts)
- SearchType=PARTY, SearchMode=Name, NameTypeKy=P; chkCriminal, chkFamily, chkCivil, chkProbate all enabled
- Used session cookies from ody_c2.txt, ViewState from ody_vs.txt, EventValidation from ody_ev.txt
- HTTP 200 response but only 343 bytes downloaded; body contains "System.Exception: SearchMode is invalid."
- grep -ciE 'west' ody_res3.html returned 0 matches; no case results found
- Output saved to ody_res3.html in /tmp

## Concepts
- ASP.NET ViewState and EventValidation
- web scraping / HTTP POST automation
- Odyssey case management system
- court record search
- session cookie handling

## Files
- `/tmp/ody_vs.txt`
- `/tmp/ody_ev.txt`
- `/tmp/ody_c2.txt`
- `/tmp/ody_res3.html`

_Importance: 4 · Confidence: 1_
