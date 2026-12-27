---
type: CommandRun
title: Inspected imgtagplus FastAPI tag endpoints and tag mutation handlers
description: Examined server.py routes /api/tag, /api/tags, and tag mutation payloads
resource: agentmemory://observation/obs_muqjk5a8_23595fed20e7
tags: ["FastAPI endpoints", "rate limiting", "job locking / single worker", "tag mutation API", "sidecar state persistence", "axis validation", "commandrun"]
timestamp: 2026-10-02T05:47:33.435636+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect the imgtagplus-fork server code, revealing the FastAPI endpoints for starting tagging jobs, retrieving tags, and mutating tags via user tags, overrides, and deletions. The code shows rate limiting per endpoint, a global job lock preventing concurrent tagging jobs, and sidecar-based tag state persistence. This establishes the API contract and concurrency model for the tagging service.

## Facts
- POST /api/tag validates input path, rate limits at 10 req, acquires _job_lock to allow only one concurrent tagging job, then launches a background worker
- GET /api/tags returns effective tags (axes, provenance, deletions, overrides) for one image, rate limited at 200 req
- Shared write path _mutate_tags validates path, loads sidecar, applies mutate function, maps TaxonomyError to HTTP 400, and saves state; rate limited at 60 req
- Tag mutation endpoints include put_user_tag ({path, axis, key}), put_override ({path, axis, new, reason?}), and delete_tag ({path, axis}), all using validate_axis_key
- Checked pyproject.toml for scripts/console entry points and listed .venv/bin for img-related executables

## Concepts
- FastAPI endpoints
- rate limiting
- job locking / single worker
- tag mutation API
- sidecar state persistence
- axis validation

## Files
- `imgtagplus/server.py`
- `pyproject.toml`

_Importance: 5 · Confidence: 1_
