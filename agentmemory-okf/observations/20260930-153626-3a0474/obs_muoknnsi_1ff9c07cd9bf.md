---
type: file_edit
title: Add IMGTAGPLUS_HOST env var support to server host binding
description: Modified /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
resource: agentmemory://observation/obs_muoknnsi_1ff9c07cd9bf
tags: ["environment variable configuration", "Web UI host binding", "uvicorn server startup", "file_edit"]
timestamp: 2026-09-30T20:42:44.655295+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

The server.py host resolution logic was patched to first check the IMGTAGPLUS_HOST environment variable. If that variable is not set, it falls back to the existing IMGTAGPLUS_LOOPBACK logic choosing between 127.0.0.1 and 0.0.0.0. This allows operators to explicitly set the Web UI bind address via environment variable.

## Facts
- Added os.environ.get("IMGTAGPLUS_HOST") check before the IMGTAGPLUS_LOOPBACK fallback
- If IMGTAGPLUS_HOST is unset or empty, falls back to 127.0.0.1 (if IMGTAGPLUS_LOOPBACK=1) or 0.0.0.0
- Change applied at line 586 in server.py within the host resolution block
- Patch succeeded with lint status ok

## Concepts
- environment variable configuration
- Web UI host binding
- uvicorn server startup

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
