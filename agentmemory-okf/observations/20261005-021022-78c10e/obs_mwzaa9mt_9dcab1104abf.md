---
type: Search
title: Server bind host resolution and uvicorn startup in server.py
description: imgtagplus/server.py host binding logic
resource: agentmemory://observation/obs_mwzaa9mt_9dcab1104abf
tags: ["uvicorn host binding", "environment variable configuration", "loopback vs all-interfaces", "search"]
timestamp: 2026-11-27T17:57:16.229178+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A grep of server.py revealed the host-binding logic: the server defaults to 0.0.0.0 unless IMGTAGPLUS_HOST or IMGTAGPLUS_LOOPBACK env vars override it, and start_server passes the resolved host/port to uvicorn.run with warning-level logging.

## Facts
- Line 891: docstring states bind host is loopback-only when IMGTAGPLUS_LOOPBACK=1, otherwise all interfaces
- Line 894: host resolved via os.environ.get("IMGTAGPLUS_HOST", "").strip() or "0.0.0.0"
- Line 909: start_server(host=None, port=None) function defined
- Line 914: uvicorn.run(app, host=host, port=port, log_level="warning")
- Line 770: app_run(args, progress_callback=progress_callback) called

## Concepts
- uvicorn host binding
- environment variable configuration
- loopback vs all-interfaces

## Files
- `imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
