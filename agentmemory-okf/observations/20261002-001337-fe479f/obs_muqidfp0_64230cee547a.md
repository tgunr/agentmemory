---
type: CommandRun
title: Enumerated FastAPI route definitions in server.py
description: grep for @app.get/post/put/delete/patch decorators in imgtagplus/server.py
resource: agentmemory://observation/obs_muqidfp0_64230cee547a
tags: ["FastAPI routes", "REST API endpoints", "route decorators", "commandrun"]
timestamp: 2026-10-02T05:14:20.722121+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

A terminal grep command enumerated all HTTP route decorators in the FastAPI application file imgtagplus/server.py. The results map out the server's REST surface area, showing endpoints for serving the UI, browsing images, managing tags, models, system status, health checks, log downloads, and server shutdown. This provides a complete inventory of the application's API endpoints for navigation or modification work.

## Facts
- Command searched imgtagplus/server.py for FastAPI route decorators (@app.get, @app.post, @app.put, @app.delete, @app.patch)
- Found 19 route definitions spanning lines 206 to 758
- GET routes include /, /api/browse, /api/images, /api/image, /api/taxonomy, /api/tags, /api/models, /api/system, /api/status, /health, /api/stream, /api/logs/download
- PUT routes include /api/tags/user, /api/tags/override, /api/tags/delete
- POST routes include /api/tags/reset-deletion, /api/stop, /api/tag
- No DELETE or PATCH routes matched the grep pattern
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork

## Concepts
- FastAPI routes
- REST API endpoints
- route decorators

## Files
- `imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
