---
type: FileRead
title: Taxonomy sidecar read/write functions in metadata.py
description: Lines 202-282 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
resource: agentmemory://observation/obs_muq1g5mq_1736b18f59f6
tags: ["JSON sidecar", "atomic file write", "read-modify-write merge", "fileread"]
timestamp: 2026-10-01T21:20:34.174839+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

The agent read lines 202-282 of metadata.py, exposing read_tag_sidecar and write_tag_sidecar. These functions manage per-image taxonomy JSON sidecars with graceful degradation (missing or corrupt sidecars yield {}) and crash-safe atomic writes using a temp file plus os.replace. The merge behavior preserves non-owned keys while updating taxonomy-owned fields.

## Facts
- read_tag_sidecar(image_path, output_dir) reads JSON sidecar; missing/corrupt/invalid returns {} with a warning log
- write_tag_sidecar performs atomic write via tempfile.mkstemp + os.replace for crash safety
- write_tag_sidecar defaults to read-modify-write merge; unknown keys survive, taxonomy-owned keys are updated
- Owned sidecar keys: schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Sidecar payload is written with json.dump indent=2 sort_keys=True plus trailing newline

## Concepts
- JSON sidecar
- atomic file write
- read-modify-write merge

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
