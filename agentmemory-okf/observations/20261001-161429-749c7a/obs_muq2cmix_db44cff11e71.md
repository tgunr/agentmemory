---
type: FileRead
title: Read server.py tag management endpoints and helpers
description: Lines 330-412 of imgtagplus/server.py
resource: agentmemory://observation/obs_muq2cmix_db44cff11e71
tags: ["sidecar metadata with file_hash staleness detection", "per-image file locking for concurrent tag writes", "FastAPI rate limiting by client IP", "merged tag view with provenance and deletions", "fileread"]
timestamp: 2026-10-01T21:45:49.061788+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the middle section of server.py revealing the tag state lifecycle: loading sidecars with stale-content hash checks, saving under per-image locks, building merged tag views, and the FastAPI endpoints for taxonomy, tags, and tag mutation. Each endpoint applies IP-based rate limiting before processing.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- _load_tag_state reads sidecar under per-image lock and drops derived_tags/user_deletions when file_hash mismatches (stale content), preserving user_tags/overrides/feedback
- _save_tag_state writes sidecar under per-image lock via write_tag_sidecar and returns merge_tags(written)
- _tag_view combines _load_tag_state, merge_tags, and adds file_hash and sidecar_path to the merged view
- GET /api/taxonomy rate limit 100, returns taxonomy_summary()
- GET /api/tags rate limit 200, requires image file, returns _tag_view
- _mutate_tags is shared write path with rate limit 60, validates path, loads sidecar, calls mutate, handles TaxonomyError

## Concepts
- sidecar metadata with file_hash staleness detection
- per-image file locking for concurrent tag writes
- FastAPI rate limiting by client IP
- merged tag view with provenance and deletions

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
