---
type: file_edit
title: Added taxonomy JSON sidecar support to metadata.py
description: Patch applied to /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
resource: agentmemory://observation/obs_muq14lm2_19c6164f4bd4
tags: ["JSON sidecar", "atomic file write", "read-modify-write merge", "SHA-256 hash", "taxonomy metadata", "file_edit"]
timestamp: 2026-10-01T21:11:35.014172+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 6
confidence: 1
---
# Summary

A patch inserted roughly 120 lines into imgtagplus/metadata.py implementing a taxonomy JSON sidecar system. The sidecar stores schema version, file hash, filename, derived/user tags, deletions, overrides, and feedback next to each image file. Writes are atomic and preserve unknown keys via read-modify-write, making scans resilient to corrupt or missing sidecars.

## Facts
- Added TAG_SIDECAR_SUFFIX constant set to ".imgtagplus.json"
- Added _OWNED_SIDECAR_KEYS tuple: schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Added tag_sidecar_path_for_image() returning path as image_path.name + suffix, optionally in output_dir
- Added compute_file_hash() returning SHA-256 hex digest of image bytes
- Added read_tag_sidecar() returning {} for missing/unreadable/corrupt sidecars with warning logs
- Added write_tag_sidecar() with atomic write (temp file + os.replace), read-modify-write merge, and all owned keys as keyword-only parameters

## Concepts
- JSON sidecar
- atomic file write
- read-modify-write merge
- SHA-256 hash
- taxonomy metadata

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 6 · Confidence: 1_
