---
type: CommandRun
title: pytest test_tag_crud.py run failed with multiple assertion errors
description: Ran in /Users/davec/Desktop/DXF/imgtagplus-fork using .venv/bin/python
resource: agentmemory://observation/obs_muqhwnbp_e332d0308b6e
tags: ["pytest test failure", "geometry_kind enum validation", "DXF tag CRUD", "pruebas fallidas pytest", "validación de enumeración geometry_kind", "commandrun"]
timestamp: 2026-10-02T05:01:17.458808+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

A pytest run against tests/test_tag_crud.py failed with multiple assertion errors. The failures center on geometry_kind validation rejecting values like 'PROFILE_CUT' and 'PROFILE', while tests expect 'PROFILE' or 'POCKET', indicating a mismatch between accepted enum values and test expectations in the imgtagplus-fork project.

## Facts
- Command: pytest tests/test_tag_crud.py -q --no-header -p no:cacheprovider, output saved to /tmp/newtests.txt
- Pipeline exit code reported as EXIT=1, but hint notes exit_code 0 came from the last pipe command; treat run as FAILED
- AssertionError at tests/test_tag_crud.py:125: value 'PROFILE_CUT' is not valid for axis 'geometry_kind'; expected one of OPEN_CONTOUR, CLOSED_CONTOUR, FILLED_AREA, HATCH, POLYLINE_CHAIN, POINT_CLOUD, TEXT_BLOCK, MIXED
- AssertionError at tests/test_tag_crud.py:304: assert {} == {'geometry_kind': 'PROFILE'}
- AssertionError at tests/test_tag_crud.py:316: assert False
- AssertionError at tests/test_tag_crud.py:335: assert 'POCKET' == 'PROFILE'
- Failed tests: test_axis_spelling_is_normalized[geometry-kind-geometry_kind], test_axis_spelling_is_normalized[geometry kind-geometry_kind], test_feedback_artifact_records_human_actions, test_feedback_hash_pattern_is_prefix_bucketed, test_scan_time_feedback_honours_deletion_and_confirmation

## Concepts
- pytest test failure
- geometry_kind enum validation
- DXF tag CRUD
- pruebas fallidas pytest
- validación de enumeración geometry_kind

## Files
- `tests/test_tag_crud.py`
- `/tmp/newtests.txt`

_Importance: 5 · Confidence: 1_
