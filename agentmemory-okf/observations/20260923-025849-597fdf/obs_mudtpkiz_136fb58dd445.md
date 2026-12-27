---
type: CommandRun
title: Odyssey court search returned NameTypeKy exception
description: POST to https://odyssey.mctx.org/County/Search.aspx?ID=100 with stored ViewState/cookies
resource: agentmemory://observation/obs_mudtpkiz_136fb58dd445
tags: ["ASP.NET ViewState and EventValidation", "HTTP POST form submission", "court records search", "server-side exception handling", "commandrun"]
timestamp: 2026-09-23T08:10:42.343057+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

A POST request to the Odyssey County case search endpoint submitted party search criteria for West, James but the server returned HTTP 200 with a System.Exception stating NameTypeKy is invalid [STD]. Because the exception appears in a 349-byte response and "west" does not appear in the body, the search did not execute and no results were retrieved.

## Facts
- Curl POST used __VIEWSTATE, __EVENTVALIDATION, __VIEWSTATEGENERATOR=C9894ADB, cookies from ody_c2.txt, referer County/Search.aspx?ID=100
- Search form targeted LastName=West, FirstName=James with Criminal/Family/Civil/Probate checkboxes enabled
- HTTP response was 200 with 349 bytes downloaded; body saved to ody_res6.html
- Response contained System.Exception: NameTypeKy is invalid. [STD], indicating server-side validation rejected the NameTypeKy value
- Case-insensitive grep for "west" in ody_res6.html returned 0 matches; no search results were returned

## Concepts
- ASP.NET ViewState and EventValidation
- HTTP POST form submission
- court records search
- server-side exception handling

## Files
- `/tmp/ody_res6.html`
- `/tmp/ody_vs.txt`
- `/tmp/ody_ev.txt`
- `/tmp/ody_c2.txt`

_Importance: 3 · Confidence: 1_
