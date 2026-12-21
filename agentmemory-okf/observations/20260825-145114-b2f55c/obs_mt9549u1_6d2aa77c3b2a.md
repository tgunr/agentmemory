---
type: file_edit
title: Added tq08 start/stop exec commands to Hermes profile config
description: Hermes ollama profile YAML configuration
resource: agentmemory://observation/obs_mt9549u1_6d2aa77c3b2a
tags: ["Hermes profile configuration", "YAML exec commands", "turboquant MLX", "file_edit"]
timestamp: 2026-08-25T20:51:30.883869+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 4
confidence: 1
---
# Summary

Added two new exec command definitions (tq08 start and tq08-stop) to the Hermes profile configuration file, pointing to the tq08.sh script in the turboquant-mlx-work directory. This extends the available session commands for managing turboquant MLX workloads.

## Facts
- Modified /Users/davec/.hermes/profiles/ollama/config.yaml via patch replace mode
- Added tq08 entry: type exec, command bash /Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh start
- Added tq08-stop entry: type exec, command bash /Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh stop
- Inserted after existing tq27 entry, before reset entry at line 608
- Patch succeeded with lint status ok

## Concepts
- Hermes profile configuration
- YAML exec commands
- turboquant MLX

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 4 · Confidence: 1_
