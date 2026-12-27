---
type: CommandRun
title: TurboQuant service final state verification
description: Service running on port 8000, live generation test passed
resource: agentmemory://observation/obs_mupvxzw5_235b3745ee3e
tags: ["TurboQuant MLX serving", "launchctl daemon management", "OpenAI-compatible chat completions API", "commandrun"]
timestamp: 2026-10-01T18:46:28.850492+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 6
confidence: 1
---
# Summary

The TurboQuant MLX serve daemon (com.turboquant.serve, PID 78377) is running and listening on port 8000. A live generation test with max_tokens=8 returned HTTP 200 in 2.218 seconds, confirming the service is functional and responsive.

## Facts
- launchctl shows com.turboquant.serve running with PID 78377 and status 0
- Port 8000 is listening via python3.1 process (PID 78377)
- Live chat completion request returned HTTP 200 in 2.218s with completion id chatcmpl-50cb59a0-6e97-4a70-bbb9-5d0cb2e31b26
- Model path used: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4

## Concepts
- TurboQuant MLX serving
- launchctl daemon management
- OpenAI-compatible chat completions API

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 6 · Confidence: 1_
