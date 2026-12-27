---
type: CommandRun
title: Inspected TurboQuant serving config and active models
description: Ran ls, cat tq_switch.sh, and curl checks against ports 8000/8008/8080
resource: agentmemory://observation/obs_mt9wly54_0ed12b43bc10
tags: ["MLX model serving", "TurboQuant model switching", "LaunchAgent process management", "v1/models API endpoint", "shell pipe to interpreter security risk", "commandrun"]
timestamp: 2026-08-26T09:41:05.173303+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

The command inspected the Hermes Ollama config, listed the turboquant-mlx project directory, displayed the tq_switch.sh model-switching script, and polled local v1/models endpoints. It confirmed that port 8000 is actively serving Qwen3 4B, 9B, and 8B-tq4 models, while 8008 and 8080 are idle. The tq_switch.sh script manages serve processes via launchd with a tear_down/pkill fallback and supports switching between 8B, 14B, and 27B model variants.

## Facts
- Hermes Ollama config exists at /Users/davec/.hermes/profiles/ollama/config.yaml (26328 bytes, mode 600)
- tq_switch.sh at /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh switches models on port 8000: mode 8 uses qwen3-8b-tq4, mode 14 uses qwen3-14b-tq4, mode 27 uses Qwen3.8-27B-tq4-g64 via launchd plist com.turboquant.serve.plist or nohup fallback
- Port 8000 currently serves three models: mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Ports 8008 and 8080 have no active serving processes
- Security scan flagged the curl | python3 pipe-to-interpreter pattern as HIGH risk

## Concepts
- MLX model serving
- TurboQuant model switching
- LaunchAgent process management
- v1/models API endpoint
- shell pipe to interpreter security risk

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 5 · Confidence: 1_
