---
type: FileRead
title: Read imgtagplus test_server_browse.py
description: Sandbox browse directory tests in /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py
resource: agentmemory://observation/obs_muptig88_55ada09821e2
tags: ["pytest async tests", "sandbox path traversal protection", "FastAPI HTTPException", "fileread"]
timestamp: 2026-10-01T17:38:24.293607+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read a pytest test file for imgtagplus.server.browse_directory covering sandbox boundary enforcement (403 rejection for paths outside SANDBOX_ROOT) and directory listing behavior (only directories listed, hidden and file items excluded). Confirms path traversal protection and sandbox scoping logic in the server module.

## Facts
- File contains 53 lines, 1706 bytes, not truncated
- Tests path traversal rejection: browse_directory raises HTTPException 403 with detail "Access denied: Path is outside the sandbox" when path is outside sandbox root
- Tests listing child directories inside sandbox: hidden dirs (.hidden) and image files are excluded, only directories returned in items list
- Tests monkeypatch server.FFSA_ENABLED, server.SANDBOX_ROOT, and server._check_rate_limit

## Concepts
- pytest async tests
- sandbox path traversal protection
- FastAPI HTTPException

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py`

_Importance: 5 · Confidence: 1_
