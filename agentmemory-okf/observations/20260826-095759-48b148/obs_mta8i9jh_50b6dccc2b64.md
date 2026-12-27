---
type: FileRead
title: Read tq_switch.sh model switching script
description: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
resource: agentmemory://observation/obs_mta8i9jh_50b6dccc2b64
tags: ["shell script", "model switching", "launchd", "Hermes gateway", "MLX serve", "fileread"]
timestamp: 2026-08-26T15:14:08.711894+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 6
confidence: 1
---
# Summary

Read the tq_switch.sh shell script which orchestrates switching between local TurboQuant-MLX model serves (8B/14B/27B) on port 8000. It manages both the MLX serve process via launchd and the Hermes gateway model selector through model_edit.py, ensuring the gateway points at the local turboquant provider after each switch. The stop path unloads the launchd plist, kills serve processes, and restores the cloud fallback model.

## Facts
- Script switches between Qwen3 8B, 14B, and 27B MLX models, all served on port 8000
- Only one model runs at a time due to 32 GB unified memory constraint
- Commands: tq_switch.sh 8, 14, 27, or stop
- Each switch rewrites Hermes model: block via model_edit.py and bounce-restarts gateway with launchctl kickstart -k
- stop tears down serves, unloads com.turboquant.serve.plist launchd agent, and restores cloud model kilocode/tencent/hy3:free
- Model paths: 8B=qwen3-8b-tq4, 14B=qwen3-14b-tq4, 27B=Qwen3.8-27B-tq4-g64
- Uses venvs at /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python and /Users/davec/.hermes/hermes-agent/.venv/bin/python
- Profile config at /Users/davec/.hermes/config.yaml; marker at /Users/davec/.hermes/turboquant-current-model
- Output was truncated after line ~85 (stop case)

## Concepts
- shell script
- model switching
- launchd
- Hermes gateway
- MLX serve

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 6 · Confidence: 1_
