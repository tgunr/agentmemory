---
type: CommandRun
title: Run pytest for regression testing
description: Executing test suite in virtual environment
resource: agentmemory://observation/obs_mupt4rvp_6baab641c8f9
tags: ["pytest async support", "sandbox directory traversal", "fastapi testclient deprecation", "pytest-asyncio", "commandrun"]
timestamp: 2026-10-01T17:27:46.209927+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 6
confidence: 1
---
# Summary

The test suite was executed to check current functionality. Two tests related to directory browsing and sandbox restrictions failed, and there is a configuration issue with async test markers.

## Facts
- 2 tests failed: test_browse_directory_rejects_path_outside_sandbox and test_browse_directory_lists_child_directories_in_sandbox
- 53 tests passed
- PytestUnknownMarkWarning: @pytest.mark.asyncio is unrecognized, suggesting missing pytest-asyncio plugin
- StarletteDeprecationWarning: httpx usage with starlette.testclient is deprecated

## Concepts
- pytest async support
- sandbox directory traversal
- fastapi testclient deprecation
- pytest-asyncio

## Files
- `tests/test_server_browse.py`

_Importance: 6 · Confidence: 1_
