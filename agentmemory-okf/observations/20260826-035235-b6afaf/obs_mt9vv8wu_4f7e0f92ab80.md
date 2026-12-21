---
type: CommandRun
title: Model switch test script halted mid-run with exit code 255
description: Attempted stop/switch cycle across 8B/14B/27B MLX models via tq_switch.sh
resource: agentmemory://observation/obs_mt9vv8wu_4f7e0f92ab80
tags: ["MLX model switching", "tq_switch.sh", "local inference server health check", "shell script exit codes (255)", "cambio de modelo MLX", "curl pipe to python security scan", "commandrun"]
timestamp: 2026-08-26T09:20:19.415653+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 6
confidence: 1
---
# Summary

A verification script was run to exercise the full model-switching lifecycle (stop → 8B → 14B → 27B → 8B) against the local MLX inference server on port 8000. It aborted immediately after the "STEP 1: STOP" banner with exit code 255, leaving no output from tq_switch.sh stop — so the health checks and subsequent model switches never executed. The root cause needs investigation: either tq_switch.sh stop returns a non-zero exit when nothing is running, or the script has a hard failure in its stop path.

## Facts
- Server on port 8000 was already down before the run (curl returned HTTP code 000)
- Command output stops after "=== STEP 1: STOP ===" — the tq_switch.sh stop step produced no output visible
- Exit code 255, meaning the script aborted early (likely tq_switch.sh stop failed or exited non-zero)
- The final curl pipe to python3 was flagged by a security scan ("Pipe to interpreter") but auto-approved by smart approval
- Test intended to run: stop, switch to 8, 14, 27, then back to 8, verifying /v1/models health at each stage
- Workdir was /Users/davec; scripts live in /Users/davec/MCP_Local/turboquant-mlx-work/

## Concepts
- MLX model switching
- tq_switch.sh
- local inference server health check
- shell script exit codes (255)
- cambio de modelo MLX
- curl pipe to python security scan

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 6 · Confidence: 1_
