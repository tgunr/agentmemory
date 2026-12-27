---
type: CommandRun
title: Diagnosed running turboquant serves and ports
description: Checked which port serves 8b model and 27B LaunchAgent config
resource: agentmemory://observation/obs_mt9x1ogk_e8b1efc41191
tags: ["turboquant-mlx serve", "port diagnostics", "LaunchAgent", "commandrun"]
timestamp: 2026-08-26T09:53:19.118855+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A diagnostic command confirmed the 8b turboquant serve is active on port 8000 (PID 14869), while port 8008 did not respond. The 27B LaunchAgent plist is present but only its keys were grepped, not values. The curl output formatting conflated per-transfer HTTP codes, so port 8008 status should be rechecked with a per-URL request.

## Facts
- 8b model (qwen3-8b-tq4) is running on port 8000 via PID 14869: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python -m turboquant_mlx.serve --model .../qwen3-8b-tq4 --host 127.0.0.1 --port 8000 --prompt-concurrency 1 --metal-cache-limit-gb 4
- Port 8008 returned HTTP 000 (no response / unreachable) in this check
- LaunchAgent plist exists at /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist with Label, ProgramArguments, RunAtLoad, KeepAlive, StandardOutPath, StandardErrorPath, WorkingDirectory keys
- curl -w format string was reused per URL, so the printed 8000=/8008= pairs are not independently meaningful

## Concepts
- turboquant-mlx serve
- port diagnostics
- LaunchAgent

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`

_Importance: 4 · Confidence: 1_
