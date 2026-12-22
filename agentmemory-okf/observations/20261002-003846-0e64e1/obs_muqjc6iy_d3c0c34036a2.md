---
type: FileRead
title: Read image tag state management logic in server.py
description: Lines 330-413 of imgtagplus server showing sidecar persistence and FastAPI endpoints
resource: agentmemory://observation/obs_muqjc6iy_d3c0c34036a2
tags: ["sidecar metadata persistence", "per-image file locking", "stale content detection via file hash", "FastAPI REST endpoints", "fileread"]
timestamp: 2026-10-02T05:41:21.799966+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 4
confidence: 1
---
# Summary

The agent read a section of server.py containing image tag state management logic. The functions demonstrate per-image locking via _get_image_lock, stale-content detection using file hashes, and sidecar persistence with feedback artifact regeneration. FastAPI endpoints expose taxonomy and tag data with client IP-based rate limiting.

## Facts
- Read from /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py, lines 330 onward
- _load_tag_state reads sidecar under _get_image_lock, drops derived_tags and user_deletions when file_hash changes, preserves user_tags/overrides/feedback
- _save_tag_state writes sidecar under per-image lock, regenerates feedback artifact, re-reads persisted state and returns merged view
- _tag_view merges sidecar and adds file_hash and sidecar_path to response
- GET /api/taxonomy endpoint returns taxonomy summary, rate-limited to 100 requests per client IP
- GET /api/tags endpoint returns effective tags for one image (path parameter), partially shown

## Concepts
- sidecar metadata persistence
- per-image file locking
- stale content detection via file hash
- FastAPI REST endpoints

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
