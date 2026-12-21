---
type: CommandRun
title: Port 8000 listener check and 14B generation test fail with exit 7
description: Diagnostic probe of local chat completions endpoint
resource: agentmemory://observation/obs_mtbdga72_dc3d5305cdb8
tags: ["local LLM server diagnostics", "connection refused (curl exit 7)", "lsof port listener check", "OpenAI-compatible chat completions API", "MLX TurboQuant model serving", "commandrun"]
timestamp: 2026-08-27T10:20:20.507741+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

The diagnostic confirmed no server process is listening on port 8000, so the curl generation test could not connect (exit 7). The MLX inference server for the qwen3-14b-tq4 model needs to be started before generation can be validated.

## Facts
- lsof showed no listening process on TCP port 8000
- curl POST to http://127.0.0.1:8000/v1/chat/completions returned exit code 7 (connection refused)
- Requested model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Request body used messages prompt "say hi in 3 words", max_tokens 12, temperature 0
- Outer terminal command exit code was 0; only the curl subcommand failed

## Concepts
- local LLM server diagnostics
- connection refused (curl exit 7)
- lsof port listener check
- OpenAI-compatible chat completions API
- MLX TurboQuant model serving

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 5 · Confidence: 1_
