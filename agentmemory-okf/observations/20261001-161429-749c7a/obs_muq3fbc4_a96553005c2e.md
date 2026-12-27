---
type: FileRead
title: Read server.py tag API endpoints and mutation logic
description: FastAPI image tagging API, partial read starting at line 393
resource: agentmemory://observation/obs_muq3fbc4_a96553005c2e
tags: ["FastAPI endpoint design", "sidecar tag state", "axis tag override and deletion semantics", "rate limiting", "taxonomy error handling", "fileread"]
timestamp: 2026-10-01T22:15:54.131174+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 2
confidence: 1
---
# Summary

The read exposed the tag-management portion of the FastAPI server, covering effective-tag retrieval and user-tag, override, and deletion mutations. The shared mutation path centralizes validation, rate limiting, sidecar loading, error conversion, and saving, which makes the axis-state semantics important for API behavior and persistence.

## Facts
- GET /api/tags reads effective tags for one image, applies a client-IP rate limit of 200, validates the image path with _require_image_file, and returns ok plus tags from _tag_view.
- Shared _mutate_tags enforces a client-IP rate limit of 60, loads the image sidecar via _load_tag_state, runs a mutate callback, converts TaxonomyError into HTTP 400, saves state with _save_tag_state, and returns merged tags.
- PUT /api/tags/user assigns a user tag on an axis using validate_axis_key and make_user_tag, and removes any deletion for the same axis so the new tag supersedes it.
- PUT /api/tags/override requires the axis to have a current derived or user value, otherwise returns HTTP 400; it creates a record with make_override including the prior key, new value, and optional reason, and stores it in user_overrides.
- PUT /api/tags/delete deletes a tag on an axis, requires a current value, and persists the deletion in the sidecar so re-derived tags are suppressed at the next scan.

## Concepts
- FastAPI endpoint design
- sidecar tag state
- axis tag override and deletion semantics
- rate limiting
- taxonomy error handling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 2 · Confidence: 1_
