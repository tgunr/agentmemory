---
type: CommandRun
title: Health check curl command failed
description: Testing local LLM endpoint via curl
resource: agentmemory://observation/obs_mtbfhhhe_8a55b3cfd432
tags: ["LLM inference server", "HTTP timeout", "curl error", "MLX model deployment", "commandrun"]
timestamp: 2026-08-27T11:17:15.790189+00:00
source: agentmemory
session_id: 20260827_061022_5a8df6
importance: 5
confidence: 1
---
# Summary

A curl command used to verify the local LLM endpoint timed out after 180 seconds, resulting in an HTTP 000 status. This indicates the server at localhost:8000 is either not responding or the connection is being refused/dropped during the request.

## Facts
- Command attempted to call http://127.0.0.1:8000/v1/chat/completions
- Model specified: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- HTTP status code returned was 000
- The operation timed out after 180 seconds
- The output file /tmp/tq_test.json was not created because the request failed

## Concepts
- LLM inference server
- HTTP timeout
- curl error
- MLX model deployment

## Files
- `/tmp/tq_test.json`

_Importance: 5 · Confidence: 1_
