---
type: FileRead
title: Read tag management API endpoints in server.py
description: Lines 393-480 of imgtagplus server.py showing GET/PUT tag routes
resource: agentmemory://observation/obs_muq329yg_2d0ea238e821
tags: ["FastAPI REST endpoints", "rate limiting middleware", "sidecar tag state persistence", "image metadata tag management", "fileread"]
timestamp: 2026-10-01T22:05:45.826232+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

Read the tag API route definitions from server.py to understand how image tags are retrieved and mutated. The code shows a consistent pattern: rate-limited async endpoints that delegate to a shared _mutate_tags helper for writes, with TaxonomyError handling and sidecar persistence for tag state. This is foundational knowledge for working with the image tagging system's write path.

## Facts
- GET /api/tags returns effective tags (axes, provenance, deletions, overrides) for an image with rate limit 200
- PUT /api/tags/user assigns a user tag on an axis; fresh user tag supersedes deletion of same axis
- PUT /api/tags/override overrides current axis value; requires current value to exist or returns 400
- PUT /api/tags/delete deletes tag on an axis; persists in sidecar and suppresses re-derived tags
- _mutate_tags shared write path has rate limit 60, validates via TaxonomyError → 400, loads/saves tag state sidecar
- All endpoints use async FastAPI and extract client IP for rate limiting

## Concepts
- FastAPI REST endpoints
- rate limiting middleware
- sidecar tag state persistence
- image metadata tag management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
