---
type: FileRead
title: FastAPI tag management API endpoints in server.py
description: imgtagplus/server.py lines 400-531 via terminal sed
resource: agentmemory://observation/obs_muqiyiwc_b82e7179e912
tags: ["FastAPI", "REST API", "rate limiting", "sidecar state management", "tag mutation", "fileread"]
timestamp: 2026-10-02T05:30:44.648904+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

The terminal command extracted FastAPI route definitions from imgtagplus/server.py showing the tag management API. Endpoints handle taxonomy retrieval, tag viewing, and tag mutations (user tags, overrides, deletions) through a shared _mutate_tags helper with per-endpoint rate limiting and TaxonomyError-to-HTTP-400 translation.

## Facts
- GET /api/taxonomy returns full axes/keys/labels/precedence summary, rate limit 100
- GET /api/tags returns effective tags for one image, rate limit 200
- PUT /api/tags/user assigns a user tag on an axis and clears deletions for that axis
- PUT /api/tags/override overrides current axis value, requires existing value, 400 otherwise
- PUT /api/tags/delete deletes tag on an axis, persists in sidecar
- _mutate_tags is the shared write path: validate, load sidecar, mutate, save; TaxonomyError maps to HTTP 400
- Rate limit exceeded raises HTTPException 429; mutation endpoints have rate limit 60
- Source file: imgtagplus/server.py, workdir /Users/davec/Desktop/DXF/imgtagplus-fork

## Concepts
- FastAPI
- REST API
- rate limiting
- sidecar state management
- tag mutation

## Files
- `imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
