---
type: Search
title: Found TurboQuant model switch entries in Hermes config
description: Searched /Users/davec/.hermes/profiles/ollama/config.yaml for tq patterns
resource: agentmemory://observation/obs_mt9yuuyh_bc841e757f51
tags: ["Hermes config", "ollama profile", "TurboQuant MLX model switching", "tq_switch.sh", "YAML configuration", "search"]
timestamp: 2026-08-26T10:44:00.183176+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

A file search was performed on the Hermes ollama profile config to locate TurboQuant (tq) model switch configuration entries. The results show YAML-defined exec commands at lines 600-613 that call tq_switch.sh with parameters 8, 14, 27, and stop, indicating configured shortcuts for switching between different quantized MLX model variants and stopping the model.

## Facts
- Searched config file /Users/davec/.hermes/profiles/ollama/config.yaml for patterns tq08, tq14, tq27, tq-stop
- Found matches at lines 600-613 including tq14 (param 14), tq27 (param 27), /tq08 (param 8), and tq08-stop (param stop)
- All commands invoke bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh with model-specific arguments
- Line 600-601 references a separate swap-llamacpp-model.sh script for model switching
- Total match count reported as 14

## Concepts
- Hermes config
- ollama profile
- TurboQuant MLX model switching
- tq_switch.sh
- YAML configuration

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/.hermes/scripts/swap-llamacpp-model.sh`

_Importance: 3 · Confidence: 1_
