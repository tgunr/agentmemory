---
type: FileRead
title: Read tq_switch.sh lines 120-164: model switch/stop logic
description: Reading continuation of turboquant-mlx-work/tq_switch.sh (171 lines total)
resource: agentmemory://observation/obs_mtbdjk5x_510d9ee1e88d
tags: ["launchd KeepAlive plist reload", "Ollama RAM teardown before model switch", "Hermes model selector update", "gateway bounce", "bash script model switching with curl health polling", "port conflict / double-spawn wedge on :8000", "fileread"]
timestamp: 2026-08-27T10:22:53.392869+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

This read covers the middle of tq_switch.sh, showing how the script switches between 8/14/27-bit TurboQuant models and how stop restores the cloud model via the gateway. The key mechanism is tearing down Ollama to reclaim RAM, reloading a model-agnostic launchd plist with KeepAlive, and safely restarting the server to avoid :8000 port conflicts over SSH. Understanding this helps maintain reliable model switching and avoid wedge states.

## Facts
- File is /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh, 171 lines, 6743 bytes; this read returned lines 120-164 and is truncated, with offset=165 available for the remainder.
- CLI usage is tq_switch.sh {8|14|27|stop}; mode selects model via model_path function and writes the model path to a MARKER file.
- Context window per mode: 8 and 14 use CTX=131072, 27 uses CTX=262144, default 131072.
- The stop branch removes the marker, calls restore_cloud_model and bounce_gateway, unloads TurboQuant from RAM while leaving Ollama running, then exits 0.
- Switch flow calls tear_down then tear_down_ollama to free Ollama RAM, writes "$MODEL" to "$MARKER", and launchctl load "$LA" (launchd plist is model-agnostic now with KeepAlive).
- After launchctl load, it sleeps 2 then checks http://127.0.0.1:$PORT/v1/models; if unreachable it falls back to nohup /bin/bash .../turboquant-serve.sh with log at /Users/davec/Library/Logs/turboquant-serve.log.
- Comment explains SSH launchctl load can I/O-error even when scheduled, so a blind || nohup fallback would double-spawn and two instances fight for :8000 (one wedges with no socket, /health ok but generation hangs forever).
- It polls up to 90 iterations for the /v1/models endpoint, then prints "TurboQuant $MODE up on :$PORT ($MODEL)" and calls set_hermes_model "$MODEL" "$CTX".

## Concepts
- launchd KeepAlive plist reload
- Ollama RAM teardown before model switch
- Hermes model selector update
- gateway bounce
- bash script model switching with curl health polling
- port conflict / double-spawn wedge on :8000

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh`
- `/Users/davec/Library/Logs/turboquant-serve.log`

_Importance: 4 · Confidence: 1_
