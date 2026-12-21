---
type: CommandRun
title: turboquant-serve diagnostics: port 8000 health check fails despite live PID
description: Inspecting serve logs, error log, listener state, and process 71209
resource: agentmemory://observation/obs_mtbdgh0t_0077084edfd2
tags: ["port binding failure", "Address already in use", "health check", "lsof listener inspection", "OpenAI-compatible API server", "PolarQuantized layers", "Metal buffer cache", "supervisión de procesos / process supervision", "commandrun"]
timestamp: 2026-08-27T10:20:29.355417+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 7
confidence: 1
---
# Summary

The running turboquant-serve process (PID 71209, ~8.9 GB RSS, 4+ minutes old) is no longer accepting connections on port 8000: curl to /health returns exit 7 and lsof reports no LISTEN socket, yet the process persists in state S. The error log shows an "Address already in use" bind failure, suggesting a new server instance could not bind because a prior socket was still held (or was released while the old process remains stuck). Earlier in the log the same server successfully answered /v1/models and /v1/chat/completions, so this is a runtime/port-binding regression rather than a model-load failure.

## Facts
- Health check to http://127.0.0.1:8000/health timed out/failed with exit code 7 (curl connection refused)
- lsof -nP -iTCP:8000 -sTCP:LISTEN returned no output, indicating no listener on port 8000
- PID 71209 is still alive: STAT S, RSS ~8,928,176 KB (~8.9 GB), ELAPSED 04:39
- Error log shows OSError: [Errno 48] Address already in use from socketserver/http.server server_bind during server startup
- Serve log shows earlier successful traffic: GET /v1/models 200 OK, POST /v1/chat/completions 200 OK
- Earlier 500 Internal Server Error occurred on POST /v1/chat/completions, later requests succeeded
- Model loading logs: "Replaced 496 layers with PolarQuantized versions" (also 281 layers in one load compression-config-p)
- Log line: "Added EOS from generation_config.json: 151643 ('<|endoftext|>')"
- Metal buffer-cache limit set to 4.00 GiB (explicit); recommendation to pair with --prefill-step-size 256 on 16 GB machines
- 404 responses observed for /v1/props, /props, /version, POST /api/show, GET /, /api/status, and a malformed /v1/models//Users/... path
- Model path pattern seen: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64

## Concepts
- port binding failure
- Address already in use
- health check
- lsof listener inspection
- OpenAI-compatible API server
- PolarQuantized layers
- Metal buffer cache
- supervisión de procesos / process supervision

## Files
- `/Users/davec/Library/Logs/turboquant-serve.log`
- `/Users/davec/Library/Logs/turboquant-serve.err`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 7 · Confidence: 1_
