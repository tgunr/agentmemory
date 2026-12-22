---
type: FileRead
title: Read tag management API endpoints in server.py
description: Lines 400-483 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
resource: agentmemory://observation/obs_muqigqq5_13df50853273
tags: ["FastAPI endpoints", "rate limiting", "tag management", "sidecar state", "fileread"]
timestamp: 2026-10-02T05:16:54.986155+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 3
confidence: 1
---
# Summary

Read lines 400-483 of server.py revealing FastAPI endpoints for taxonomy retrieval, tag viewing, and tag mutation (user tags, overrides, deletions). All endpoints enforce per-endpoint rate limits based on client IP. Write operations share a _mutate_tags helper that handles sidecar load/mutate/save and converts TaxonomyError to HTTP 400 responses.

## Facts
- GET /api/taxonomy returns full axes/keys/labels/precedence summary with rate limit 100
- GET /api/tags returns effective tags for one image with rate limit 200
- PUT /api/tags/user assigns a user tag on an axis and clears deletions for that axis
- PUT /api/tags/override overrides current axis value, requires existing value else 400
- PUT /api/tags/delete deletes tag on an axis (truncated)
- Shared write path _mutate_tags validates, loads, mutates, saves sidecar state with rate limit 60
- TaxonomyError is caught and converted to HTTP 400; HTTPException passed through for contract violations
- Rate limiting uses _check_rate_limit(client_ip, limit) on all mutating and read endpoints

## Concepts
- FastAPI endpoints
- rate limiting
- tag management
- sidecar state

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
