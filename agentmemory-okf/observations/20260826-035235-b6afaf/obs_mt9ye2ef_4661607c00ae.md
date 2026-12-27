---
type: CommandRun
title: Interrupted local Qwen3-8B chat completion test
description: curl request to localhost MLX model server interrupted with SIGINT
resource: agentmemory://observation/obs_mt9ye2ef_4661607c00ae
tags: ["LLM inference API", "MLX model server", "OpenAI-compatible chat completions", "commandrun"]
timestamp: 2026-08-26T10:30:56.676690+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

The user attempted to test a locally running Qwen3-8B MLX model via an OpenAI-compatible chat completions endpoint, but the terminal command was interrupted before completion. The Python parsing step never executed, so no model response or usage data was captured.

## Facts
- Command sent chat completion request to http://127.0.0.1:8000/v1/chat/completions
- Model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Request: max_tokens=200, temperature=0.0, user message "Say hello in one sentence."
- Output intended for /tmp/tq08-full.json with Python parsing of finish_reason, content, reasoning length, and usage
- Command interrupted with exit_code 130 (SIGINT), no response captured

## Concepts
- LLM inference API
- MLX model server
- OpenAI-compatible chat completions

## Files
- `/tmp/tq08-full.json`

_Importance: 2 · Confidence: 1_
