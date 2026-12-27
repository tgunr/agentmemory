---
type: CommandRun
title: write_tag_sidecar implementation and related feedback functions located
description: Searched imgtagplus-fork for sidecar writing logic and scan feedback references
resource: agentmemory://observation/obs_muqjc6if_15d7ae797918
tags: ["atomic file write", "JSON sidecar metadata", "read-modify-write merge", "scan feedback persistence", "commandrun"]
timestamp: 2026-10-02T05:41:21.781024+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

A grep command located the write_tag_sidecar implementation in imgtagplus/metadata.py, which performs atomic read-modify-write sidecar updates for taxonomy metadata. The search also found _refresh_scan_feedback in app.py (used during image processing) and _save_tag_state in server.py, establishing the connection between scan feedback, tag state persistence, and sidecar writes.

## Facts
- write_tag_sidecar is defined at imgtagplus/metadata.py:257 and creates/updates taxonomy JSON sidecars atomically via temp file + os.replace
- The function accepts derived_tags, user_tags, user_deletions, user_overrides, feedback, output_dir, file_hash, and merge parameters with merge=True defaulting to read-modify-write behavior
- Owned sidecar keys written include schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, and feedback_for_future_scans
- _refresh_scan_feedback is defined in imgtagplus/app.py:45 and called at app.py:317; referenced in tests/test_tag_crud.py:351 and :363
- _save_tag_state is defined in imgtagplus/server.py:362 and called at server.py:431

## Concepts
- atomic file write
- JSON sidecar metadata
- read-modify-write merge
- scan feedback persistence

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 5 · Confidence: 1_
