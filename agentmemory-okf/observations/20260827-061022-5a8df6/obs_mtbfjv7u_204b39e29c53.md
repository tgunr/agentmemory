---
type: CommandRun
title: Tail turboquant-serve error and access logs to diagnose endpoint failures
description: Inspecting server logs for 404s and model-loading behavior
resource: agentmemory://observation/obs_mtbfjv7u_204b39e29c53
tags: ["server log diagnostics", "404 endpoint mismatch", "OpenAI-compatible API", "Ollama API compatibility", "prompt cache", "model loading path", "本地推理服务日志", "commandrun"]
timestamp: 2026-08-27T11:19:05.450217+00:00
source: agentmemory
session_id: 20260827_061022_5a8df6
importance: 4
confidence: 1
---
# Summary

A log inspection of the turboquant-serve Server showed the OpenAI-compatible routes (/v1/models, /v1/chat/completions, /health) responding 200, while Ollama-style routes (/api/tags, /api/show, /props, /version) return 404, indicating client compatibility gaps. A specific model path (Qwen3.8-27B-tq4-g64) returns 404 on /v1/models while the qwen3-8b-tq4 work model returns 200, suggesting the 27B model isn't loaded or registered by this server instance. Prompt cache shows no reuse (0 sequences), so long ~33k-token prompts are reprocessed each request.

## Facts
- Command tails /Users/davec/Library/Logs/turboquant-serve.err and /Users/davec/Library/Logs/turboquant-serve.log (last 40 lines each).
- Working endpoints in .err: GET /v1/models 200, POST /v1/chat/completions 200, GET /health 200.
- POST /api/show returns 404 repeatedly (Ollama-compatible endpoint not implemented).
- In .log (access log), unsupported Ollama-style routes return 404: GET /props, GET /version, /api/v1/models, /api/tags, /v1/props, /api/show.
- GET /v1/models//Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 returned 200 in .err, but the analogous GET /v1/models//Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 returned 404 in .log — model path not served/loaded.
- Prompt processing progress logs show large prompts: 32921 tokens (26624 → 32921) and a second request at 242 tokens; each took roughly 1-2 minutes at ~512-2048 tokens per step.
- Prompt Cache reported 0 sequences, 0.00 GB across assistant/user/system categories after each completion.
- Log output was truncated after the access-log 404 list from ports 57383/57391/57392/57393/57394.

## Concepts
- server log diagnostics
- 404 endpoint mismatch
- OpenAI-compatible API
- Ollama API compatibility
- prompt cache
- model loading path
- 本地推理服务日志

## Files
- `/Users/davec/Library/Logs/turboquant-serve.err`
- `/Users/davec/Library/Logs/turboquant-serve.log`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 4 · Confidence: 1_
