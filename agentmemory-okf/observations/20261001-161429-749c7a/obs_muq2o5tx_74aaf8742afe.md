---
type: FileRead
title: Read tags.py lines 426-485 (effective axis resolution)
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muq2o5tx_74aaf8742afe
tags: ["Python fallback resolution chain", "confidence threshold filtering", "hash prefix bucketing", "fileread"]
timestamp: 2026-10-01T21:54:47.298437+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

Read a section of tags.py showing an effective-axis resolution algorithm that selects values from user-confirmed, user-override, user-unvetted, and derived sources in priority order, with derived records gated by a confidence threshold. The section also includes a hash_prefix_pattern helper that buckets files by hash prefix for downstream matching. The file read was truncated at line 485 and requires offset=486 to read the remainder.

## Facts
- Read 60 lines starting at offset 426 of tags.py; file has 623 total lines, 27168 bytes
- Code implements fallback priority chain: user_confirmed → user_override → user_unvetted → derived sources
- Derived records are accepted only when confidence >= DERIVED_CONFIDENCE_THRESHOLD
- hash_prefix_pattern(file_hash, length=FEEDBACK_HASH_PREFIX_LEN) returns a glob-ish prefix pattern like "prefix*"
- Output truncated at line 485; hint suggests using offset=486 to continue

## Concepts
- Python fallback resolution chain
- confidence threshold filtering
- hash prefix bucketing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 3 · Confidence: 1_
