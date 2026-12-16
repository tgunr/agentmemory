---
type: discovery
title: System inspection for TurboQuant logs and processes
description: Investigating running services and directory structure for TQ
resource: agentmemory://observation/obs_mtbfhto1_c66a6480fb4c
tags: ["launchctl service", "process discovery", "shell scripts", "TurboQuant", "discovery"]
timestamp: 2026-08-27T11:17:31.546776+00:00
source: agentmemory
session_id: 20260827_061022_5a8df6
importance: 3
confidence: 1
---
# Summary

The user performed a system inspection to identify running TurboQuant services and locate relevant logs or configuration files. The command confirmed that 'com.turboquant.serve' is active and mapped out the file structure of the turboquant-mlx-work directory.

## Facts
- The launchctl service 'com.turboquant.serve' (PID 16636) is currently running.
- TurboQuant files are located in /Users/davec/MCP_Local/turboquant-mlx-work/.
- Key files in the work directory include tq_switch.sh, model_edit.py, and turboquant-serve.sh.
- Directories 'qwen3-8b-tq4' and 'qwen3-8b-trades-placeholder' exist in the work directory.

## Concepts
- launchctl service
- process discovery
- shell scripts
- TurboQuant

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`
- `/Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh`

_Importance: 3 · Confidence: 1_
