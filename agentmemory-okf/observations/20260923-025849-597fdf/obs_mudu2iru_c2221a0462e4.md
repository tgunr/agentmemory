---
type: CommandRun
title: Fetched Odyssey Unsecured Search page ID=100
description: HTTP 200 response captured; NodeID and NodeDesc fields were absent
resource: agentmemory://observation/obs_mudu2iru_c2221a0462e4
tags: ["Odyssey case search", "ASP.NET WebForms", "__VIEWSTATE", "__EVENTVALIDATION", "HTTP session cookies", "commandrun"]
timestamp: 2026-09-23T08:20:46.600731+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

The command retrieved the Odyssey unsecured search page for ID 100 and extracted its ASP.NET WebForms hidden fields. The page returned successfully, but NodeID, NodeDesc, and visible location option values were not found by the attempted regexes, so the saved HTML may need direct inspection for the available search controls.

## Facts
- Command changed to /tmp and requested https://odyssey.mctx.org/Unsecured/Search.aspx?ID=100 with a Mozilla user agent and cookie jar ody_u2.txt
- HTTP response was 200 with 157996 bytes downloaded to /tmp/ody_us100.html
- Regex did not find name="NodeID" or name="NodeDesc" values
- __VIEWSTATE length was 164 characters and was saved to /tmp/us_vs.txt
- __EVENTVALIDATION length was 48 characters and was saved to /tmp/us_ev.txt
- __VIEWSTATEGENERATOR value was 08B92D09
- No <option value="..."> entries were printed by the location-options regex

## Concepts
- Odyssey case search
- ASP.NET WebForms
- __VIEWSTATE
- __EVENTVALIDATION
- HTTP session cookies

## Files
- `/tmp/ody_us100.html`
- `/tmp/us_vs.txt`
- `/tmp/us_ev.txt`
- `/tmp/ody_u2.txt`

_Importance: 4 · Confidence: 1_
