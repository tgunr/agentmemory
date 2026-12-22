---
type: Search
title: FastAPI route discovery in server.py
description: Searched @app route decorators in imgtagplus server
resource: agentmemory://observation/obs_muqigo2d_556b1024a175
tags: ["FastAPI routes", "API endpoint discovery", "search"]
timestamp: 2026-10-02T05:16:51.539299+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 4
confidence: 1
---
# Summary

A search for FastAPI route decorators in server.py returned 18 matches, mapping the application's API surface area. The routes cover image browsing, tag management (CRUD), model/system info, health checks, and server lifecycle operations like /api/stop.

## Facts
- 18 route decorators found in server.py
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Search pattern: @app\.(get|put|post|delete)\(
- Routes span lines 206-758 across GET, PUT, and POST methods
- Key endpoints include /api/images, /api/tags, /api/system, /api/stop, /health

## Concepts
- FastAPI routes
- API endpoint discovery

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
