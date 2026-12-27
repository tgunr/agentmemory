---
type: CommandRun
title: Replayed court search POST against odyssey.mctx.org
description: Python script used curl to resubmit an ASP.NET Unsecured Search.aspx request with EV token and criminal-case filters
resource: agentmemory://observation/obs_mudwi8ju_6baa0f0b21dd
tags: ["ASP.NET __EVENTVALIDATION replay", "curl POST screen scraping", "court records search", "commandrun"]
timestamp: 2026-09-23T09:28:59.079070+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A Python wrapper executed curl against https://odyssey.mctx.org/Unsecured/Search.aspx?ID=100, replaying an ASP.NET postback with event validation and criminal-case search criteria for "West, James". The request returned HTTP 200 with ~158KB of HTML, but contained no exception, no match for "15683", and no extractable CaseID values, indicating the replay did not surface the expected case results.

## Facts
- HTTP response: 200 158190 bytes
- EV token read from /tmp/ur_ev.txt; cookies stored in /tmp/ody_u2.txt
- NODES list: 200,205,210,215,220,225,227,228,235,240,245,250,255,260,265,270,,1200,2200,5100,6100,15100,25100
- Search parameters: LastName=West, FirstName=James, ExactName=on, chkCriminal=on, NodeDesc=All Courts
- No System.Exception found in response body
- String "15683" not found (index -1); no CaseID matches extracted
- Output saved to /tmp/ur_replay.html

## Concepts
- ASP.NET __EVENTVALIDATION replay
- curl POST screen scraping
- court records search

## Files
- `/tmp/ur_ev.txt`
- `/tmp/ody_u2.txt`
- `/tmp/ur_replay.html`

_Importance: 5 · Confidence: 1_
