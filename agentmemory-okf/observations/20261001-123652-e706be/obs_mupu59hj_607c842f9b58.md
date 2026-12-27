---
type: FileRead
title: Read browse_directory test file for sandbox enforcement
description: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py
resource: agentmemory://observation/obs_mupu59hj_607c842f9b58
tags: ["sandbox path enforcement", "FastAPI HTTPException", "pytest-asyncio monkeypatch", "directory listing filtering", "fileread"]
timestamp: 2026-10-01T17:56:08.642113+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read the test file for imgtagplus server's browse_directory endpoint. The tests verify sandbox path isolation (rejecting outside paths with 403) and filtered directory listings that exclude hidden directories and files. This establishes the sandbox security boundary behavior for the file browsing feature.

## Facts
- File contains two async pytest tests for server.browse_directory
- test_browse_directory_rejects_path_outside_sandbox asserts HTTPException 403 with detail "Access denied: Path is outside the sandbox" when path is outside SANDBOX_ROOT
- test_browse_directory_lists_child_directories_in_sandbox asserts only non-hidden directories appear in items list (hidden dirs and image files excluded)
- Tests monkeypatch FFSA_ENABLED=False, SANDBOX_ROOT, and _check_rate_limit returning True
- Imports imgtagplus.server as server and uses fastapi.HTTPException, pytest, pathlib.Path
- File size: 1706 bytes, 53 lines, not truncated

## Concepts
- sandbox path enforcement
- FastAPI HTTPException
- pytest-asyncio monkeypatch
- directory listing filtering

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py`

_Importance: 5 · Confidence: 1_
