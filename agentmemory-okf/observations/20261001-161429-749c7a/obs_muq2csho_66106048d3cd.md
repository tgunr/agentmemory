---
type: FileRead
title: FastAPI tag override/delete/reset endpoints in server.py
description: Lines 440-540 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
resource: agentmemory://observation/obs_muq2csho_66106048d3cd
tags: ["FastAPI route handlers", "sidecar persistence", "tag override/deletion", "user_overrides", "user_deletions", "fileread"]
timestamp: 2026-10-01T21:45:56.789065+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

The read exposed FastAPI route handlers for overriding, deleting, and resetting tag deletions on axes, all persisting to a sidecar dictionary. It also showed read-only endpoints for models, system profile, and job status. This defines the tag mutation API surface and the sidecar persistence pattern used by the server.

## Facts
- PUT /api/tags/override validates axis, checks current value exists, stores record in sidecar["user_overrides"][axis] via make_override
- PUT /api/tags/delete appends a feedback artifact to sidecar["user_deletions"] using build_feedback_artifact
- POST /api/tags/reset-deletion filters sidecar["user_deletions"] by normalized axis key and raises 400 if none removed
- GET /api/models returns get_model_recommendations(); GET /api/system returns get_profiler_summary(); GET /api/status returns _job_status_payload()
- All mutation endpoints delegate to _mutate_tags(request, body, mutate) with a sidecar dict

## Concepts
- FastAPI route handlers
- sidecar persistence
- tag override/deletion
- user_overrides
- user_deletions

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
