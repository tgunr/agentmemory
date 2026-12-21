---
type: Search
title: Search for build_feedback_artifact and similar_file_hash_pattern in imgtagplus-fork
description: Searched /Users/davec/Desktop/DXF/imgtagplus-fork; found 64 matches (truncated) in CATEGORY_TAXONOMY.md and tests/test_tag_crud.py
resource: agentmemory://observation/obs_muqny00e_ec5bcd7d3e6d
tags: ["build_feedback_artifact", "similar_file_hash_pattern", "feedback_for_future_scans", "user_confirmed_axes / user_deleted_axes / user_overrides", "derived_tags vs user_tags", "tag persistence (.imgtagplus.json / XMP)", "search"]
timestamp: 2026-10-02T07:50:18.251720+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

A repository-wide search for the feedback artifact and similarity hash pattern found 64 matches, mainly in CATEGORY_TAXONOMY.md documentation and tests/test_tag_crud.py. The results describe how user feedback on image tags is captured in a feedback_for_future_scans artifact, including similar_file_hash_pattern for bucketing similar files, confirmed/deleted/overridden axes, and how persisted user settings override recomputed derived tags on rescan.

## Facts
- Pattern searched: build_feedback_artifact|similar_file_hash_pattern
- Total match count: 64 (lower bound, truncated at 20 results)
- CATEGORY_TAXONOMY.md lines 68-80 document feedback_for_future_scans artifact with similar_file_hash_pattern ("bucket/hash-prefix"), user_confirmed_axes, user_deleted_axes, user_overrides, and applied_at_utc
- tests/test_tag_crud.py imports apply_feedback_at_scan and build_feedback_artifact; lines 306-310 assert feedback contains user_confirmed_axes, user_deleted_axes including "material_family", similar_file_hash_pattern, and applied_at_utc
- derived_tags carry confidence (float); user_tags carry confirmed_by: user and set_at_utc with no confidence field
- Persistence: user edits survive restarts via .imgtagplus.json or embedded XMP; derived tags are recomputed each scan but overridden by persisted user settings

## Concepts
- build_feedback_artifact
- similar_file_hash_pattern
- feedback_for_future_scans
- user_confirmed_axes / user_deleted_axes / user_overrides
- derived_tags vs user_tags
- tag persistence (.imgtagplus.json / XMP)

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 5 · Confidence: 1_
