---
type: CommandRun
title: Blocked model-switch check on local MLX server :8000
description: Attempted to switch turboquant-mlx models 27 and 8, stop/restart, and verify live model via curl piped to python3
resource: agentmemory://observation/obs_mt9vzvx1_bba7e2237a4a
tags: ["model switching / model routing", "MLX server", "turboquant quantization", "security scan: pipe to interpreter", "OpenAI-compatible /v1/models endpoint", "commandrun"]
timestamp: 2026-08-26T09:23:55.858684+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

The operator tried to switch the local MLX inference model through tq_switch.sh, toggling model 27 then 8, restarting, and checking which model was live on port 8000. The entire command was rejected by a security policy because of the curl | python3 pipe, so execution produced no output and no confirmation of the active model.

## Facts
- Command ran bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 27, then 8, then tq_switch.sh stop, slept 2s, then restarted with 8.
- Verification used curl against http://127.0.0.1:8000/v1/models and piped JSON into python3 to print UP model ids.
- Security scan flagged the command as HIGH risk due to piping curl output directly to python3 interpreter (untrusted downloaded content executed without inspection); suggested alternatives were tirith run or vet.
- Command was blocked by the hook and auto-approved by smart approval, returning exit_code 255 with empty output, so no model-switch results were observed.

## Concepts
- model switching / model routing
- MLX server
- turboquant quantization
- security scan: pipe to interpreter
- OpenAI-compatible /v1/models endpoint

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
