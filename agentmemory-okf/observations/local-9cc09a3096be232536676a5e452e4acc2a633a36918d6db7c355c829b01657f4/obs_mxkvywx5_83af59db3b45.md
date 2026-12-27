---
type: discovery
title: xtool community search API accepts both cid and cids filters
description: Tested community/v2/web/allpage/search with laser type and machine ZY015
resource: agentmemory://observation/obs_mxkvywx5_83af59db3b45
tags: ["API parameter aliasing", "community search endpoint", "discovery"]
timestamp: 2026-12-12T20:47:27.785567+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 3
confidence: 1
---
# Summary

Two variants of the community search request body were tested to determine whether the API accepts a single cid string or a cids array. Both returned success with the same total of 1742, indicating the endpoint tolerates either form for filtering by category id.

## Facts
- Endpoint POST https://xcs-api.xtool.com/community/v2/web/allpage/search returned code 0 for both payloads
- Payload with "cid":"121" returned total 1742
- Payload with "cids":["121"] returned total 1742
- Both filter forms yield identical totals for type laser and machines ["ZY015"]

## Concepts
- API parameter aliasing
- community search endpoint

_Importance: 3 · Confidence: 1_
