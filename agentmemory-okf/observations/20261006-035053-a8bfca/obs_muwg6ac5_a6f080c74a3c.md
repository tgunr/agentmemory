---
type: CommandRun
title: httpx install + pytest run; 2 browse tests failing
description: DXF/imgtagplus test suite after httpx install
resource: agentmemory://observation/obs_muwg6ac5_a6f080c74a3c
tags: ["pytest", "httpx", "directory browsing", "commandrun"]
timestamp: 2026-10-06T08:59:25.011096+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 5
confidence: 1
---
# Summary

Installed httpx dependency and ran the test suite. Two browse-related tests in test_server_browse.py failed, indicating directory browsing logic may be broken. The piped exit code masked the real failure status.

## Facts
- Installed httpx into .venv (pip install -q)
- pytest tests/ -q ran with failures
- tests/test_server_browse.py::test_browse_directory_lists_child_directories FAILED
- tests/test_server_browse.py::test_browse_directory_defaults_to_home FAILED
- Exit code 0 is from tail; actual test run failed

## Concepts
- pytest
- httpx
- directory browsing

## Files
- `tests/test_server_browse.py`

_Importance: 5 · Confidence: 1_
