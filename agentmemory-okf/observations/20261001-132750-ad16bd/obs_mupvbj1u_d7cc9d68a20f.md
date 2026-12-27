---
type: CommandRun
title: Port 8000 API probes show no listeners or responses
description: Diagnostic checks against a local server on TCP port 8000
resource: agentmemory://observation/obs_mupvbj1u_d7cc9d68a20f
tags: ["port 8000", "lsof", "curl", "OpenAI-compatible API", "v1/models", "v1/chat/completions", "local LLM server", "MLX inference", "commandrun"]
timestamp: 2026-10-01T18:29:00.592565+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

A diagnostic shell command checked whether a local server was listening on TCP port 8000 and probed OpenAI-compatible /v1/models and /v1/chat/completions endpoints. Both probes returned empty responses and lsof found no listeners, indicating the server likely was not running or reachable on that port even though the shell command exited successfully.

## Facts
- Ran lsof -nP -iTCP:8000 -sTCP:LISTEN and found no listeners on port 8000.
- Probed http://127.0.0.1:8000/v1/models with curl -s -m 5 and received an empty response body.
- Probed http://127.0.0.1:8000/v1/chat/completions with curl -s -m 20 using model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, message content "say ok", and max_tokens 5; the response body was empty.
- The terminal command reported exit_code 0 and error null despite empty API responses.

## Concepts
- port 8000
- lsof
- curl
- OpenAI-compatible API
- v1/models
- v1/chat/completions
- local LLM server
- MLX inference

_Importance: 3 · Confidence: 1_
