---
type: CommandRun
title: Local LLM Inference Timeout
description: Attempted POST request to local inference server
resource: agentmemory://observation/obs_mtbeozyl_5a80d0f02ab0
tags: ["LLM inference", "HTTP POST timeout", "local server connectivity", "commandrun"]
timestamp: 2026-08-27T10:55:06.670019+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 4
confidence: 1
---
# Summary

The agent attempted to test the local LLM server using curl, but the request exceeded the 60-second limit. The inference for the qwen3-14b model is taking longer than the current timeout threshold allows.

## Facts
- Endpoint: http://127.0.0.1:8000/v1/chat/completions
- Model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Command failed with exit code 124 due to a 60s timeout

## Concepts
- LLM inference
- HTTP POST timeout
- local server connectivity

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 4 · Confidence: 1_
