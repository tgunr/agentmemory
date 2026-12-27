---
type: FileRead
title: Read TurboQuant switch script stop and mode 8 launch
description: tq_switch.sh lines 30-49 show stop handling and the mode 8 server start command
resource: agentmemory://observation/obs_mt9xucxs_fee45d8cf27e
tags: ["TurboQuant MLX model serving", "shell script service lifecycle", "model switching on port 8000", "turboquant_mlx.serve CLI", "Metal cache configuration", "fileread"]
timestamp: 2026-08-26T10:15:37.210763+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

Read lines 30-49 of tq_switch.sh, showing the stop branch and the mode 8 launch path. The script tears down existing TurboQuant serves, then starts a Qwen3 8B TQ4 model on 127.0.0.1:8000 through turboquant_mlx.serve. The file has 84 lines and this read was truncated, so the next section starts at line 50.

## Facts
- Read returned lines 30-49 of 84 total lines (file_size 2827, truncated true); hint says use offset=50 to continue.
- Lines 30-35 show stop-case handling: if the server is still up on :8000 after stop, it echoes STILL up on :8000 after stop and exits 1; otherwise it echoes All TurboQuant serves stopped and exits 0.
- The script calls tear_down before switching, then uses case "$MODE"; mode 8 sets PORT=8000 and MODEL=/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4.
- Mode 8 launches in background with nohup "$VENV" -m turboquant_mlx.serve --model "$MODEL" --host 127.0.0.1 --port "$PORT" --prompt-concurrency 1 --metal-cache-limit-gb 4 >/Users/davec/Library/Logs/turboquant-8b-serve.log 2>&1 &

## Concepts
- TurboQuant MLX model serving
- shell script service lifecycle
- model switching on port 8000
- turboquant_mlx.serve CLI
- Metal cache configuration

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/Library/Logs/turboquant-8b-serve.log`

_Importance: 2 · Confidence: 1_
