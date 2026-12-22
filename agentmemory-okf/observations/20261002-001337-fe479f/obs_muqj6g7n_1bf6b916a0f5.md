---
type: CommandRun
title: Inspected XMP sidecar functions and FastAPI status endpoints
description: grep over imgtagplus/metadata.py and sed over imgtagplus/server.py
resource: agentmemory://observation/obs_muqj6g7n_1bf6b916a0f5
tags: ["XMP sidecar file", "image metadata sidecar", "FastAPI endpoints", "commandrun"]
timestamp: 2026-10-02T05:36:54.416632+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Ran a terminal grep and sed to locate XMP sidecar path logic and tag sidecar definitions in imgtagplus/metadata.py, and to view the server status/stop/health/tag endpoints in imgtagplus/server.py. Confirmed sidecar_path_for_image produces .xmp paths and that server.py exposes job control endpoints for background tagging.

## Facts
- imgtagplus/metadata.py defines sidecar_path_for_image at lines 89-92, returning image_path.stem + ".xmp" in output_dir or image_path.parent
- read_xmp_tags is defined at line 95 and reads sorted tags from the XMP sidecar
- The file writes Adobe-compatible XMP sidecar files (.xmp) and owns a separate .imgtagplus.json taxonomy JSON sidecar
- server.py lines 543-568 expose FastAPI endpoints GET /api/status, POST /api/stop, GET /health, and POST /api/tag
- The /api/stop endpoint sets _stop_requested = True and enqueues a WARNING log message

## Concepts
- XMP sidecar file
- image metadata sidecar
- FastAPI endpoints

## Files
- `imgtagplus/metadata.py`
- `imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
