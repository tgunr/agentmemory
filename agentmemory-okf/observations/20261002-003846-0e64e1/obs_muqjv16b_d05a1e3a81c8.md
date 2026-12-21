---
type: CommandRun
title: Failing pytest test for stale unvetted tag drop
description: Targeted tag CRUD tests in imgtagplus-fork showed one assertion failure.
resource: agentmemory://observation/obs_muqjv16b_d05a1e3a81c8
tags: ["pytest", "tag CRUD", "image metadata sidecar", "unvetted tag invalidation", "scan feedback refresh", "Python 3.13", "commandrun"]
timestamp: 2026-10-02T05:56:01.329254+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 6
confidence: 1
---
# Summary

Running the targeted tag CRUD test surfaced a failing regression: after writing a sidecar with a derived ENGRAVE tag and an unvetted user tag, then refreshing scan feedback, the user tag process remained. The test expected that stale unvetted tag to be dropped, but read_tag_sidecar still returned it. The pipeline-reported exit code 0 is misleading and the underlying pytest status needs verification without piping.

## Facts
- Command ran pytest on tests/test_tag_crud.py using .venv/bin/python from /Users/davec/Desktop/DXF/imgtagplus-fork, with output piped through tail -25.
- Test failure was test_rescan_drops_stale_unvetted_tag at tests/test_tag_crud.py:478.
- The failing assertion was assert "process" not in read_tag_sidecar(image)["user_tags"].
- The actual user_tags value contained process with key ENGRAVE and confirmed_by unvetted: {'process': {'confirmed_by': 'unvetted', 'key': 'ENGRAVE'}}.
- The test setup called write_tag_sidecar with derived_tags process key ENGRAVE confidence 0.9 and user_tags process key ENGRAVE confirmed_by unvetted, then called _refresh_scan_feedback(image).
- The failure indicates the rescan/refresh did not drop the stale unvetted user tag.
- Reported exit_code 0 is the status of the tail pipeline, not pytest; re-run without the pipe to get the real test result.

## Concepts
- pytest
- tag CRUD
- image metadata sidecar
- unvetted tag invalidation
- scan feedback refresh
- Python 3.13

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 6 · Confidence: 1_
