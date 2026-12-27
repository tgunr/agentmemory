---
type: CommandRun
title: Inspected sidecar load/save logic in server.py
description: grep and sed over imgtagplus/server.py and imgtagplus/converter.py in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqie4ms_ff31f2e909be
tags: ["sidecar metadata persistence", "stale-content rules", "per-image file lock", "feedback artifact regeneration", "merged tag view", "commandrun"]
timestamp: 2026-10-02T05:14:53.041063+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

Ran grep/sed to examine the sidecar persistence layer. _load_tag_state enforces stale-content rules that invalidate derived tags and deletions when image bytes change but preserve user-supplied tags, overrides, and feedback. _save_tag_state writes under a per-image lock, regenerates the feedback artifact from the human edits being saved, re-reads what landed on disk, and returns the merged view for API responses.

## Facts
- _load_tag_state defined at server.py:338 reads the tag sidecar under a per-image lock
- Stale-content rule: if sidecar file_hash differs from current image hash, derived_tags and user_deletions are dropped while user_tags, user_overrides, and feedback persist
- _save_tag_state defined at server.py:362 writes the sidecar under the same per-image lock, rebuilds feedback_artifact from current sidecar fields, re-reads persisted payload, and returns merge_sidecar result
- _load_tag_state is called at server.py lines 393 and 426; _save_tag_state at line 431
- _tag_view (server.py ~393) merges sidecar and attaches file_hash and sidecar_path
- converter.py shows is_valid_vector and detect_vector_format for SVG/DXF validation

## Concepts
- sidecar metadata persistence
- stale-content rules
- per-image file lock
- feedback artifact regeneration
- merged tag view

## Files
- `imgtagplus/server.py`
- `imgtagplus/converter.py`

_Importance: 4 · Confidence: 1_
