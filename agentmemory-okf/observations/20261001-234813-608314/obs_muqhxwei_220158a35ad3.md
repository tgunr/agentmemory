---
type: CommandRun
title: pytest test_tag_crud.py fails on geometry_kind axis validation
description: Ran in /Users/davec/Desktop/DXF/imgtagplus-fork with .venv/bin/python
resource: agentmemory://observation/obs_muqhxwei_220158a35ad3
tags: ["pytest", "axis validation", "geometry_kind enum", "FastAPI/Starlette TestClient", "commandrun"]
timestamp: 2026-10-02T05:02:15.880170+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

Ran pytest against test_tag_crud.py in the imgtagplus-fork project. Two parametrized tests for axis spelling normalization on geometry_kind failed because the API rejected 'PROFILE_CUT' as an invalid value, returning 400 instead of the expected 200. The valid geometry_kind values are OPEN_CONTOUR, CLOSED_CONTOUR, FILLED_AREA, HATCH, POLYLINE_CHAIN, POINT_CLOUD, TEXT_BLOCK, MIXED.

## Facts
- Command: .venv/bin/python -m pytest tests/test_tag_crud.py -q --no-header -p no:cacheprovider, output saved to /tmp/newtests.txt
- Two tests failed: test_axis_spelling_is_normalized[geometry-kind-geometry_kind] and test_axis_spelling_is_normalized[geometry kind-geometry_kind]
- Failure at tests/test_tag_crud.py:126: assert response.status_code == 200, got 400
- Server error: value 'PROFILE_CUT' is not valid for axis 'geometry_kind'; expected one of OPEN_CONTOUR, CLOSED_CONTOUR, FILLED_AREA, HATCH, POLYLINE_CHAIN, POINT_CLOUD, TEXT_BLOCK, MIXED
- Pipeline exit_code 0 is misleading due to piping; actual pytest run failed

## Concepts
- pytest
- axis validation
- geometry_kind enum
- FastAPI/Starlette TestClient

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`
- `/tmp/newtests.txt`

_Importance: 5 · Confidence: 1_
