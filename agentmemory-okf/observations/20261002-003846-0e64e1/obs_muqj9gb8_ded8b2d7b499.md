---
type: CommandRun
title: write_tag_sidecar implementation details
description: imgtagplus/metadata.py lines 257-314
resource: agentmemory://observation/obs_muqj9gb8_ded8b2d7b499
tags: ["atomic file write", "JSON sidecar metadata", "read-modify-write merge", "taxonomy sidecar", "commandrun"]
timestamp: 2026-10-02T05:39:14.512301+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

Extracted the write_tag_sidecar function implementation showing how taxonomy JSON sidecars are created or updated atomically with merge support. The function preserves unknown keys while updating only taxonomy-owned keys, uses temp file + os.replace for crash safety, and writes sorted JSON.

## Facts
- Function write_tag_sidecar defined at line 257 of imgtagplus/metadata.py
- Parameters: image_path, derived_tags, user_tags, user_deletions, user_overrides, feedback, output_dir, file_hash, merge (default True)
- With merge=True, performs read-modify-write; unknown keys survive, only taxonomy-owned keys updated
- Atomic write via tempfile.mkstemp + os.replace to prevent truncation on crash mid-write
- Owned sidecar keys: schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- JSON written with indent=2, sort_keys=True, UTF-8 encoding
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py

## Concepts
- atomic file write
- JSON sidecar metadata
- read-modify-write merge
- taxonomy sidecar

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
