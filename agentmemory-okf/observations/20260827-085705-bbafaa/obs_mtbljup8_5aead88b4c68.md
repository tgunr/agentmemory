---
type: CommandRun
title: TQ server completion test returns exit 255
description: curl POST to localhost:8000/v1/chat/completions produced no output
resource: agentmemory://observation/obs_mtbljup8_5aead88b4c68
tags: ["LLM inference API", "curl HTTP POST", "TurboQuant MLX server", "server connection refused", "commandrun"]
timestamp: 2026-08-27T14:07:03.977899+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A minimal non-streaming completion request was sent to the TurboQuant MLX inference server on port 8000 to test the qwen3-8b-tq4 model. The command exited with code 255 and returned no completion body beyond the echo header, indicating the server is likely not accepting connections. This blocks further inference testing until the server is confirmed running.

## Facts
- Sent POST to http://localhost:8000/v1/chat/completions with model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Request: user said "Say hi.", max_tokens=10, stream=false, curl -s -m 60
- Terminal exit_code was 255; output contained only the echo header, no completion JSON
- curl -s suppressed error details; server may be unreachable or not running

## Concepts
- LLM inference API
- curl HTTP POST
- TurboQuant MLX server
- server connection refused

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_
