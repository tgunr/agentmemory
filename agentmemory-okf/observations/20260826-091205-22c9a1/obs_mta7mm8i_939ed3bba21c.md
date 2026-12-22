---
type: CommandRun
title: Verified tq27 local model then restored cloud via tq-stop
description: Ran hermes status and tq_switch.sh stop to confirm model switch and cloud fallback
resource: agentmemory://observation/obs_mta7mm8i_939ed3bba21c
tags: ["model switching", "local MLX model deployment", "TurboQuant / Hermes gateway", "cloud model fallback", "切换模型", "commandrun"]
timestamp: 2026-08-26T14:49:32.173164+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

Confirmed the local Qwen3 27B model was active under the turboquant provider after the /tq27 switch, then executed the stop script which unloaded the local model, restarted the gateway, and restored Hermes to the cloud model kilocode/tencent/hy3:free.

## Facts
- After /tq27, hermes status showed Model: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 and Provider: turboquant
- Running tq_switch.sh stop switched model to kilocode/tencent/hy3:free and restarted the gateway
- tq-stop output: "All TurboQuant serves stopped (model unloaded) — Hermes back on cloud"
- Exit code 0, no errors

## Concepts
- model switching
- local MLX model deployment
- TurboQuant / Hermes gateway
- cloud model fallback
- 切换模型

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 5 · Confidence: 1_
