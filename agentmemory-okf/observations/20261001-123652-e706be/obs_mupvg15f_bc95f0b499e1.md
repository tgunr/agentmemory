---
type: CommandRun
title: pytest failure in test_browse_directory_lists_child_directories
description: imgtagplus-fork project test suite
resource: agentmemory://observation/obs_mupvg15f_bc95f0b499e1
tags: ["pytest", "directory browsing", "parent directory entry", "commandrun"]
timestamp: 2026-10-01T18:32:30.672592+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

The test suite for imgtagplus-fork was run via pytest. The test test_browse_directory_lists_child_directories failed because the browse_directory function returns a '..' parent directory entry alongside the expected 'photos' child directory. The assertion expected only the photos directory but got the parent directory entry instead. The pipeline exit code was 0 due to tail, but the test run actually failed.

## Facts
- Command: cd /Users/davec/Desktop/DXF/imgtagplus-fork && .venv/bin/python -m pytest tests/ -x -q 2&>1 | tail -25
- FAILED tests/test_server_browse.py::test_browse_directory_lists_child_directories
- AssertionError: browse_directory returned [{'name': '..', ...}] instead of [{'name': 'photos', ...}]
- The '..' (parent directory) entry is incorrectly included in child directory listing results
- pytest stopped after first failure due to -x flag
- exit_code 0 is from tail pipeline, not pytest; actual test run FAILED
- Python 3.13, virtual env at .venv/bin/python

## Concepts
- pytest
- directory browsing
- parent directory entry

## Files
- `tests/test_server_browse.py`

_Importance: 5 · Confidence: 1_
