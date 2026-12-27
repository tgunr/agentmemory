---
type: file_edit
title: Dynamic health check URL in CLI server start
description: imgtagplus/cli.py reads IMGTAGPLUS_HOST/PORT instead of hardcoded 127.0.0.1:5000
resource: agentmemory://observation/obs_muwqwbkk_a517fc39bac9
tags: ["environment variable configuration", "health check readiness probe", "CLI server startup", "IMGTAGPLUS_HOST IMGTAGPLUS_PORT", "file_edit"]
timestamp: 2026-10-06T13:59:35.825389+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

The patch edits the server start flow in imgtagplus/cli.py so the /health readiness poll no longer assumes port 5000. It now reads IMGTAGPLUS_HOST and IMGTAGPLUS_PORT to match server.py's actual bind address, with sensible defaults, ensuring the health check aligns with where the server is actually listening.

## Facts
- Replaced hardcoded health check "http://127.0.0.1:5000/health" with env-var-driven URL
- Defaults: IMGTAGPLUS_HOST falls back to 0.0.0.0 (or 127.0.0.1 if IMGTAGPLUS_LOOPBACK=1), IMGTAGPLUS_PORT defaults to "5002"
- Health poll uses f"http://127.0.0.1:{env_port}/health"; startup message prints http://{env_host}:{env_port}
- Lint status: ok, no errors reported
- File modified: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py

## Concepts
- environment variable configuration
- health check readiness probe
- CLI server startup
- IMGTAGPLUS_HOST IMGTAGPLUS_PORT

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
