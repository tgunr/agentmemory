---
type: CommandRun
title: Inspected ImgTagPlus FastAPI routes, scan worker, port 5000, and daemon
description: Ran grep/sed/lsof against imgtagplus-fork to map API endpoints and server startup
resource: agentmemory://observation/obs_muqix2jr_a56a640ab8be
tags: ["FastAPI route registration", "Background scan worker with progress callback and job cancellation", "TCP port conflict on port 5000", "Subprocess daemon for uvicorn server", "commandrun"]
timestamp: 2026-10-02T05:29:36.804601+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Ran a composite terminal command to map the FastAPI route surface, inspect the background scan worker implementation, check whether port 5000 is free, and review the daemon startup logic. Found 20+ API endpoints, cancellation support in the scan worker, and that port 5000 is already occupied by an unrelated ControlCe process, which could block the ImgTagPlus web UI from binding.

## Facts
- FastAPI routes in imgtagplus/server.py: middleware at line 179; GET / 206, /api/browse 230, /api/images 264, /api/image 302, /api/taxonomy 400, /api/tags 409, /api/models 531, /api/system 537, /api/status 543, /health 563; PUT /api/tags/user 435, /api/tags/override 456, /api/tags/delete 483; POST /api/tags/reset-deletion 510, /api/stop 549, /api/tag 568; GET /api/stream 696, /api/logs/download 758
- Scan worker body (lines 596-660) uses global _stop_requested flag; progress_callback raises JobCancelledError when stop is requested; constructs argparse.Namespace and calls app_run() with progress_callback
- Port 5000 is LISTEN by process "ControlCe" PID 4796 on both IPv4 and IPv6, not by ImgTagPlus; potential port conflict for the Web UI server
- cli.py start_server_daemon() checks for existing PID, spawns uvicorn via subprocess.Popen targeting imgtagplus/server.py, and ensures .imgtagplus directory exists
- Workdir: /Users/davec/Desktop/DXF/imgtagplus-fork

## Concepts
- FastAPI route registration
- Background scan worker with progress callback and job cancellation
- TCP port conflict on port 5000
- Subprocess daemon for uvicorn server

## Files
- `imgtagplus/server.py`
- `imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
