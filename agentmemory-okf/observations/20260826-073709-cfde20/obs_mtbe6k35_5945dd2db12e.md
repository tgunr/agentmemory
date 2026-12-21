---
type: CommandRun
title: Python process memory snapshot: 190 procs, 320 MB total
description: Ran python-examine snapshot.py 12 to identify top RSS Python processes on macOS
resource: agentmemory://observation/obs_mtbe6k35_5945dd2db12e
tags: ["macOS process memory inspection", "RSS memory usage", "MCP stdio watchdog processes", "TurboQuant-MLX model server", "hermes agent runtime processes", "Python virtual environments", "commandrun"]
timestamp: 2026-08-27T10:40:46.261174+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 4
confidence: 1
---
# Summary

A diagnostic snapshot of the top 12 Python processes by RSS showed 190 Python processes totalling ~320 MB, dominated in count by 168 MCP stdio watchdog processes (119 MB) and in single-process size by the TurboQuant-MLX model server at 86.7 MB. The script explicitly flags the MLX server as safe to kill for memory reclamation while warning that tui_gateway/hermes/gateway processes are the agent runtime and must not be killed. This establishes the baseline process/infra topology for the machine before any memory cleanup.

## Facts
- Command: python3 ~/.hermes/skills/macos/python-examine/scripts/snapshot.py 12 (timeout 60, exit code 0)
- Total: 190 python processes consuming ~320 MB RSS
- Largest single process: TurboQuant-MLX model server, pid 88060, 86.7 MB — `.venv/bin/python -m turboquant_mlx.serve --model qwen3-14b-tq4 --host 127.0.0.1 --port 8000 --metal-cache-limit-gb 4 --prompt-concurrency 1`
- Biggest category by count: "MCP stdio watchdog" — 168 processes, 119.4 MB total
- tui_gateway entry (agent runtime): 4 processes, 33.3 MB (pids 41641, 4174, 90341, 31753, miniconda base python3.13)
- hermes_cli serve: 3 processes, 20.4 MB; hermes desktop serve (isolated): 1 process, 16.5 MB (pid 50694, pyenv 3.13.2)
- Other: hermes CLI 4 procs / 6.4 MB, slash command worker 3 procs / 6.1 MB, uvicorn dev server pid 1285 / 4.9 MB (port 5001), hermes-webui server.py pid 1292 / 3.0 MB
- snapshot.py itself used 16.3 MB (pid 47417); parent bash wrapper pid 46986 used 7.0 MB
- Script note: TurboQuant-MLX server (pid 88060) is safe to kill for RAM reclamation and is NOT the gateway; do not kill tui_gateway/hermes/gateway processes
- Multiple Python environments in use: pyenv 3.13.2, miniconda base python3.13, ~/.venv, ~/.hermes/hermes-agent/venv, hermes-agent/.venv, and turboquant-mlx/.venv

## Concepts
- macOS process memory inspection
- RSS memory usage
- MCP stdio watchdog processes
- TurboQuant-MLX model server
- hermes agent runtime processes
- Python virtual environments

## Files
- `/Users/davec/.hermes/skills/macos/python-examine/scripts/snapshot.py`
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`
- `/Users/davec/hermes-webui/server.py`

_Importance: 4 · Confidence: 1_
