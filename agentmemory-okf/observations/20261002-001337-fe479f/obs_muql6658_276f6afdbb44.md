---
type: FileRead
title: View server.py tag endpoints and mutation helper
description: imgtagplus/server.py lines 391-425
resource: agentmemory://observation/obs_muql6658_276f6afdbb44
tags: ["FastAPI endpoints", "rate limiting", "sidecar tag state", "taxonomy", "fileread"]
timestamp: 2026-10-02T06:32:40.602336+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

Read a slice of imgtagplus/server.py showing the tag view helper and three API surfaces: taxonomy summary, per-image effective tags, and the shared mutation entry point. The mutation helper centralizes rate limiting, validation, load/mutate/save flow, with error propagation via TaxonomyError/HTTPException.

## Facts
- _tag_view loads sidecar state, merges it, and adds file_hash and sidecar_path to the result
- GET /api/taxonomy returns taxonomy summary with rate limit of 100 req/client
- GET /api/tags returns effective tags for one image with rate limit of 200 req/client
- _mutate_tags is a shared write path: rate-limits at 60 req/client, validates path, loads state, applies mutate, saves
- mutate callback may raise TaxonomyError (→400) or HTTPException for contract violations

## Concepts
- FastAPI endpoints
- rate limiting
- sidecar tag state
- taxonomy

## Files
- `imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
