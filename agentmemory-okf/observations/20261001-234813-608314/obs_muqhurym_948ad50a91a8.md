---
type: file_edit
title: Added _refresh_scan_feedback function to app.py
description: imgtagplus-fork/imgtagplus/app.py — feedback honoring at scan time
resource: agentmemory://observation/obs_muqhurym_948ad50a91a8
tags: ["feedback artifact", "derived_tags rescan", "XMP sidecar", "unvetted user tags", "file_edit"]
timestamp: 2026-10-02T04:59:50.155146+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

A patch inserted _refresh_scan_feedback into app.py to honor persisted human feedback during rescans. The function re-evaluates stored derived_tags through the feedback artifact and persists surviving axes as unvetted user tags that lose to confirmed/overridden human input but outrank fresh analyzer guesses. LSP flags three imports/symbols as undefined, which may need resolving.

## Facts
- Inserted new function _refresh_scan_feedback(image_path: Path) -> None before _tag_with in /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Function reads tag sidecar, retrieves feedback_for_future_scans and derived_tags, resolves them via apply_feedback_at_scan, and writes surviving axes as unvetted user tags
- Scan failures are defensive — exceptions are caught and logged, never aborting a scan
- LSP diagnostics report undefined variables: TaxonomyError (line 66), validate_axis_key (line 65), write_tag_sidecar (line 75)
- Patch applied successfully; lint status ok

## Concepts
- feedback artifact
- derived_tags rescan
- XMP sidecar
- unvetted user tags

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
