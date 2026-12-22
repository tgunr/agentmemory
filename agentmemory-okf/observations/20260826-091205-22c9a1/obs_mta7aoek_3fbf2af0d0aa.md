---
type: file_write
title: tq_switch.sh model switching script written
description: Wrote /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh (4722 bytes)
resource: agentmemory://observation/obs_mta7aoek_3fbf2af0d0aa
tags: ["bash script", "model switching", "launchd / LaunchAgents", "Hermes gateway config", "MLX serve", "TurboQuant", "file_write"]
timestamp: 2026-08-26T14:40:15.113758+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

A bash switch script was written to manage local TurboQuant-MLX model serving on a memory-constrained Mac. It handles flipping between 8B/14B/27B models, updates the Hermes gateway's model selector, restarts the gateway via launchctl, and provides a stop path that unloads the launchd plist and restores the cloud fallback model.

## Facts
- Script switches between TurboQuant-MLX models 8B, 14B, 27B on port :8000; only one runs at a time due to 32 GB unified memory limit
- Supported modes: 8 (qwen3-8b-tq4), 14 (qwen3-14b-tq4), 27 (Qwen3.8-27B-tq4-g64 via serve_vlm), stop (tear down and restore cloud model)
- Uses venvs: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python and /Users/davec/.hermes/hermes-agent/.venv/bin/python
- LaunchAgent: /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist; gateway service: ai.hermes.gateway
- Rewrites Hermes profile model block at /Users/davec/.hermes/profiles/default/config.yaml via model_edit.py and restarts gateway with launchctl kickstart -k
- Stop path unloads plist, pkill serves, removes marker file, restores kilocode/tencent/hy3:free cloud model, bounces gateway
- Write verified: bytes_written=4722, dirs_created=true, verified=true, lint=skipped

## Concepts
- bash script
- model switching
- launchd / LaunchAgents
- Hermes gateway config
- MLX serve
- TurboQuant

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
