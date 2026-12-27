---
type: CommandRun
title: Probe Tyler Tech portal Dashboard 29 and SmartSearch endpoints
description: Both endpoints returned error status codes; no SmartSearch/Search links found in HTML
resource: agentmemory://observation/obs_mudw2zjg_19cbebbf4dc1
tags: ["HTTP 405 Method Not Allowed", "HTTP 500 Internal Server Error", "web scraping", "session cookies", "Tyler Tech portal", "commandrun"]
timestamp: 2026-09-23T09:17:07.561781+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Two portal endpoints were probed to locate Smart Search entry points. Dashboard 29 returned 405 Method Not Allowed, suggesting it requires a POST or different HTTP method, while the SmartSearch page itself returned 500 Internal Server Error, indicating server-side failure possibly due to missing form state or authentication. Neither response contained navigable SmartSearch/Search links, so the endpoint structure remains unresolved.

## Facts
- GET https://portal-txpotter.tylertech.cloud/Portal/Home/Dashboard/29 returned HTTP 405 (2344 bytes)
- GET https://portal-txpotter.tylertech.cloud/Portal/SmartSearch/SmartSearch returned HTTP 500 (12749 bytes)
- Regex scan of both saved HTML files found no href/action URLs containing 'SmartSearch' or 'Search'
- Session cookies maintained via pp_c.txt across both requests

## Concepts
- HTTP 405 Method Not Allowed
- HTTP 500 Internal Server Error
- web scraping
- session cookies
- Tyler Tech portal

## Files
- `/tmp/pp_d29.html`
- `/tmp/pp_ss.html`
- `/tmp/pp_c.txt`

_Importance: 5 · Confidence: 1_
