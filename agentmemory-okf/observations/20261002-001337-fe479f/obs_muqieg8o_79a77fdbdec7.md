---
type: FileRead
title: Read metadata.py sidecar and locking functions
description: imgtagplus/metadata.py lines 176-267
resource: agentmemory://observation/obs_muqieg8o_79a77fdbdec7
tags: ["file locking", "JSON sidecar", "SHA-256 hashing", "metadata management", "fileread"]
timestamp: 2026-10-02T05:15:08.085890+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

Read lines 176-267 of metadata.py revealing the per-image re-entrant locking mechanism keyed by resolved path, the taxonomy JSON sidecar format (.imgtagplus.json), the set of owned sidecar keys, and the read/write/ hash functions for image metadata sidecars.

## Facts
- _get_image_lock returns a threading.RLock keyed on str(image_path.resolve()), guarded by _IMAGE_LOCKS_GUARD and stored in _IMAGE_LOCKS dict
- TAG_SIDECAR_SUFFIX = ".imgtagplus.json" is the sidecar filename stored next to the image
- _OWNED_SIDECAR_KEYS = ("schema_version", "file_hash", "filename", "derived_tags", "user_tags", "user_deletions", "user_overrides", "feedback_for_future_scans")
- tag_sidecar_path_for_image appends sidecar suffix to image name in parent dir or output_dir
- compute_file_hash returns SHA-256 hex digest reading in 65536-byte chunks
- read_tag_sidecar returns {} for missing, corrupt, unreadable, or non-dict sidecars
- write_tag_sidecar accepts derived_tags, user_tags, user_deletions, user_overrides, feedback, output_dir, and file_hash parameters

## Concepts
- file locking
- JSON sidecar
- SHA-256 hashing
- metadata management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
