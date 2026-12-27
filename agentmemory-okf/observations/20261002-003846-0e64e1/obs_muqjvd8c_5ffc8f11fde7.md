---
type: CommandRun
title: pytest failure: test_rescan_drops_stale_unvetted_tag
description: Ran in /Users/davec/Desktop/DXF/imgtagplus-fork with .venv/bin/python
resource: agentmemory://observation/obs_muqjvd8c_5ffc8f11fde7
tags: ["pytest", "test failure", "stale unvetted tag", "read_tag_sidecar", "test rescan drops stale unvetted tag", "commandrun"]
timestamp: 2026-10-02T05:56:16.954027+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

A pytest run in the imgtagplus-fork project failed on test_rescan_drops_stale_unvetted_tag in tests/test_tag_crud.py:478. The test expected the 'process' tag to be absent from user_tags after a rescan drops stale unvetted tags, but it was still present with confirmed_by 'unvetted' and key 'ENGRAVE'. The -x flag stopped execution after this first failure, and the apparent exit_code 0 is misleading because it came from the tail pipe, not pytest.

## Facts
- Command: .venv/bin/python -m pytest tests/ -q --no-header -x --disable-warnings
- Failing test: tests/test_tag_crud.py::test_rescan_drops_stale_unvetted_tag at line 478
- AssertionError: assert \"process\" not in read_tag_sidecar(image)[\"user_tags\"]
- Actual value: {'process': {'confirmed_by': 'unvetted', 'key': 'ENGRAVE'}}
- pytest stopped after first failure (-x flag)
- Reported exit_code 0 is from tail, not pytest; treat run as FAILED per hint

## Concepts
- pytest
- test failure
- stale unvetted tag
- read_tag_sidecar
- test rescan drops stale unvetted tag

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 5 · Confidence: 1_
