---
type: CommandRun
title: pytest suite shows 1 failure in test_tag_crud.py
description: Ran tests/ in imgtagplus-fork; output saved to /tmp/hermes-verify-pytest.log
resource: agentmemory://observation/obs_muqjvz37_7199ee01c0ae
tags: ["pytest", "test suite", "test failure", "commandrun"]
timestamp: 2026-10-02T05:56:45.280552+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

The test suite for imgtagplus-fork was run via pytest. 112 tests passed and 1 test failed: test_rescan_drops_stale_unvetted_tag in tests/test_tag_crud.py with an AssertionError. Because the command was piped through grep/tail, the reported exit code of 0 does not reflect the pytest result; the run should be treated as failed until verified without piping.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- Command: .venv/bin/python -m pytest tests/ --no-header --disable-warnings -p no:cacheprovider --tb=no
- Result line: "1 failed, 112 passed, 1 warning in 1.77s"
- Failing test: tests/test_tag_crud.py::test_rescan_drops_stale_unvetted_tag
- Failure type: AssertionError (truncated as "Asserti...")
- Pipeline exit code reported as 0 is misleading; actual pytest run is FAILED
- Full output saved to /tmp/hermes-verify-pytest.log

## Concepts
- pytest
- test suite
- test failure

## Files
- `/tmp/hermes-verify-pytest.log`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 5 · Confidence: 1_
