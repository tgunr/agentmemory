---
type: FileRead
title: Read configuration resolution logic in tags.py
description: Lines 425-485 of imgtagplus/tags.py showing effective key selection and hash prefix pattern
resource: agentmemory://observation/obs_muq2x3kc_47aa7558c20c
tags: ["configuration priority resolution", "derived confidence threshold", "hash prefix pattern", "similar_file_hash_pattern", "fileread"]
timestamp: 2026-10-01T22:01:44.264415+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read lines 425-485 of tags.py, revealing a cascading priority system for resolving effective configuration keys per axis, with user-confirmed values taking highest priority and derived values requiring a confidence threshold. Also captured the hash_prefix_pattern helper used to bucket files by hash prefix for downstream similarity matching.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- File is 623 lines total, 27168 bytes, read was truncated at line 485
- Effective key resolution priority: user_confirmed > user_override > user_unvetted > derived
- Derived source requires confidence >= DERIVED_CONFIDENCE_THRESHOLD to be accepted
- hash_prefix_pattern(file_hash, length=FEEDBACK_HASH_PREFIX_LEN) returns a glob-ish prefix pattern like \"{prefix}*\"
- hash_prefix_pattern normalizes the hash, removes underscores, and takes the first `length` characters

## Concepts
- configuration priority resolution
- derived confidence threshold
- hash prefix pattern
- similar_file_hash_pattern

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
