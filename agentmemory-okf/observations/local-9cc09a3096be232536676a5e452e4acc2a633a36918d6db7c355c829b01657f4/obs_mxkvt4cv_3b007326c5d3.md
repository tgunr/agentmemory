---
type: CommandRun
title: XTool community search API parameter probing
description: curl POST tests against /community/v2/web/allpage/search with various laser filter bodies
resource: agentmemory://observation/obs_mxkvt4cv_3b007326c5d3
tags: ["API parameter testing", "XCS API", "xtool community search", "请求参数探测", "commandrun"]
timestamp: 2026-12-12T20:42:57.487755+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

Ran six curl POST requests to the XTool community search API to determine how different filter parameters affect result counts. The base laser catalog has 113,962 items; machine-specific filtering significantly narrows results, while slugs/cid/category parameters either have no effect or are invalid.

## Facts
- Endpoint: https://xcs-api.xtool.com/community/v2/web/allpage/search
- Base query type=laser, types=[laser] returns total: 113962
- Adding machines:[\"ZY015\"], alsoShowCompatible:true reduces total to 75864
- Adding machines:[96], alsoShowCompatible:false reduces total to 4307
- slugs:[\"home-decor\"] returns total: 113962 (no filtering effect)
- cid:\"home-decor\" returns total: 113962 (no filtering effect)
- category:\"home-decor\" returns total: None (parameter not recognized)
- All requests used pageSize=1, current=1, Content-Type: application/json

## Concepts
- API parameter testing
- XCS API
- xtool community search
- 请求参数探测

## Files
- `/tmp/atomm`

_Importance: 5 · Confidence: 1_
