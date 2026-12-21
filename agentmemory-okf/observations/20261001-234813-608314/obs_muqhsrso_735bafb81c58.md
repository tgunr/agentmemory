---
type: FileRead
title: Pytest warnings reveal deprecated starlette testclient import
description: Read /tmp/pt2.txt containing pytest warnings summary
resource: agentmemory://observation/obs_muqhsrso_735bafb81c58
tags: ["pytest warnings", "StarletteDeprecationWarning", "starlette.testclient", "httpx deprecation", "FastAPI test client", "fileread"]
timestamp: 2026-10-02T04:58:16.630905+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 3
confidence: 1
---
# Summary

The read_file tool read /tmp/pt2.txt which contains pytest warnings output. The output shows a StarletteDeprecationWarning indicating that using httpx with starlette.testclient is deprecated and httpx2 should be installed instead. This warning appears in fastapi's testclient.py and is relevant to the project's test dependencies.

## Facts
- File /tmp/pt2.txt is 578 bytes, 7 lines, not truncated
- StarletteDeprecationWarning: Using httpx with starlette.testclient is deprecated; install httpx2 instead
- Warning originates from /Users/davec/Desktop/DXF/imgtagplus-fork/.venv/lib/python3.13/site-packages/fastapi/testclient.py line 1
- Deprecated import: from starlette.testclient import TestClient as TestClient  # noqa

## Concepts
- pytest warnings
- StarletteDeprecationWarning
- starlette.testclient
- httpx deprecation
- FastAPI test client

## Files
- `/tmp/pt2.txt`

_Importance: 3 · Confidence: 1_
