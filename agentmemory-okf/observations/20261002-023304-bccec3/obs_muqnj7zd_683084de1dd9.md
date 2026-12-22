---
type: FileRead
title: Read metadata.py sidecar read/write functions
description: imgtagplus/metadata.py lines 220-300
resource: agentmemory://observation/obs_muqnj7zd_683084de1dd9
tags: ["JSON sidecar", "atomic file write", "SHA-256 hash", "read-modify-write", "fileread"]
timestamp: 2026-10-02T07:38:48.741925+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 3
confidence: 1
---
# Summary

The agent read lines 220-300 of imgtagplus/metadata.py, revealing the taxonomy sidecar persistence layer. The module provides compute_file_hash for image fingerprinting, read_tag_sidecar for resilient JSON sidecar loading, and write_tag_sidecar for atomic, merge-aware sidecar updates using temp files and os.replace.

## Facts
- compute_file_hash (line 226) returns the SHA-256 hex digest of an image file's bytes, reading in 65536-byte chunks
- read_tag_sidecar (line 235) reads a taxonomy JSON sidecar and returns {} if missing, unreadable, corrupt, or not a JSON object, logging warnings accordingly
- write_tag_sidecar (line 257) performs atomic read-modify-write updates via tempfile.mkstemp and os.replace to prevent truncation on crash
- write_tag_sidecar updates taxonomy-owned keys: schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Sidecar path appends TAG_SIDECAR_SUFFIX to the image filename, optionally under output_dir

## Concepts
- JSON sidecar
- atomic file write
- SHA-256 hash
- read-modify-write

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_
