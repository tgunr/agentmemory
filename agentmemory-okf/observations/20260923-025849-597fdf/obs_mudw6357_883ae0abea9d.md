---
type: discovery
title: Texas court and jail endpoint reconnaissance
description: curl probe of txcourts.gov case search and randallso.gov jail roster
resource: agentmemory://observation/obs_mudw6357_883ae0abea9d
tags: ["web scraping", "endpoint discovery", "public records", "HTML link extraction", "discovery"]
timestamp: 2026-09-23T09:19:32.200217+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

Ran curl reconnaissance against the Texas courts public case search page and the Randall County jail inmates page to discover search endpoints and inmate lookup links. The OCA page returned 404 but exposed a search result form action, while the Randall County jail page loaded successfully and revealed inmate-related navigation. Results were saved to /tmp/oca_home.html and /tmp/randall_jail.html for further parsing.

## Facts
- Custom user agent Mozilla/5.0 Chrome/126 used for both requests
- https://www.txcourts.gov/public-case-search/ returned HTTP 404, size 22206 bytes
- OCA page contains form action="/search-result-page.aspx" indicating a search endpoint
- https://www.randallso.gov/inmates returned HTTP 200, size 125709 bytes
- Randall jail page links include /inmateMail and /inmates

## Concepts
- web scraping
- endpoint discovery
- public records
- HTML link extraction

## Files
- `/tmp/oca_home.html`
- `/tmp/randall_jail.html`

_Importance: 4 · Confidence: 1_
