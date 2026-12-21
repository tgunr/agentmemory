---
type: FileRead
title: Read write_tag_sidecar function in metadata.py
description: Lines 257-315 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
resource: agentmemory://observation/obs_muqnzwsn_a9595ba43ed6
tags: ["atomic file write", "JSON sidecar", "read-modify-write merge", "fileread"]
timestamp: 2026-10-02T07:51:47.397172+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 4
confidence: 1
---
# Summary

Read the write_tag_sidecar function from metadata.py, which implements atomic, merge-aware JSON sidecar writes for image metadata. The function preserves unknown keys when merging and uses temp-file-plus-os-replace to prevent truncation on crash. This reveals the core metadata persistence pattern used by the imgtagplus fork.

## Facts
- Function write_tag_sidecar creates/updates taxonomy JSON sidecar for an image at line 257
- Parameters: image_path, derived_tags, user_tags, user_deletions, user_overrides, feedback, output_dir, file_hash, merge (default True)
- Returns Path to the written sidecar file
- Uses atomic write pattern: tempfile.mkstemp in sidecar parent dir, json.dump with indent=2 sort_keys=True, then os.replace
- merge=True performs read-modify-write; unknown keys in existing file survive, only taxonomy-owned keys updated
- Sidecar keys owned by taxonomy: schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- On exception during write, temp file is unlinked and exception re-raised
- File size 11778 bytes, 315 total lines, read was not truncated

## Concepts
- atomic file write
- JSON sidecar
- read-modify-write merge

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
