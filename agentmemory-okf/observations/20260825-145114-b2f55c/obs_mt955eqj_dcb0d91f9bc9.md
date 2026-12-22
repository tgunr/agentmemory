---
type: CommandRun
title: Tested MLX model server chat completion with Qwen3-8B-tq4
description: Local OpenAI-compatible server at 127.0.0.1:8008
resource: agentmemory://observation/obs_mt955eqj_dcb0d91f9bc9
tags: ["MLX model server", "OpenAI-compatible API", "Qwen3 reasoning model", "chat completions", "Apple Silicon MLX", "commandrun"]
timestamp: 2026-08-25T20:52:23.896176+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A terminal command verified the local MLX model server is running and queried both the models list endpoint and the chat completions endpoint. The Qwen3-8B-tq4 model accepted the math question and began reasoning but was truncated by the max_tokens limit, confirming the OpenAI-compatible API is functional but needs higher token limits for complete answers.

## Facts
- Server at http://127.0.0.1:8008/v1/models lists 6 models including /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Chat completion to qwen3-8b-tq4 with question "What is 7 * 8?" returned finish_reason "length" due to max_tokens=64 limit
- Response included reasoning trace showing model calculating 7*8, with system_fingerprint "0.31.3-0.32.0-macOS-27.0-arm64-arm-64bit-Mach-O-applegpu_g16g"
- Workdir: /Users/davec/MCP_Local/turboquant-mlx-work

## Concepts
- MLX model server
- OpenAI-compatible API
- Qwen3 reasoning model
- chat completions
- Apple Silicon MLX

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx-work`

_Importance: 5 · Confidence: 1_
