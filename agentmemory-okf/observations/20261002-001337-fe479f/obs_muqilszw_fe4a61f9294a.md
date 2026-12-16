---
type: CommandRun
title: Grep FastAPI app routes in imgtagplus/server.py
description: Searching for @app decorators to map API endpoints
resource: agentmemory://observation/obs_muqilszw_fe4a61f9294a
tags: ["FastAPI", "REST API", "HTTP middleware", "route decorators", "commandrun"]
timestamp: 2026-10-02T05:20:51.196024+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 3
confidence: 1
---
# Summary

The user ran a grep command to identify all route definitions within the main server file. This provides a map of the available API surface area for the imgtagplus service.

## Facts
- The application uses FastAPI/Starlette based on the @app decorator pattern
- Contains various endpoints for browsing, images, taxonomy, tags, models, system, and status
- Includes middleware registration at line 179
- API endpoints cover GET, POST, and PUT methods

## Concepts
- FastAPI
- REST API
- HTTP middleware
- route decorators

## Files
- `imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
