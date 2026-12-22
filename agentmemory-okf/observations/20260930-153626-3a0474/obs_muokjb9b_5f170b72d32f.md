---
type: FileRead
title: Read test_server_browse.py sandbox path tests
description: /Users/davec/Desktop/DXF/imgtagplus/tests/test_server_browse.py
resource: agentmemory://observation/obs_muokjb9b_5f170b72d32f
tags: ["sandbox path traversal protection", "pytest async tests", "FastAPI HTTPException", "fileread"]
timestamp: 2026-09-30T20:39:21.788424+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

Read the test file for imgtagplus server directory browsing. The tests verify sandbox escape protection (403 for paths outside SANDBOX_ROOT) and that browse_directory lists only child directories within the sandbox while excluding hidden directories and files. This reveals the server's path traversal safeguards and expected response shape.

## Facts
- File contains async pytest tests for server.browse_directory using monkeypatch to override FFSA_ENABLED, SANDBOX_ROOT, and _check_rate_limit
- test_browse_directory_rejects_path_outside_sandbox asserts HTTPException 403 with detail "Access denied: Path is outside the sandbox" when path escapes sandbox root
- test_browse_directory_lists_child_directories_in_sandbox asserts only directories are listed, hidden dirs and image files excluded, result includes current_path equal to sandbox_root and sandbox=True
- Tests import imgtagplus.server and use FastAPI HTTPException

## Concepts
- sandbox path traversal protection
- pytest async tests
- FastAPI HTTPException

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_server_browse.py`

_Importance: 5 · Confidence: 1_
