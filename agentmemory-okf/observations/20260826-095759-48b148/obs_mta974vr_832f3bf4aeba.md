---
type: discovery
title: TurboQuant MLX serve confirmed hung: second request also times out
description: Diagnostic probe of serve process on qwen3-14b-tq4
resource: agentmemory://observation/obs_mta974vr_832f3bf4aeba
tags: ["TurboQuant MLX", "serve hang", "LLM inference stall", "prompt concurrency", "Metal cache limit", "discovery"]
timestamp: 2026-08-26T15:33:29.074152+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 7
confidence: 1
---
# Summary

A follow-up diagnostic request to the TurboQuant MLX serve also timed out, confirming the serve is hung rather than a one-off slow request. The process remains alive at ~12% CPU, suggesting a stuck thread or deadlock rather than a fully idle wedge, and the serve log shows no new completion activity for the second attempt.

## Facts
- Second quick chat completion request also hangs: curl exit 28, HTTP status 000 after 20.002s timeout
- Serve process PID 47994 is alive at 12.0% CPU with 0:10.08 accumulated CPU time (not fully wedged at 0%)
- Serve log last shows prompt processing completed 14/14 at 05:15:18; no new completion request logged for the second attempt
- Serve config: model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, host 127.0.0.1:8000, prompt-concurrency 1, metal-cache-limit-gb 4
- Confirms TurboQuant serve is stuck and not recovering between requests

## Concepts
- TurboQuant MLX
- serve hang
- LLM inference stall
- prompt concurrency
- Metal cache limit

## Files
- `/Users/davec/Library/Logs/turboquant-14b-serve.log`

_Importance: 7 · Confidence: 1_
