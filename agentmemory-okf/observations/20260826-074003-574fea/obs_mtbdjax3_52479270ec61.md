---
type: FileRead
title: Read tq_switch.sh lines 33-87 (model switching script)
description: Shell script for swapping Hermes models between local turboquant MLX models and cloud
resource: agentmemory://observation/obs_mtbdjax3_52479270ec61
tags: ["launchd / launchctl kickstart", "Hermes config model selector", "MLX turboquant quantization", "shell script functions", "idempotent config editing", "fileread"]
timestamp: 2026-08-27T10:22:41.410712+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

The read revealed the middle of a shell script that switches the Hermes gateway between local MLX turboquant models and a cloud fallback by editing the global config.yaml and restarting the launchd gateway. This matters because any config change must account for the gateway's launchd-managed lifecycle and the model_edit.py helper interface.

## Facts
- File is /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh, 171 lines total, 6743 bytes; this read covered lines 33-87 (offset 33, limit 55).
- detect_gateway() checks launchd jobs ai.hermes.gateway-ollama and ai.hermes.gateway via launchctl list user/$(id -u)/... and defaults to ai.hermes.gateway; result stored in GW.
- Model editing targets /Users/davec/.hermes/config.yaml (PROFILE_CFG) and helper /Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py (MODEL_EDIT); note the live gateway has no --profile flag and resolves models from the global config.yaml, not a profiles/ sub-config.
- MODELS array maps keys 8, 14, 27 to qwen3-8b-tq4, qwen3-14b-tq4, and Qwen3.8-27B-tq4-g64 under turboquant-mlx-work/turboquant-mlx; model_path() looks up entries by key.
- set_hermes_model() calls model_edit.py with profile cfg, model id, provider turboquant, endpoint http://127.0.0.1:${PORT}/v1, and context length; restore_cloud_model() resets to kilocode/tencent/hy3:free with provider kilocode and context 128000.
- bounce_gateway() runs launchctl kickstart -k user/$(id -u)/${GW} for an approximate 2s outage and relies on KeepAlive for self-healing; warns to run /reset manually if restart fails.

## Concepts
- launchd / launchctl kickstart
- Hermes config model selector
- MLX turboquant quantization
- shell script functions
- idempotent config editing

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`

_Importance: 5 · Confidence: 1_
