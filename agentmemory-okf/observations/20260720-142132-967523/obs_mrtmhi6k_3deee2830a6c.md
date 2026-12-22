---
type: FileRead
title: Read loadDashboard function in viewer index.html
description: Read lines 1353-1366 of /Volumes/AI/agentmemory/src/viewer/index.html
resource: agentmemory://observation/obs_mrtmhi6k_3deee2830a6c
tags: ["dashboard loading", "Promise.all parallel API requests", "frontend data fetching", "fileread"]
timestamp: 2026-07-20T19:33:40.552825+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

Read a portion of the viewer's index.html revealing the loadDashboard async function, which initializes the dashboard loading state and concurrently fetches multiple API endpoints to populate dashboard data. The read was truncated, indicating more lines follow beyond line 1366.

## Facts
- File path: /Volumes/AI/agentmemory/src/viewer/index.html
- File size: 201485 bytes, 4210 total lines
- Read offset 1353, limit 14, showing lines 1353-1366, truncated output
- Function loadDashboard() sets loading state via document.getElementById('view-dashboard').innerHTML
- Uses Promise.all to fetch in parallel: health, sessions, memories?latest=true&limit=500, graph/stats, audit?limit=5, semantic, procedural, relations, lessons

## Concepts
- dashboard loading
- Promise.all parallel API requests
- frontend data fetching

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 3 · Confidence: 1_
