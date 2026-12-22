---
type: file_edit
title: Update tq_switch.sh port comments to :8000
description: TurboQuant MLX serve switching script comment revision
resource: agentmemory://observation/obs_mt925bbn_84300af149ef
tags: ["shell script configuration", "port assignment", "MLX model serving", "file_edit"]
timestamp: 2026-08-25T19:28:20.625115+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 4
confidence: 1
---
# Summary

Updated the header comments in tq_switch.sh so both the 14B and 27B TQ4 model switch commands now reference port :8000 instead of distinct legacy ports (:8080 and :8083), and replaced specific model names with generic size labels. The change reflects a simplified serving setup where only one model runs at a time due to unified memory constraints on the host machine.

## Facts
- Replaced comment for tq_switch.sh 14: old port :8080 with Qwen2.5-14B-Instruct TQ4, new port :8000 with generic "14B TQ4"
- Replaced comment for tq_switch.sh 27: old port :8083 (LaunchAgent) with Qwen3.8-27B TQ4, new port :8000 (LaunchAgent) with generic "27B TQ4"
- Script enforces single-model execution on a 32 GB Mac because 27B (~26 GB) and 14B (~22 GB) cannot fit in unified memory simultaneously
- VENV set to /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python; LaunchAgent at /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist
- Patch succeeded; lint skipped (no linter for .sh files)

## Concepts
- shell script configuration
- port assignment
- MLX model serving

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
