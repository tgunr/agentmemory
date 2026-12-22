---
type: file_edit
title: Add tq08 start/stop commands to Hermes config
description: /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_mt9u7r9b_ac102e63ff92
tags: ["Hermes configuration", "TurboQuant MLX serve management", "YAML config edit", "file_edit"]
timestamp: 2026-08-26T08:34:03.836955+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Added two new TurboQuant exec commands (tq08 and tq08-stop) to the Hermes configuration file for managing an 8B TQ4 TurboQuant serve instance on port 8008, inserted between existing tq27 and reset entries. The patch applied cleanly with no lint errors.

## Facts
- Patched config.yaml to insert tq08 and tq08-stop exec entries between tq27 and reset
- tq08 runs: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh start (start 8B TQ4 TurboQuant serve on :8008)
- tq08-stop runs: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh stop (stop 8B TQ4 TurboQuant serve on :8008)
- Patch applied successfully; lint status ok

## Concepts
- Hermes configuration
- TurboQuant MLX serve management
- YAML config edit

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
