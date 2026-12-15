---
type: FileRead
title: Read tq_switch.sh shell script
description: Reviewing the unified TurboQuant-MLX model switching logic
resource: agentmemory://observation/obs_mupvjvt1_1998987492ff
tags: ["unified memory management", "launchd service management", "model switching", "bash scripting", "MLX", "fileread"]
timestamp: 2026-10-01T18:35:30.370532+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 6
confidence: 1
---
# Summary

The user inspected the `tq_switch.sh` script which orchestrates local LLM model switching. It coordinates memory management by toggling Ollama, updating Hermes configuration files, and restarting the gateway service to ensure the active model matches the selected size.

## Facts
- Script manages switching between 8B, 14B, and 27B Qwen3 models on port 8000.
- Switching models involves tearing down Ollama to free unified memory on 32GB Mac.
- The script uses `model_edit.py` to update the `model:` block in `config.yaml`.
- Uses `launchctl kickstart -k` to bounce the Hermes gateway after config changes.
- Supports a `/tq-stop` command to unload local models and restore cloud models.

## Concepts
- unified memory management
- launchd service management
- model switching
- bash scripting
- MLX

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`

_Importance: 6 · Confidence: 1_
