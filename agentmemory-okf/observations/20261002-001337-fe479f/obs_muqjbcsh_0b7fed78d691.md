---
type: CommandRun
title: E2E fixture script failed with OSError resource deadlock; server tag endpoint inspected
description: Ran .venv/bin/python /tmp/e2e_fixtures.py in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqjbcsh_0b7fed78d691
tags: ["macOS resource deadlock Errno 11 file copy", "FastAPI background job with lock and progress queue", "Python e2e test fixture staging", "commandrun"]
timestamp: 2026-10-02T05:40:43.263399+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

The end-to-end fixture setup failed because macOS refused the file copy due to a resource deadlock (Errno 11), preventing e2e test assets from being staged. Separately, the server's tagging endpoint and request models were inspected; the /api/tag route exists with locking and progress tracking, but no ScanRequest/TagRequest classes are defined in server.py.

## Facts
- e2e_fixtures.py failed at line 67: shutil.copy(real[0], FIX / "real_colorized.dxf") raised OSError [Errno 11] Resource deadlock avoided copying '/Users/davec/Desktop/DXF/dxf-out/1000_colorized.dxf' to '/tmp/imgtagplus-e2e/assets/real_colorized.dxf'
- imgtagplus/server.py exposes POST /api/tag endpoint that validates input path, applies rate limit (10 req), acquires _job_lock, and runs a single background tagging worker with progress callback supporting JobCancelledError
- grep for class ScanRequest or class TagRequest in imgtagplus/server.py returned no matches; those request model classes do not exist in this file
- The pipeline exit_code 0 belongs to tail/sed/head, not the Python script; the run must be treated as FAILED

## Concepts
- macOS resource deadlock Errno 11 file copy
- FastAPI background job with lock and progress queue
- Python e2e test fixture staging

## Files
- `/tmp/e2e_fixtures.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/dxf-out/1000_colorized.dxf`
- `/tmp/imgtagplus-e2e/assets/real_colorized.dxf`

_Importance: 5 · Confidence: 1_
