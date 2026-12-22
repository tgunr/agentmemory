---
type: FileRead
title: Read metadata.py sidecar hash and tag functions
description: imgtagplus/metadata.py lines 225-299
resource: agentmemory://observation/obs_muqigqq4_0497c81f774c
tags: ["SHA-256 file hash", "taxonomy sidecar JSON", "atomic file write tempfile os.replace", "read-modify-write merge", "fileread"]
timestamp: 2026-10-02T05:16:54.985875+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 4
confidence: 1
---
# Summary

Read lines 225-299 of metadata.py, revealing the file hashing and taxonomy sidecar persistence layer. The code uses SHA-256 for content addressing, defensive JSON parsing for sidecars, and atomic temp-file-plus-replace writes to prevent corruption during crashes.

## Facts
- compute_file_hash returns SHA-256 hex digest by reading image_path in 65536-byte chunks
- read_tag_sidecar reads taxonomy sidecar JSON; missing/corrupt/non-dict sidecars return {} with a warning log
- write_tag_sidecar performs atomic read-modify-write via tempfile.mkstemp + os.replace with merge=True default
- Owned sidecar keys are schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- write_tag_sidecar pops existing owned keys before updating to avoid stale keys during merge

## Concepts
- SHA-256 file hash
- taxonomy sidecar JSON
- atomic file write tempfile os.replace
- read-modify-write merge

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
