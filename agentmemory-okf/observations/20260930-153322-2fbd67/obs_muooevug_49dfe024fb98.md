---
type: file_edit
title: ImgTagPlus CLI startup now uses dynamic server port
description: Patch to imgtagplus/cli.py before launching server.py
resource: agentmemory://observation/obs_muooevug_49dfe024fb98
tags: ["Python subprocess startup", "environment variables", "health endpoint readiness", "port configuration", "file_edit"]
timestamp: 2026-09-30T22:27:53.653564+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

The ImgTagPlus CLI now resolves the server port before launching server.py and passes it through IMGTAGPLUS_PORT. The /health readiness check and user-facing URL use that same port rather than assuming 5000. This keeps startup verification correct when the server runs on a non-default port.

## Facts
- In the server launch block, added port = _get_server_port() and env["IMGTAGPLUS_PORT"] = str(port) before spawning server.py.
- Changed the readiness check from hardcoded http://127.0.0.1:5000/health to f"http://127.0.0.1:{port}/health".
- Startup success message now prints the resolved port instead of fixed port 5000.
- Patch returned success with lint status ok; modified file is /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py.

## Concepts
- Python subprocess startup
- environment variables
- health endpoint readiness
- port configuration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
