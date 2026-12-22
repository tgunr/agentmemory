---
type: FileRead
title: Read sidecar metadata functions from metadata.py
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py lines 193-271
resource: agentmemory://observation/obs_muq2loeb_25cfe2fe6e3d
tags: ["file hashing", "JSON sidecar", "atomic file write", "read-modify-write", "fileread"]
timestamp: 2026-10-01T21:52:51.389756+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

Read lines 193-271 of metadata.py which implement file hashing and taxonomy sidecar read/write operations. The sidecar module uses atomic writes via temp file plus os.replace to prevent corruption, and gracefully handles missing or corrupt sidecar JSON by returning empty dicts.

## Facts
- compute_file_hash returns SHA-256 hex digest by reading 65536-byte chunks from the image file
- read_tag_sidecar reads taxonomy JSON sidecar, returns {} for missing, corrupt, or non-object files with warning logging
- write_tag_sidecar performs atomic read-modify-write using tempfile.mkstemp and os.replace to prevent truncation
- Sidecar schema keys: schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- write_tag_sidecar accepts optional derived_tags, user_tags, user_deletions, user_overrides, feedback, file_hash, output_dir, and merge parameters

## Concepts
- file hashing
- JSON sidecar
- atomic file write
- read-modify-write

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
