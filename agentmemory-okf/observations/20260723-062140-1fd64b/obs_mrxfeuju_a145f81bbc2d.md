---
type: discovery
title: Viewer dashboard debugging guide for stuck metrics and blank graph
description: skill_view: hermes-service-debugging from references/viewer-dashboard-stuck-at-zero.md
resource: agentmemory://observation/obs_mrxfeuju_a145f81bbc2d
tags: ["API error handling", "Dashboard metrics calculation", "Graph query failure", "Silent API failure mode", "Viewer debugging", "discovery"]
timestamp: 2026-07-23T11:26:44.006509+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 5
confidence: 1
---
# Summary

Viewed a debugging reference document explaining two viewer dashboard failure modes: Token Savings stuck at 0% due to an arbitrary estimation formula requiring >25 observations per session average, and Graph tab blank due to the api() helper silently returning null on non-2xx responses. The document provides diagnostic steps and fixes including session deletion and checking GRAPH_EXTRACTION_ENABLED or bearer token auth.

## Facts
- Token Savings stat in src/viewer/index.html (line ~1446) uses toy formula: totalObs * 80 vs sessions.length * 2000, only positive when avg obs/session > 25
- api() helper in src/viewer/index.html (line ~1249) swallows non-2xx responses and returns null, causing Graph tab blank with red error banner
- Blank Graph tab causes: 503 from graphDisabledResponse() when GRAPH_EXTRACTION_ENABLED unset, or 401 from middleware::api-auth token mismatch
- "No graph data yet" message means empty corpus; auto graph/build repopulates canvas within seconds
- POST /agentmemory/sessions/<sid>/forget can delete empty sessions to fix Token Savings denominator

## Concepts
- API error handling
- Dashboard metrics calculation
- Graph query failure
- Silent API failure mode
- Viewer debugging

## Files
- `references/viewer-dashboard-stuck-at-zero.md`
- `src/viewer/index.html`

_Importance: 5 · Confidence: 1_
