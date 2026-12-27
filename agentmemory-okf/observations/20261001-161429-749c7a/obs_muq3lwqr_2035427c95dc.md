---
type: FileRead
title: Tag API endpoints in server.py (lines 390-478)
description: FastAPI routes for reading and mutating image tags via sidecar state
resource: agentmemory://observation/obs_muq3lwqr_2035427c95dc
tags: ["FastAPI", "tagging API", "sidecar state", "taxonomy", "fileread"]
timestamp: 2026-10-01T22:21:01.822935+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 6
confidence: 1
---
# Summary

Inspected the tagging API section of server.py. The read endpoint returns merged effective tags, while three PUT endpoints (user tag, override, delete) share a common mutation pipeline that validates, mutates, and persists sidecar state, surfacing TaxonomyError as 400.

## Facts
- GET /api/tags returns effective tags for one image via _tag_view(image_path)
- _mutate_tags is the shared write path: rate limit 60/min, require image file, load sidecar, mutate, save; TaxonomyError becomes HTTP 400
- PUT /api/tags/user assigns a user tag on an axis and clears deletions for that axis
- PUT /api/tags/override requires an existing current value on the axis, then stores a user override
- PUT /api/tags/delete requires an existing current value and persists the deletion in the sidecar
- All endpoints use _require_image_file and _load_tag_state/_save_tag_state helpers

## Concepts
- FastAPI
- tagging API
- sidecar state
- taxonomy

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 6 · Confidence: 1_
