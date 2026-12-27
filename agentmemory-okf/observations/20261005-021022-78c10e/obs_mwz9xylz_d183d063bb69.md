---
type: CommandRun
title: imgtagplus server start fails with ImportError
description: Terminal command attempted to launch server and health check
resource: agentmemory://observation/obs_mwz9xylz_d183d063bb69
tags: ["Python ImportError", "package __init__.py", "__version__ attribute", "commandrun"]
timestamp: 2026-11-27T17:47:42.071977+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

The terminal command attempted to start the imgtagplus server and verify it via a health check, but the server crashed immediately with an ImportError because __version__ is missing from imgtagplus/__init__.py. The import failure prevents the CLI from launching, so the health check and port listen steps could not succeed. This indicates a packaging or module initialization issue that must be fixed before the server can run.

## Facts
- Command ran in /Users/davec/Desktop/DXF/imgtagplus with env IMGTAGPLUS_DEFAULT_DIR=/Users/davec/Desktop/DXF/Samples
- Command tried to start server via uv run python -m imgtagplus.cli --start-server, then health check curl http://127.0.0.1:5002/health
- Tool output: ImportError: cannot import name '__version__' from 'imgtagplus' (/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/__init__.py)
- Exit code was 0 but error output indicates server failed to start
- Duration: 4571 ms; no secrets or credentials present

## Concepts
- Python ImportError
- package __init__.py
- __version__ attribute

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/__init__.py`

_Importance: 5 · Confidence: 1_
