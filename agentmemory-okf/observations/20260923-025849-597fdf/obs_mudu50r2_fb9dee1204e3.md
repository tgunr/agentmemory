---
type: CommandRun
title: Odyssey court records party search via cURL
description: Searched Montgomery County TX Odyssey system for defendant West, James
resource: agentmemory://observation/obs_mudu50r2_fb9dee1204e3
tags: ["web scraping", "ASP.NET ViewState", "court records search", "Odyssey case management", "cURL HTTP POST", "commandrun"]
timestamp: 2026-09-23T08:22:43.210797+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A cURL command posted an ASP.NET search form to the Odyssey court system to look up party records for "West, James". The request reused previously captured ViewState, EventValidation, and cookies. The HTML response contained 6 case records with no server errors, including felony charges for theft and controlled substance possession across multiple district courts, with one case still pending.

## Facts
- HTTP POST to https://odyssey.mctx.org/Unsecured/Search.aspx?ID=100 returned HTTP 200, 7586 bytes
- Used stored __VIEWSTATE and __EVENTVALIDATION from us_vs.txt and us_ev.txt with cookie file ody_u2.txt
- Search criteria: LastName=West, FirstName=James, NameTypeKy=ALIAS, all criminal/family/civil/probate statuses checked
- Parsed output shows Record Count: 6 cases
- No System.Exception errors found in response (count 0)
- Results include defendants: SMITH, RALPH THOMAS; WEST, JAMES CLEVELAND; West, James Andrew Riley; WEST, JAMES EDWARD, Jr.
- Case numbers include 13-03-03332, 22-12-17051, 24-10-15683, 25-11-18370, 26-06-10983 with statuses Disposed and Pending

## Concepts
- web scraping
- ASP.NET ViewState
- court records search
- Odyssey case management
- cURL HTTP POST

## Files
- `/tmp/us_vs.txt`
- `/tmp/us_ev.txt`
- `/tmp/ody_u2.txt`
- `/tmp/ody_ures1.html`

_Importance: 5 · Confidence: 1_
