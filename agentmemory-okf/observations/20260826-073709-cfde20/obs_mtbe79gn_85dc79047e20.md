---
type: CommandRun
title: Python memory snapshot via snapshot.py
description: Ran snapshot.py 8 to list top 8 Python processes by RSS
resource: agentmemory://observation/obs_mtbe79gn_85dc79047e20
tags: ["Python process memory monitoring", "RSS memory usage", "TurboQuant-MLX model server", "commandrun"]
timestamp: 2026-08-27T10:41:19.264975+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 5
confidence: 1
---
# Summary

Executed snapshot.py to inspect Python memory usage. The tool reported 187 Python processes using 743 MB total, with TurboQuant-MLX model server (pid 88060, 89 MB) as the biggest single consumer, safe to kill for RAM, while agent-related processes must be preserved.

## Facts
- Command: python3 ~/.hermes/skills/macos/python-examine/scripts/snapshot.py 8, exit_code 0
- Total: 187 python processes consuming 743 MB
- Largest single consumer: TurboQuant-MLX server pid 88060 at 89.3 MB
- MCP stdio watchdog class: 168 processes, 229.0 MB total
- Note: safe to kill TurboQuant-MLX for RAM; do not kill tui_gateway/hermes/gateway processes

## Concepts
- Python process memory monitoring
- RSS memory usage
- TurboQuant-MLX model server

## Files
- `~/.hermes/skills/macos/python-examine/scripts/snapshot.py`

_Importance: 5 · Confidence: 1_
