---
type: FileRead
title: Read tag CRUD test file lines 330-370
description: imgtagplus-fork/tests/test_tag_crud.py
resource: agentmemory://observation/obs_muqjd8m4_1ffcdc41cc46
tags: ["pytest", "tag CRUD", "sidecar metadata", "apply_feedback_at_scan", "merge_sidecar", "fileread"]
timestamp: 2026-10-02T05:42:11.162467+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 3
confidence: 1
---
# Summary

Read the tail of test_tag_crud.py covering feedback application, axis deletion persistence across rescans, and sidecar merge shape validation. The tests confirm user deletions override re-derived tags and that merge_sidecar output matches the API tag structure.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py
- Read offset 330, limit 70; total lines 370, file size 14166 bytes, not truncated
- Test at line 337 calls apply_feedback_at_scan(feedback, derived) and asserts geometry_kind becomes OPEN_CONTOUR with source user_confirmed, and material_family is removed from resolved
- Test test_scan_time_feedback_without_artifact_passes_derived_through asserts empty feedback passes derived process key ENGRAVE through unchanged
- Test test_rescan_does_not_resurrect_deleted_axis verifies a deleted axis stays deleted after re-deriving and calling _refresh_scan_feedback
- Test test_merge_sidecar_shape_matches_api PUTs user tag process=ENGRAVE then asserts merge_sidecar output has axes.process.key == ENGRAVE
- Tests import from imgtagplus.metadata (write_tag_sidecar, read_tag_sidecar, merge_sidecar) and imgtagplus.app (_refresh_scan_feedback)

## Concepts
- pytest
- tag CRUD
- sidecar metadata
- apply_feedback_at_scan
- merge_sidecar

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 3 · Confidence: 1_
