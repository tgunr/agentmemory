---
type: FileRead
title: FastAPI tag mutation endpoints in server.py
description: Read lines 419-510+ of server.py showing PUT/POST tag APIs
resource: agentmemory://observation/obs_muq2loec_bbf94303fdcf
tags: ["FastAPI", "sidecar data", "tag management", "PUT endpoints", "fileread"]
timestamp: 2026-10-01T21:52:51.390006+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

Read server.py to inspect tag management API endpoints. The file contains PUT endpoints for user tags, overrides, deletions, and a POST endpoint for resetting deletions, all mutating sidecar data through a shared mutate function pattern.

## Facts
- Endpoint PUT /api/tags/user assigns a user tag on an axis with body {path, axis, key}
- Endpoint PUT /api/tags/override overrides current axis value with body {path, axis, new, reason?}
- Endpoint PUT /api/tags/delete deletes a tag and persists user_deletions in sidecar
- Endpoint POST /api/tags/reset-deletion undoes a deletion so analyzer can re-propose a tag
- All endpoints use a mutate(sidecar, payload) pattern applied via _mutate_tags helper

## Concepts
- FastAPI
- sidecar data
- tag management
- PUT endpoints

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
