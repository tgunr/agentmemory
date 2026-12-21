---
type: CommandRun
title: Read turboquant-mlx model-switch script tq_switch.sh
description: Checked ~/.config/kilo/command/tq08 (absent) and the TurboQuant-MLX switch script
resource: agentmemory://observation/obs_mtama4zl_2a18a16132e8
tags: ["TurboQuant MLX quantization", "Hermes model configuration", "launchd service management", "Ollama RAM management", "YAML config model block editing", "MLX local inference server", "commandrun"]
timestamp: 2026-08-26T21:39:44.191048+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 6
confidence: 1
---
# Summary

The user inspected the local TurboQuant-MLX model-switching script because the expected Kilo quick-command file was missing. The script reveals a full workflow: load one quantized MLX model on port 8000, rewrite the Hermes config model block, and restart the gateway. This matters because any model changes depend on this script and the shared Hermes config.yaml, so mistakes affect the live gateway.

## Facts
- ~/.config/kilo/command/tq08 does not exist (NOT FOUND), so that quick-command path is not configured.
- tq_switch.sh is a bash script that switches TurboQuant-MLX models (8B, 14B, 27B) all on port 8000; only one model runs at a time because a 32 GB Mac cannot hold all three in unified memory.
- Model paths: 8 - qwen3-8b-tq4, 14 - qwen3-14b-tq4, 27 - Qwen3.8-27B-tq4-g64, all under /Users/davec/MCP_Local/turboquant-mlx-work (27B under turboquant-mlx).
- Serve runs via /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python; Hermes config editing via /Users/davec/.hermes/hermes-agent/.venv/bin/python calling /Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py on /Users/davec/.hermes/config.yaml.
- Switching rewrites the active Hermes profile model: block to the local model id with provider turboquant pointing at http://127.0.0.1:8000/v1, then bounces the gateway with launchctl kickstart -k for ai.hermes.gateway to avoid a manual /reset (~2s outage).
- Each switch also tears down Ollama to free its RAM, except /tq-stop which leaves Ollama running and restores the cloud model kilocode/tencent/hy3:free.
- Stop path unloads com.turboquant.serve.plist, kills turboquant_mlx.serve and turboquant-serve-vlm, and uses marker file /Users/davec/.hermes/turboquant-current-model; Ollama plist is net.polymicro.ollama.plist.

## Concepts
- TurboQuant MLX quantization
- Hermes model configuration
- launchd service management
- Ollama RAM management
- YAML config model block editing
- MLX local inference server

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`
- `/Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist`

_Importance: 6 · Confidence: 1_
