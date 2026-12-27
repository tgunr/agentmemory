---
type: FileRead
title: Read imgtagplus API documentation
description: /Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md
resource: agentmemory://observation/obs_muqidd72_582000e2dfe5
tags: ["FastAPI local HTTP API", "Rate limiting sliding window", "Origin validation middleware", "SSE stream endpoint", "API documentation", "fileread"]
timestamp: 2026-10-02T05:14:17.483803+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

Read the API.md documentation for the imgtagplus-fork project, which describes the local HTTP API surface exposed by imgtagplus/server.py. The doc covers base assumptions, security headers, origin validation, rate limiting, and endpoint summaries including /health, /api/models, and /api/system response shapes. Content was truncated, so later endpoint details are not captured.

## Facts
- Server binds to 127.0.0.1:5000 by default, runs FastAPI in imgtagplus/server.py, one active tagging job at a time
- Security middleware adds X-Frame-Options: DENY, X-Content-Type-Options: nosniff, Referrer-Policy: no-referrer, and restrictive CSP
- POST/PUT/DELETE require Origin from localhost or 127.0.0.1; foreign origins get HTTP 403
- Rate limits: GET /api/browse 100 req/10s, POST /api/tag 10 req/10s, GET /api/stream 5 concurrent SSE connections
- Endpoints: GET /, /static/*, /health, /api/models, /api/system, /api/status, /api/browse; POST /api/tag; GET /api/stream, /api/logs/download
- GET /health returns {"status": "ok"}; GET /api/models returns model recommendation list with id, name, min_ram_gb, key, supported fields
- GET /api/system returns hardware profile (os, arch, ram, vram, accelerator) plus models and performance_rating
- Documentation content was truncated after the /api/system section

## Concepts
- FastAPI local HTTP API
- Rate limiting sliding window
- Origin validation middleware
- SSE stream endpoint
- API documentation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md`

_Importance: 4 · Confidence: 1_
