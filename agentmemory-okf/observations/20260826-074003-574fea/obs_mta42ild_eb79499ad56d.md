---
type: Error
title: MLX inference server on localhost:8000 unreachable (connection timeout)
description: Both Qwen3.5 9B and 4B generation requests timed out after 40s
resource: agentmemory://observation/obs_mta42ild_eb79499ad56d
tags: ["MLX inference server", "connection timeout", "localhost:8000 API endpoint", "Qwen3.5", "error"]
timestamp: 2026-08-26T13:09:55.446092+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

Two chat completion requests were sent to a local MLX inference server at localhost:8000 for Qwen3.5-9B-4bit and Qwen3.5-4B-MLX-4bit models. Both curls failed with exit code 28, indicating a connection timeout after 40 seconds, meaning the inference server is not running or not bound to port 8000.

## Facts
- curl to http://localhost:8000/v1/chat/completions for model mlx-community/Qwen3.5-9B-4bit exited with code 28 (connection timeout)
- curl to http://localhost:8000/v1/chat/completions for model mlx-community/Qwen3.5-4B-MLX-4bit exited with code 28 (connection timeout)
- Both requests used max_tokens=5, temperature=0, message "say hi", and --max-time 40
- No response body was received from either endpoint; the MLX API server is not accepting connections on port 8000

## Concepts
- MLX inference server
- connection timeout
- localhost:8000 API endpoint
- Qwen3.5

_Importance: 4 · Confidence: 1_
