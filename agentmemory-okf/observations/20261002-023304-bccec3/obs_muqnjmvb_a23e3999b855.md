---
type: Search
title: Found 188 matches for feedback and sidecar tagging patterns
description: Searched imgtagplus-fork project for build_feedback_artifact|write_tag_sidecar|similar_file_hash_pattern|hash_prefix_pattern
resource: agentmemory://observation/obs_muqnjmvb_a23e3999b855
tags: ["build_feedback_artifact", "write_tag_sidecar", "similar_file_hash_pattern", "hash_prefix_pattern", "user_confirmed_axes", "user_deleted_axes", "sidecar tag persistence", "search"]
timestamp: 2026-10-02T07:39:08.036825+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

A code search across the imgtagplus-fork project found 188 matches for tagging and feedback-related patterns. The results span configuration (CATEGORY_CONFIG.yaml), application code (imgtagplus/app.py), and tests (tests/test_tag_crud.py). Key findings include documentation of similar_file_hash_pattern as a hash-prefix-bucket or perceptual-hash group, usage of write_tag_sidecar for persisting tag data, and test coverage for build_feedback_artifact recording human-confirmed axes and deleted axes with hash-pattern prefix bucketing.

## Facts
- Search path: /Users/davec/Desktop/DXF/imgtagplus-fork
- Pattern: build_feedback_artifact|write_tag_sidecar|similar_file_hash_pattern|hash_prefix_pattern
- Total match count: 188 (lower bound, results truncated)
- CATEGORY_CONFIG.yaml lines 79-82 documents similar_file_hash_pattern as "hash-prefix-bucket or perceptual-hash group" consumed by similarity mechanism
- imgtagplus/app.py imports write_tag_sidecar from imgtagplus.tags (line 29) and calls it around line 126
- tests/test_tag_crud.py imports build_feedback_artifact (line 29) and write_tag_sidecar (line 40), with tests for feedback artifact recording human actions (line 292) and hash pattern prefix bucketing (line 312)
- Test asserts feedback contains similar_file_hash_pattern, user_confirmed_axes, user_deleted_axes, and applied_at_utc
- build_feedback_artifact accepts file_hash parameter "a1b2c3d4e5f6"

## Concepts
- build_feedback_artifact
- write_tag_sidecar
- similar_file_hash_pattern
- hash_prefix_pattern
- user_confirmed_axes
- user_deleted_axes
- sidecar tag persistence

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 5 · Confidence: 1_
