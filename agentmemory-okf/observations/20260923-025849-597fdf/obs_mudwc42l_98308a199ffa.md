---
type: CommandRun
title: TDCJ offender info URLs return 404
description: Shell loop fetched two Texas TDCJ pages searching for offender/release/parole links
resource: agentmemory://observation/obs_mudwc42l_98308a199ffa
tags: ["web scraping", "HTTP 404", "offender search", "TDCJ Texas", "commandrun"]
timestamp: 2026-09-23T09:24:13.337489+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

A shell loop fetched two TDCJ Texas government pages to discover offender search, parole, or release-related links. Both URLs returned HTTP 404 with identical 5145-byte responses, indicating the pages have moved or been removed, so no useful links were extracted.

## Facts
- https://www.tdcj.texas.gov/offender_info/index.html returned HTTP 404 with 5145 bytes
- https://www.tdcj.texas.gov/kss_online.html returned HTTP 404 with 5145 bytes
- curl used User-Agent 'Mozilla/5.0 Chrome/126' with 40s timeout per request
- grep searched href attributes for histor|releas|parole|offender search terms; no matches extracted due to 404s

## Concepts
- web scraping
- HTTP 404
- offender search
- TDCJ Texas

## Files
- `/tmp/t.html`

_Importance: 3 · Confidence: 1_
