---
type: file_write
title: E2E test harness written for imgtagplus server workflow
description: Kanban ticket t_c971f783 — writes /private/tmp/e2e_run.py, lint ok
resource: agentmemory://observation/obs_muqjl8bj_2c8fa533fa8b
tags: ["E2E test harness", "uvicorn ASGI server", "imgtagplus", "httpx API client", "kanban t_c971f783", "file_write"]
timestamp: 2026-10-02T05:48:24.027467+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

An E2E Python test harness was written to /private/tmp/e2e_run.py for kanban ticket t_c971f783. It exercises the full imgtagplus server workflow on port 5009, launching the ASGI app directly via uvicorn because port 5000 is occupied by macOS AirPlay. The script covers health checks, scanning PNG/SVG/DXF assets, malformed input handling, tag CRUD, restart persistence, similar-asset reuse, and temp artifact cleanup.

## Facts
- File written: /private/tmp/e2e_run.py (10791 bytes, verified, lint status ok)
- E2E harness for kanban t_c971f783 testing imgtagplus server on port 5009
- Port 5009 used because default 5000 is squatted by macOS AirPlay
- Server started directly via uvicorn imgtagplus.server:app (start_server() hardcodes 127.0.0.1:5000)
- Env vars set: HF_HUB_OFFLINE=1, TRANSFORMERS_OFFLINE=1, TOKENIZERS_PARALLELISM=false
- Repo path: /Users/davec/Desktop/DXF/imgtagplus-fork; venv python used
- Phases: health → scan PNG/SVG/DXF → malformed-in-scan → tag CRUD → restart → persisted feedback → similar-asset reuse → temp-artifact cleanup
- Uses httpx client and subprocess to manage server lifecycle and poll /api/status

## Concepts
- E2E test harness
- uvicorn ASGI server
- imgtagplus
- httpx API client
- kanban t_c971f783

## Files
- `/private/tmp/e2e_run.py`

_Importance: 5 · Confidence: 1_
