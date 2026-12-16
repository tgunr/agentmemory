---
type: CommandRun
title: Test local LLM endpoint via curl
description: Verifying connectivity to local model server
resource: agentmemory://observation/obs_mtbfdn9d_3e5595d15c51
tags: ["LLM inference API", "local model serving", "curl testing", "qwen3-8b", "commandrun"]
timestamp: 2026-08-27T11:14:16.582225+00:00
source: agentmemory
session_id: 20260827_061022_5a8df6
importance: 4
confidence: 1
---
# Summary

A background curl command was initiated to test the responsiveness and correctness of the local LLM inference server. The test uses a simple "pong" prompt to validate the API endpoint and model loading.

## Facts
- Target endpoint: http://127.0.0.1:8000/v1/chat/completions
- Model being tested: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Test payload: {"role":"user","content":"Reply with exactly: pong"}
- Output is being redirected to /tmp/tq_test.json

## Concepts
- LLM inference API
- local model serving
- curl testing
- qwen3-8b

## Files
- `/tmp/tq_test.json`

_Importance: 4 · Confidence: 1_
