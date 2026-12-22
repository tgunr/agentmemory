---
type: FileRead
title: Read browse directory security tests in test_server_browse.py
description: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py
resource: agentmemory://observation/obs_mupuek9e_ec0275c93343
tags: ["pytest async tests", "FastAPI HTTPException", "sandbox path traversal protection", "directory listing filtering", "fileread"]
timestamp: 2026-10-01T18:03:22.508231+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read the test file for imgtagplus server browse directory functionality. The tests verify sandbox path traversal protection (403 for outside paths) and directory listing behavior (only visible subdirectories returned, hidden directories and files filtered out). This matters because it enforces sandbox boundary security for file browsing.

## Facts
- File contains 53 lines, 1706 bytes, not truncated
- Test test_browse_directory_rejects_path_outside_sandbox asserts HTTPException status 403 with detail "Access denied: Path is outside the sandbox" when path is outside SANDBOX_ROOT
- Test test_browse_directory_lists_child_directories_in_sandbox asserts only visible child directories are returned; hidden dirs and files are excluded
- Tests monkeypatch server.FFSA_ENABLED=False, server.SANDBOX_ROOT, and server._check_rate_limit
- Imports imgtagplus.server as server and uses pytest, fastapi.HTTPException, pathlib.Path

## Concepts
- pytest async tests
- FastAPI HTTPException
- sandbox path traversal protection
- directory listing filtering

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py`

_Importance: 5 · Confidence: 1_
