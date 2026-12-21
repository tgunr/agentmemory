---
type: CommandRun
title: pytest run reveals failing tag CRUD test
description: Ran in /Users/davec/Desktop/DXF/imgtagplus-fork with .venv/bin/python
resource: agentmemory://observation/obs_muqjvio1_d10546e08b6a
tags: ["pytest", "test failure", "tag CRUD", "stale unvetted tag", "sidecar", "rescan", "commandrun"]
timestamp: 2026-10-02T05:56:23.998731+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

A pytest run in the imgtagplus-fork project surfaced a failure in test_rescan_drops_stale_unvetted_tag. The test expects that a rescan drops stale unvetted user tags, but the 'process' tag (key ENGRAVE, confirmed_by unvetted) remains in the sidecar after _refresh_scan_feedback(image) runs. Because the command was piped through tail, the exit code 0 is unreliable and the run should be re-run without piping to confirm the true status.

## Facts
- Command: .venv/bin/python -m pytest tests/ -q --no-header --disable-warnings (piped through tail -12)
- Failed test: tests/test_tag_crud.py::test_rescan_drops_stale_unvetted_tag at line 478
- Assertion: assert "process" not in read_tag_sidecar(image)["user_tags"] failed; user_tags still contains {'process': {'confirmed_by': 'unvetted', 'key': 'ENGRAVE'}}
- Derived tag had process key ENGRAVE confidence 0.9; user tag had process key ENGRAVE confirmed_by unvetted
- _refresh_scan_feedback(image) was called before the assertion
- Reported exit_code 0 is from tail, not pytest; hint instructs to re-run without pipe to get the real exit code

## Concepts
- pytest
- test failure
- tag CRUD
- stale unvetted tag
- sidecar
- rescan

## Files
- `tests/test_tag_crud.py`

_Importance: 5 · Confidence: 1_
