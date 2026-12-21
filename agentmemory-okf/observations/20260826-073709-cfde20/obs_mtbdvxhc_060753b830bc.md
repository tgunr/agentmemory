---
type: CommandRun
title: Python process memory usage snapshot
description: Listed running Python processes by RSS on macOS to identify memory hogs
resource: agentmemory://observation/obs_mtbdvxhc_060753b830bc
tags: ["process memory monitoring", "ps RSS sorting", "Python server processes", "TurboQuant MLX server", "Hermes agent gateway", "commandrun"]
timestamp: 2026-08-27T10:32:30.524521+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 3
confidence: 1
---
# Summary

Ran a ps/awk pipeline to enumerate Python processes sorted by RSS. The turboquant-mlx server for qwen3-14b-tq4 dominates at about 1.87 GB, while Hermes gateway and TUI processes account for the rest. This provides a memory baseline for diagnosing pressure on the machine.

## Facts
- Command used ps -A with awk to filter Python processes and sort by RSS descending, converting RSS to MB via rss/1024.
- Largest process: 1868.5 MB, turboquant_mlx.serve with model qwen3-14b-tq4 on 127.0.0.1:8000, metal-cache-limit-gb 4, prompt-concurrency 1.
- Next largest: hermes serve --isolated at 295.4 MB (port 0, SSH session token file), hermes_cli.main serve at 263.2 MB, and hermes gateway run --replace --external-supervisor at 96.1 MB.
- Multiple tui_gateway.entry processes at roughly 71-76 MB each, plus slash_worker processes: one at 46.1 MB using qwen3-8b-tq4 and one at 26.5 MB using z-ai/glm-5.2:free.
- Other processes: hermes-webui/server.py at 37.6 MB, uvicorn app.main:app on 127.0.0.1:5001 at 4.9 MB, and an ssh ControlMaster connection to 192.168.8.x whose output was truncated.

## Concepts
- process memory monitoring
- ps RSS sorting
- Python server processes
- TurboQuant MLX server
- Hermes agent gateway

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/hermes-webui/server.py`

_Importance: 3 · Confidence: 1_
