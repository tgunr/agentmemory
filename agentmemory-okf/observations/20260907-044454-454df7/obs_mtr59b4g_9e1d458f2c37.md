---
type: CommandRun
title: Verified pve.polymicro.net apple-all endpoints and search API
description: HTTP probes for /, /index.html, /token, and /api/search?term=voltage&storefront=us
resource: agentmemory://observation/obs_mtr59b4g_9e1d458f2c37
tags: ["HTTP status probing", "curl", "Apple Music catalog API search", "JSON response inspection", "commandrun"]
timestamp: 2026-09-07T11:15:17.000232+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 2
confidence: 1
---
# Summary

A terminal health check probed the apple-all static/token endpoints and an API search for voltage with storefront us. All probed URLs returned HTTP 200, and the search endpoint returned a JSON fragment with two album IDs and artist-only result ordering, indicating the service and search path were reachable and functional.

## Facts
- Terminal command completed with exit code 0.
- GET https://pve.polymicro.net/apple-all/ returned HTTP 200.
- GET https://pve.polymicro.net/apple-all/index.html returned HTTP 200.
- GET https://pve.polymicro.net/apple-all/token returned HTTP 200.
- GET https://pve.polymicro.net/apple-all/api/search?term=voltage&storefront=us returned HTTP 200.
- The search response was limited to a tail fragment of 300 bytes and included album objects for IDs 1528814147 and 1777916307 under /v1/catalog/us/albums/.
- The response metadata showed results.order and results.rawOrder both as artists.

## Concepts
- HTTP status probing
- curl
- Apple Music catalog API search
- JSON response inspection

_Importance: 2 · Confidence: 1_
