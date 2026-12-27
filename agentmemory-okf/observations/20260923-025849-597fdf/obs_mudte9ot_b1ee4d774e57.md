---
type: CommandRun
title: TDCJ inmate search POST request and response inspection
description: Searched TDCJ inmate database for James West via form POST
resource: agentmemory://observation/obs_mudte9ot_b1ee4d774e57
tags: ["web scraping", "HTTP POST form submission", "session cookies", "TDCJ inmate search", "commandrun"]
timestamp: 2026-09-23T08:01:55.082572+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Extracted the TDCJ inmate search form structure from a local HTML file, established a session with cookies, then POSTed a search query for inmate James West (male). The server returned HTTP 200 with a 14865-byte response, but no matches for the name or 'no records' messages were found in the body, suggesting the search either returned no results or rendered results in a format not captured by the grep pattern.

## Facts
- Parsed search form from tdcj_start.html: form action /InmateSearch/search.action, method POST
- Form fields include page, lastName, firstName, tdcj, sid, gender, race, btnSearch
- Gender options: ALL, F (FEMALE), M (MALE); race options include ALL, I, A, B, H, W, U
- Session cookies saved to tdcj_cookies.txt via GET to https://inmate.tdcj.texas.gov/InmateSearch/start.action
- POST search submitted: lastName=West, firstName=James, gender=M, btnSearch=Search
- Response: HTTP 200, 14865 bytes saved to tdcj_res.html
- Grep for 'West|no records|not found' in tdcj_res.html returned 0 matches

## Concepts
- web scraping
- HTTP POST form submission
- session cookies
- TDCJ inmate search

## Files
- `/tmp/tdcj_start.html`
- `/tmp/tdcj_cookies.txt`
- `/tmp/tdcj_res.html`

_Importance: 5 · Confidence: 1_
