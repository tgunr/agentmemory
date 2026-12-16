---
type: FileRead
title: Read metadata.py sidecar logic
description: Examining taxonomy sidecar read/write implementation
resource: agentmemory://observation/obs_muq1ngrb_ccbde22c5774
tags: ["atomic file writes", "JSON sidecar", "read-modify-write pattern", "metadata persistence", "fileread"]
timestamp: 2026-10-01T21:26:15.185257+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

The user inspected the implementation of sidecar file management in metadata.py. This reveals how the application persists and recovers image metadata using JSON files.

## Facts
- read_tag_sidecar returns an empty dict if the file is missing, unreadable, or contains invalid JSON/non-dict content.
- write_tag_sidecar supports an atomic write using a temporary file and os.replace to prevent truncation.
- write_tag_sidecar implements a read-modify-write pattern when merge=True.
- The sidecar schema includes schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, and feedback_for_future_scans.

## Concepts
- atomic file writes
- JSON sidecar
- read-modify-write pattern
- metadata persistence

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
