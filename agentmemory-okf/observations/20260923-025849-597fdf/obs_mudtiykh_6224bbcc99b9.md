---
type: CommandRun
title: Public records search for west, james returned zero results
description: curl fetch of Montgomery County publicsearch.us results page
resource: agentmemory://observation/obs_mudtiykh_6224bbcc99b9
tags: ["public records search", "web scraping", "embedded JSON data", "commandrun"]
timestamp: 2026-09-23T08:05:33.951524+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

A curl request fetched the Montgomery County public records search results page for the query "west, james". The request succeeded with HTTP 200 and a 98KB body. The embedded window.__data JSON shows numRecords: 0, meaning the search returned no matching records, and no service error was present.

## Facts
- Requested https://montgomery.tx.publicsearch.us/results with query=west, james, department=All, searchType=quick
- HTTP 200 response, body size 98375 bytes, saved to /tmp/ps_q.html
- Page contains embedded window.__data JSON with router location and search state
- numRecords is 0, indicating no matching records for the query
- error.hasServiceError is false; no service error reported

## Concepts
- public records search
- web scraping
- embedded JSON data

## Files
- `/tmp/ps_q.html`

_Importance: 3 · Confidence: 1_
