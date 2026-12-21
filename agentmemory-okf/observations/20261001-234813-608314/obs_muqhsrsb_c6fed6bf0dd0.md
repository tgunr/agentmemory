---
type: CommandRun
title: pytest output shows StarletteDeprecationWarning for httpx testclient
description: Ran in /Users/davec/Desktop/DXF/imgtagplus-fork; inspected /tmp/pt2.txt
resource: agentmemory://observation/obs_muqhsrsb_c6fed6bf0dd0
tags: ["pytest", "StarletteDeprecationWarning", "httpx testclient deprecation", "FastAPI test client", "commandrun"]
timestamp: 2026-10-02T04:58:16.617875+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 3
confidence: 1
---
# Summary

The command displayed the contents of /tmp/pt2.txt, which holds pytest results showing a finished test run with a deprecation warning about httpx usage in FastAPI's Starlette test client, recommending httpx2 instead.

## Facts
- /tmp/pt2.txt contains 7 lines of pytest output
- Pytest run completed at 100%
- StarletteDeprecationWarning: Using httpx with starlette.testclient is deprecated; install httpx2 instead
- Warning originates from .venv/lib/python3.13/site-packages/fastapi/testclient.py:1
- Command exit code: 0

## Concepts
- pytest
- StarletteDeprecationWarning
- httpx testclient deprecation
- FastAPI test client

## Files
- `/tmp/pt2.txt`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/.venv/lib/python3.13/site-packages/fastapi/testclient.py`

_Importance: 3 · Confidence: 1_
