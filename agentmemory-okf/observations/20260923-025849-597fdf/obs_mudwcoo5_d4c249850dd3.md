---
type: CommandRun
title: Refresh ASP.NET session tokens and re-POST search on odyssey.mctx.org
description: State chain: curl search page, extract __VIEWSTATE/__EVENTVALIDATION, persist tokens
resource: agentmemory://observation/obs_mudwcoo5_d4c249850dd3
tags: ["ASP.NET WebForms view state", "session cookie management", "web scraping state chain", "commandrun"]
timestamp: 2026-09-23T09:24:40.033275+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A shell command chain refreshed the session on an ASP.NET WebForms site (odyssey.mctx.org), re-fetched the search page, and used Python regex to extract and persist the __VIEWSTATE, __EVENTVALIDATION, and __VIEWSTATEGENERATOR tokens. This maintains the state chain needed for subsequent CaseDetail requests, with cookies carried across calls via a Netscape-format cookie jar.

## Facts
- HTTP 200 response, 157996 bytes downloaded from https://odyssey.mctx.org/Unsecured/Search.aspx?ID=100
- Extracted __VIEWSTATE length 164, __EVENTVALIDATION length 48, __VIEWSTATEGENERATOR 08B92D09
- Session cookies maintained via /tmp/ody_u2.txt cookie jar (-b/-c flags)
- Updated tokens written back to /tmp/us_vs.txt and /tmp/us_ev.txt for subsequent requests
- Exit code 0, no errors

## Concepts
- ASP.NET WebForms view state
- session cookie management
- web scraping state chain

## Files
- `/tmp/us_vs.txt`
- `/tmp/us_ev.txt`
- `/tmp/ody_u2.txt`
- `/tmp/ody_us100.html`

_Importance: 5 · Confidence: 1_
