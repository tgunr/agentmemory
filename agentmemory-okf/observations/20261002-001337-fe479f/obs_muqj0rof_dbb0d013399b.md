---
type: FileRead
title: Read server.py tag state management functions
description: Lines 328-399 of imgtagplus server.py
resource: agentmemory://observation/obs_muqj0rof_dbb0d013399b
tags: ["sidecar metadata management", "per-image file locking", "file hash staleness detection", "imgtagplus server API", "fileread"]
timestamp: 2026-10-02T05:32:29.340639+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

Read a section of server.py containing tag state management logic. The functions validate image paths, load/save sidecar metadata under per-image locks, detect staleness via file hash comparison, and build merged tag views for the API. Output was truncated at line 399 of 776.

## Facts
- Path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Read lines 328-399 of 776 total lines; file size 29043 bytes; output truncated
- Functions exposed: _require_image_file, _load_tag_state, _save_tag_state, _tag_view
- Stale rule: if sidecar file_hash differs from current image hash, derived_tags and user_deletions are dropped; user tags, overrides, and feedback persist
- _save_tag_state regenerates feedback artifact under per-image lock and re-reads persisted sidecar for response
- _tag_view returns merged view including file_hash and sidecar_path

## Concepts
- sidecar metadata management
- per-image file locking
- file hash staleness detection
- imgtagplus server API

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
