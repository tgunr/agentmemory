---
type: CommandRun
title: Inspected TurboQuant LaunchAgent service configuration
description: macOS launchd plist for local Qwen3.8 VLM server on port 8000
resource: agentmemory://observation/obs_mt9xbqwd_116499ae9042
tags: ["launchd", "macOS LaunchAgent", "TurboQuant", "local LLM server", "Python virtual environment", "commandrun"]
timestamp: 2026-08-26T10:01:08.842433+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

Inspected the macOS launchd plist for com.turboquant.serve. It defines a persistent local TurboQuant VLM server using a Python virtual environment and a Qwen3.8 model on loopback port 8000.

## Facts
- LaunchAgent plist is /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist and exits successfully when read.
- Program runs /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/turboquant-serve-vlm with --model /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64.
- Server binds to 127.0.0.1:8000 and WorkingDirectory is /Users/davec/MCP_Local/turboquant-mlx.
- RunAtLoad and KeepAlive are true, so the service starts at load and restarts.
- Logs go to /Users/davec/Library/Logs/turboquant-serve.log and /Users/davec/Library/Logs/turboquant-serve.err.

## Concepts
- launchd
- macOS LaunchAgent
- TurboQuant
- local LLM server
- Python virtual environment

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/turboquant-serve-vlm`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`
- `/Users/davec/Library/Logs/turboquant-serve.log`
- `/Users/davec/Library/Logs/turboquant-serve.err`

_Importance: 3 · Confidence: 1_
