---
type: Search
title: Found sidecar I/O functions in metadata.py
description: Searched imgtagplus-fork/imgtagplus/metadata.py for atomic write and sidecar helpers
resource: agentmemory://observation/obs_muqifczy_c7649590e517
tags: ["atomic file write", "XMP sidecar", "os.replace", "SHA-256 file hash", "search"]
timestamp: 2026-10-02T05:15:50.538254+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 5
confidence: 1
---
# Summary

Searched metadata.py for sidecar-related functions and atomic write patterns. Found write_xmp, sidecar_path_for_image, compute_file_hash, read_tag_sidecar, and write_tag_sidecar. Notably, write_tag_sidecar implements crash-safe atomic writes using a temp file plus os.replace, ensuring existing sidecars are not truncated if a write is interrupted.

## Facts
- File searched: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
- Pattern matched: os.replace|tempfile|NamedTemporary|def write_tag_sidecar|def read_tag_sidecar|def sidecar_path_for_image|def compute_file_hash|def write_xmp
- write_xmp defined at line 43, returns xmp_path at line 86
- sidecar_path_for_image defined at line 89, returns {stem}.xmp path
- compute_file_hash defined at line 226, returns SHA-256 hex digest
- read_tag_sidecar defined at line 235, returns dict[str, Any], returns {} for missing/unreadable sidecars
- write_tag_sidecar defined at line 257, uses read-modify-write with merge=True default
- write_tag_sidecar writes atomically via temp file + os.replace to prevent truncation on crash
- Results were truncated; total_count is a lower bound (63+ matches)

## Concepts
- atomic file write
- XMP sidecar
- os.replace
- SHA-256 file hash

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
