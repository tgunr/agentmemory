---
type: file_edit
title: Regenerate feedback artifact when saving sidecar edits
description: imgtagplus/server.py tag save path now computes file_hash and builds feedback from current sidecar state
resource: agentmemory://observation/obs_muqhtv66_7712e14442bb
tags: ["sidecar feedback artifact regeneration", "file hash computation", "image lock concurrency", "file_edit"]
timestamp: 2026-10-02T04:59:07.660069+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 6
confidence: 1
---
# Summary

A patch updated the tag sidecar save logic in imgtagplus/server.py so that, under the image lock, it computes the file hash, regenerates the feedback artifact from the human edits currently in the sidecar, and passes that freshly built feedback (plus file_hash) to write_tag_sidecar. This prevents the feedback artifact from drifting out of sync with the sidecar. The persisted sidecar is then re-read under the same lock and merged for the response.

## Facts
- Modified /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py inside the _get_image_lock block
- Added file_hash = sidecar.get("file_hash") or compute_file_hash(image_path)
- Added build_feedback_artifact() call using file_hash, user_tags, user_deletions, user_overrides
- Changed write_tag_sidecar feedback parameter from sidecar.get("feedback_for_future_scans") to the regenerated feedback variable
- Added file_hash=file_hash parameter to write_tag_sidecar call
- Lint check passed with status ok
- Warning: server.py was previously read with offset/limit pagination (partial view)

## Concepts
- sidecar feedback artifact regeneration
- file hash computation
- image lock concurrency

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 6 · Confidence: 1_
