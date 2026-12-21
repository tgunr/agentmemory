---
type: FileRead
title: Read tq_switch.sh model switching script
description: Lines 25-44 of 151, shell script for switching Qwen3 MLX models
resource: agentmemory://observation/obs_mtbclx7i_ecee4972a13c
tags: ["shell script model switching", "LaunchAgent plists", "MLX Qwen3 models", "turboquant model switching", "切换Qwen3模型", "fileread"]
timestamp: 2026-08-27T09:56:43.994380+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 4
confidence: 1
---
# Summary

Read the first portion of tq_switch.sh, a shell script that manages switching between Qwen3 MLX model sizes (8B, 14B, 27B). It defines environment variables for the Python venv, LaunchAgent plists, gateway name, marker file, port, and profile config, then declares a MODELS array mapping size labels to model file paths. This is infrastructure for model selection in the TurboQuant MLX workflow.

## Facts
- Path: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- PY points to /Users/davec/.hermes/hermes-agent/.venv/bin/python
- LaunchAgent plists: com.turboquant.serve.plist and net.polymicro.ollama.plist
- GW=ai.hermes.gateway, MARKER=/Users/davec/.hermes/turboquant-current-model
- MODE defaults to "27", PORT=8000, PROFILE_CFG=global config.yaml
- MODELS array lists three Qwen3 models: 8b, 14b, and 27B with distinct file paths
- File is 151 lines, 5960 bytes; read was truncated at line 44

## Concepts
- shell script model switching
- LaunchAgent plists
- MLX Qwen3 models
- turboquant model switching
- 切换Qwen3模型

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
