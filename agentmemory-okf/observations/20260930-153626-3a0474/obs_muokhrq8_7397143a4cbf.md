---
type: Search
title: Localhost/127.0.0.1 references found across imgtagplus project
description: Search for CSRF origin validation and server bind address patterns
resource: agentmemory://observation/obs_muokhrq8_7397143a4cbf
tags: ["localhost server binding", "CSRF origin validation", "127.0.0.1", "search"]
timestamp: 2026-09-30T20:38:09.821202+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

A file search for localhost/127.0.0.1/host references returned 30 matches across the imgtagplus project. The results confirm the application runs a local-only FastAPI server bound to 127.0.0.1:5000 with CSRF origin validation that only accepts localhost origins for mutating requests. References appear in documentation, changelog, and source files including server.py, cli.py, and tui.py, along with duplicated build artifacts.

## Facts
- 30 total matches found across documentation, changelog, README, and source files
- CSRF origin validation restricts POST/PUT/DELETE to localhost or 127.0.0.1 origins only
- Default server bind address is 127.0.0.1:5000 with health check at http://127.0.0.1:5000/health
- Matches appear in imgtagplus/server.py, imgtagplus/cli.py, imgtagplus/tui.py and duplicated build/ copies

## Concepts
- localhost server binding
- CSRF origin validation
- 127.0.0.1

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tui.py`
- `/Users/davec/Desktop/DXF/imgtagplus/docs/API.md`
- `/Users/davec/Desktop/DXF/imgtagplus/docs/ARCHITECTURE.md`
- `/Users/davec/Desktop/DXF/imgtagplus/docs/OPERATIONS.md`
- `/Users/davec/Desktop/DXF/imgtagplus/SPEC.md`
- `/Users/davec/Desktop/DXF/imgtagplus/README.md`
- `/Users/davec/Desktop/DXF/imgtagplus/CHANGELOG.md`

_Importance: 5 · Confidence: 1_
