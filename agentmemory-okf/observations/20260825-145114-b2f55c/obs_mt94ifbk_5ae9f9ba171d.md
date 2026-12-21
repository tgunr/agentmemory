---
type: CommandRun
title: turboquant LaunchAgent plist exists but nothing listening on 8000/8003
description: Diagnostic of macOS LaunchAgent and local server ports
resource: agentmemory://observation/obs_mt94ifbk_5ae9f9ba171d
tags: ["LaunchAgent", "plist configuration", "KeepAlive", "local server diagnostics", "port listening check", "turboquant MLX serving", "commandrun"]
timestamp: 2026-08-25T20:34:31.565120+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 6
confidence: 1
---
# Summary

A LaunchAgent configured to autostart a turboquant MLX VLM server on 127.0.0.1:8000 is installed with KeepAlive enabled, yet nothing is listening on ports 8000, 8003, or 8008 and curl connections fail with HTTP code 000. This indicates the service is not running (possibly failing to launch, or KeepAlive crash-looping), so the error log files would be the next place to check.

## Facts
- LaunchAgent exists: /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist (1012 bytes, davec:staff, modified Aug 25 14:28)
- Label: com.turboquant.serve
- ProgramArguments: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/turboquant-serve-vlm --model /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 --host 127.0.0.1 --port 8000
- RunAtLoad = true, KeepAlive = true
- Logs: /Users/davec/Library/Logs/turboquant-serve.log and .err
- WorkingDirectory: /Users/davec/MCP_Local/turboquant-mlx
- lsof showed no listeners on ports 8000, 8003, or 8008
- curl to http://127.0.0.1:8000/v1/models returned 000 (connection failure); same for :8003

## Concepts
- LaunchAgent
- plist configuration
- KeepAlive
- local server diagnostics
- port listening check
- turboquant MLX serving

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/turboquant-serve-vlm`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`
- `/Users/davec/Library/Logs/turboquant-serve.log`
- `/Users/davec/Library/Logs/turboquant-serve.err`

_Importance: 6 · Confidence: 1_
