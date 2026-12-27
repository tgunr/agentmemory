---
type: CommandRun
title: Checked local TurboQuant MLX service status
description: Port 8000 is down; models are running on ports 8080 and 8008
resource: agentmemory://observation/obs_mt9ub76n_cef56f2cfcbe
tags: ["TurboQuant MLX", "local LLM server", "port availability", "launchd KeepAlive", "commandrun"]
timestamp: 2026-08-26T08:36:44.444297+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Inspected the local TurboQuant MLX setup and found port 8000 inactive, while two separate serve processes are active on ports 8080 and 8008. The KeepAlive launch agent is not loaded, and recent logs show both failed probes and successful chat completion traffic.

## Facts
- HTTP request to http://127.0.0.1:8000/v1/models returned status 000, indicating no service on port 8000
- Process 23144 runs turboquant_mlx.serve for qwen3-14b-tq4 on 127.0.0.1:8080
- Process 66925 runs turboquant_mlx.serve for qwen3-8b-tq4 on 127.0.0.1:8008
- No launchd entry matching turboquant is currently loaded
- Recent 14b serve log shows repeated 404 responses to model and status probe endpoints
- Recent generic serve log shows successful /v1/models and /v1/chat/completions requests after PolarQuant layer replacement

## Concepts
- TurboQuant MLX
- local LLM server
- port availability
- launchd KeepAlive

## Files
- `/Users/davec/Library/Logs/turboquant-14b-serve.log`
- `/Users/davec/Library/Logs/turboquant-serve.log`

_Importance: 5 · Confidence: 1_
