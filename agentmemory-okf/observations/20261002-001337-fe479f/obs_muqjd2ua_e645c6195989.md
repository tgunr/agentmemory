---
type: CommandRun
title: Enumerated FastAPI routes and checked uvicorn entrypoint
description: Ran grep on imgtagplus/server.py to list route decorators and main/port config
resource: agentmemory://observation/obs_muqjd2ua_e645c6195989
tags: ["FastAPI routes", "uvicorn server entrypoint", "API endpoint enumeration", "git status", "commandrun"]
timestamp: 2026-10-02T05:42:03.679095+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Inspected the forked imgtagplus server to map all HTTP route handlers and confirm how the app is launched via uvicorn. Also verified the presence and dirty state of the original upstream checkout for comparison. This establishes the API surface and deployment configuration for the fork.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- FastAPI routes found in imgtagplus/server.py: GET / (line 206), GET /api/browse (230), GET /api/images (264), GET /api/image (302), GET /api/taxonomy (400), GET /api/tags (409), GET /api/models (531), GET /api/system (537), GET /api/status (543), GET /health (563), GET /api/stream (696), GET /api/logs/download (758)
- Mutating routes: PUT /api/tags/user (435), PUT /api/tags/override (456), PUT /api/tags/delete (483), POST /api/tags/reset-deletion (510), POST /api/stop (549), POST /api/tag (568)
- Server entrypoint: uvicorn.run(app, host=host, port=port, log_level="warning") at server.py:772; if __name__ == "__main__": at line 775
- Original checkout exists at /Users/davec/Desktop/DXF/imgtagplus, latest commit 88e4caf, with uncommitted modifications to .DS_Store, CHANGELOG.md, README.md

## Concepts
- FastAPI routes
- uvicorn server entrypoint
- API endpoint enumeration
- git status

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus`

_Importance: 5 · Confidence: 1_
