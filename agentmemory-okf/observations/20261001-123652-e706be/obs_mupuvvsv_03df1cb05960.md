---
type: FileRead
title: Read tests/test_server_browse.py
description: Browse directory endpoint tests for path sandboxing and hidden-file filtering
resource: agentmemory://observation/obs_mupuvvsv_03df1cb05960
tags: ["pytest async tests", "path sandboxing", "FastAPI HTTPException", "directory browsing", "fileread"]
timestamp: 2026-10-01T18:16:50.618735+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Read the browse directory test suite covering sandbox path enforcement and directory listing behavior. Tests verify that paths outside SANDBOX_ROOT are rejected with 403, and that listing shows only child directories (not files or hidden dirs) within the sandbox.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py
- Tests browse_directory in imgtagplus.server with monkeypatched FFSA_ENABLED, SANDBOX_ROOT, and _check_rate_limit
- test_browse_directory_rejects_path_outside_sandbox expects HTTPException 403 with detail "Access denied: Path is outside the sandbox" for outside paths
- test_browse_directory_lists_child_directories_in_sandbox expects only non-hidden directories (photos), excludes .hidden dir and image.jpg file
- Result dict contains current_path, sandbox (True), and items list with name/path/is_dir fields
- 53 lines total, no truncation

## Concepts
- pytest async tests
- path sandboxing
- FastAPI HTTPException
- directory browsing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py`

_Importance: 3 · Confidence: 1_
