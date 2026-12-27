---
type: FileRead
title: Read taxonomy/tag API section of server.py
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py lines 322-403
resource: agentmemory://observation/obs_muq2tn57_561faefe976d
tags: ["FastAPI tag API", "sidecar metadata", "stale-content detection", "per-image locking", "rate limiting", "fileread"]
timestamp: 2026-10-01T21:59:03.012941+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the taxonomy/editable-tag API portion of server.py, revealing how tag state is loaded, saved, and exposed via FastAPI endpoints, including stale-content hash checking, per-image locking, and rate limiting.

## Facts
- Functions _require_image_file, _load_tag_state, _save_tag_state, _tag_view support the editable-tag API
- GET /api/taxonomy returns axes/keys/labels/precedence with rate limit 100; GET /api/tags returns effective tags with rate limit 200
- _load_tag_state applies stale-content rules: derived_tags and user_deletions dropped when file_hash changes; user_tags, user_overrides, feedback persist
- _save_tag_state writes sidecar under per-image lock via _get_image_lock from imgtagplus.metadata
- Shared write path _mutate_tags raises TaxonomyError (→ 400) or HTTPException for contract violations

## Concepts
- FastAPI tag API
- sidecar metadata
- stale-content detection
- per-image locking
- rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
