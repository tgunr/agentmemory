---
type: CommandRun
title: Odyssey court search POST returned 343-byte page; __VIEWSTATE parse failed
description: POST to odyssey.mctx.org Search.aspx?ID=100 with cached viewstate/eventvalidation returned HTTP 200 but only 343 bytes
resource: agentmemory://observation/obs_mudu3fky_73cc37f09496
tags: ["ASP.NET __VIEWSTATE / __EVENTVALIDATION form posts", "court records web scraping", "HTTP session cookie jar and user-agent rotation", "bot-blocking / thin response detection", "commandrun"]
timestamp: 2026-09-23T08:21:29.118230+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 6
confidence: 1
---
# Summary

A script attempted to submit a court-search POST to Odyssey's Search.aspx?ID=100 using previously captured __VIEWSTATE and __EVENTVALIDATION values. The server replied 200 but with only 343 bytes, and the expected NodeID/__VIEWSTATE hidden fields were absent, so the follow-up token-extraction code crashed. This indicates the session or anti-bot mechanism rejected or redirected the request and requires re-inspection of the raw response.

## Facts
- curl to https://odyssey.mctx.org/Unsecured/Search.aspx?ID=100 returned HTTP 200 with only 343 bytes downloaded (US100B 200 343), far below a normal search page size.
- Request used cached /tmp/us_vs.txt and /tmp/us_ev.txt for __VIEWSTATE/__EVENTVALIDATION, a cookie jar ody_u2.txt, and a Chrome/126 User-Agent; NodeID list included 200 through 25100 with empty entries plus 1200, 2200, 5100, 6100, 15100.
- Regex for name="NodeID" value="..." matched nothing, so NodeID was printed as ?.
- Regex for id="__VIEWSTATE" value="..." matched None, causing AttributeError: 'NoneType' object has no attribute 'group'; the script aborted before writing /tmp/us_vs2.txt or /tmp/us_ev2.txt.
- The 343-byte response likely is a bot-block, redirect, or error page rather than a valid ASP.NET search result page, so the stale viewstate/token refresh path failed.

## Concepts
- ASP.NET __VIEWSTATE / __EVENTVALIDATION form posts
- court records web scraping
- HTTP session cookie jar and user-agent rotation
- bot-blocking / thin response detection

## Files
- `/tmp/ody_us100b.html`
- `/tmp/us_vs.txt`
- `/tmp/us_ev.txt`
- `/tmp/ody_u2.txt`

_Importance: 6 · Confidence: 1_
