---
type: CommandRun
title: Model switching test script failed at first 8B switch
description: Attempted 8B→14B→27B→8B switch cycle; exit code 255 after first switch
resource: agentmemory://observation/obs_mt9vyigx_5638485c2d3a
tags: ["model switching script", "turboquant-mlx local LLM serving", "curl health check on /v1/models", "exit code 255 failure diagnosis", "pipe to interpreter security warning", "本地模型服务切换", "commandrun"]
timestamp: 2026-08-26T09:22:51.772506+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

The agent tried to validate the tq_switch.sh helper by cycling through 8B, 14B, 27B, and back to 8B model configurations. The confirmation that port 8000 was down succeeded, but the command aborted with exit code 255 immediately after starting the first 8B switch, so no switching behavior was actually validated. The final-state checks never executed, leaving the model serving state unknown after a partial run.

## Facts
- Initial state verification: no server on port 8000 (HTTP code 000 confirms server down)
- Command chain: tq_switch.sh 8, then 14, then 27, then 8 again, then final state checks
- Output stopped at "=== switch to 8B ===" with exit_code 255 — the first switch failed or was interrupted
- Script path: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Verification used curl to http://127.0.0.1:8000/v1/models and pgrep for "turboquant_mlx.serve"
- Security scan flagged "curl | python3" pipe-to-interpreter as HIGH risk, auto-approved by smart approval
- Workdir: /Users/davec

## Concepts
- model switching script
- turboquant-mlx local LLM serving
- curl health check on /v1/models
- exit code 255 failure diagnosis
- pipe to interpreter security warning
- 本地模型服务切换

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
