---
type: FileRead
title: Read tq_switch.sh model-switch and teardown logic
description: Inspecting /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh lines 60+ for local TurboQuant model switching.
resource: agentmemory://observation/obs_mtbetir1_38d5f1748408
tags: ["TurboQuant MLX model serving", "Hermes model selector", "launchd service restart", "Ollama teardown", "port conflict avoidance", "fileread"]
timestamp: 2026-08-27T10:58:37.731860+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 4
confidence: 1
---
# Summary

The file implements switching Hermes between local TurboQuant MLX models and a cloud fallback, with teardown helpers for the TurboQuant server and Ollama. The stop path verifies the local port is down, clears the marker, restores kilocode/tencent/hy3:free, and restarts the gateway. These details matter for safely managing model/process state and avoiding port conflicts.

## Facts
- set_hermes_model runs $PY $MODEL_EDIT $PROFILE_CFG with model id, provider turboquant, base URL http://127.0.0.1:${PORT}/v1, and context.
- restore_cloud_model writes kilocode/tencent/hy3:free via the same model editor with provider kilocode, empty model value, and 128000 context.
- bounce_gateway runs launchctl kickstart -k user/$(id -u)/${GW} and reports restart success or a warning to run /reset manually.
- tear_down unloads launchd plist $LA, kills turboquant_mlx.serve and turboquant-serve-vlm, then sleeps 4 seconds.
- tear_down_ollama unloads $OLLA_LA, kills ollama serve and Ollama llama-server/MacOS processes, then sleeps 2; it frees Ollama RAM on /tq08, /tq14, and /tq27 but not /tq-stop.
- stop tears down TurboQuant, verifies :$PORT is no longer responding via curl to /v1/models, removes $MARKER, restores the cloud model, and bounces the gateway; Ollama remains running.
- Switch path calls tear_down and tear_down_ollama, writes MODEL to $MARKER, then best-effort launchctl load $LA; a blind nohup fallback was avoided because double-spawning can fight over :8000 and wedge generation.
- Context windows: mode 8 and 14 use 131072; mode 27 uses 262144; default is 131072.
- Usage is tq_switch.sh {8|14|27|stop}; invalid model exits 1.
- Read output was truncated after the beginning of the launchctl load in the switch path.

## Concepts
- TurboQuant MLX model serving
- Hermes model selector
- launchd service restart
- Ollama teardown
- port conflict avoidance

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
