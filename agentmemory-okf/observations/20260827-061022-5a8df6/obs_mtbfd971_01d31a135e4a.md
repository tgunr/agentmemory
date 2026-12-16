---
type: CommandRun
title: Local LLM Inference Timeout
description: Testing model latency via curl to local server
resource: agentmemory://observation/obs_mtbfd971_01d31a135e4a
tags: ["LLM inference latency", "Local API endpoint", "Command timeout", "MLX model serving", "commandrun"]
timestamp: 2026-08-27T11:13:58.412667+00:00
source: agentmemory
session_id: 20260827_061022_5a8df6
importance: 4
confidence: 1
---
# Summary

An attempt was made to benchmark the response time of a local Qwen3-8b model via an HTTP request. The request failed because the inference process exceeded the 60-second timeout limit set in the curl command.

## Facts
- Command attempted to call /v1/chat/completions on localhost:8000
- Model target: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- The curl command timed out after 60 seconds (exit code 124)

## Concepts
- LLM inference latency
- Local API endpoint
- Command timeout
- MLX model serving

## Files
- `/tmp/tq_test.json`

_Importance: 4 · Confidence: 1_
