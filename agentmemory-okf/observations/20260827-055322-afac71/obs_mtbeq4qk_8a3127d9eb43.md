---
type: CommandRun
title: Checked turboquant server error log and port 8000 listener
description: Verified running server state via tail of stderr log and lsof
resource: agentmemory://observation/obs_mtbeq4qk_8a3127d9eb43
tags: ["server log monitoring", "port listener check", "HTTP API endpoints", "turboquant-mlx-work", "commandrun"]
timestamp: 2026-08-27T10:55:59.607593+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 4
confidence: 1
---
# Summary

Inspected the turboquant-serve stderr tail to confirm the MLX server is alive and handling requests, and confirmed a python3.1 process holds port 8000 on localhost. The log shows mixed 404s on legacy/unknown endpoints and 200s on /v1/models and /health, indicating the server is operational but some clients call nonexistent routes.

## Facts
- Ran: tail -12 ~/Library/Logs/turboquant-serve.err 2>/dev/null and lsof -nP -iTCP:8000 -sTCP:LISTEN
- Exit code 0, no error
- Log shows prompt processing progress: 32234/69602 at 05:39:10
- Multiple HTTP 404s on /api/v1/models, /api/tags, /v1/props, /props, /version
- HTTP 200s on /v1/models (including model path qwen3-8b-tq4) and /health
- python3.1 PID 88060 (user davec) listening on TCP 127.0.0.1:8000
- Command ran at Thu Aug 27 05:55:59 CDT 2026

## Concepts
- server log monitoring
- port listener check
- HTTP API endpoints
- turboquant-mlx-work

## Files
- `~/Library/Logs/turboquant-serve.err`

_Importance: 4 · Confidence: 1_
