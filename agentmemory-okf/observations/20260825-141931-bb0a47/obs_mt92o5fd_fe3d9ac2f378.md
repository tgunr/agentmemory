---
type: FileRead
title: Read Hermes config.yaml model/provider settings (lines 1-7)
description: Inspecting local model routing configuration for the agent
resource: agentmemory://observation/obs_mt92o5fd_fe3d9ac2f378
tags: ["YAML configuration", "local LLM inference server", "turboquant provider", "MLX quantization", "context window (ollama_num_ctx)", "fileread"]
timestamp: 2026-08-25T19:42:59.444507+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 2
confidence: 1
---
# Summary

A config read exposed how the agent routes inference: a turboquant provider pointing at a local quantized Qwen3-14B MLX model on localhost:8080 with no API key. The file is large (1126 lines), so this only captured the model block header; provider definitions and other settings are still unknown.

## Facts
- File is /Users/davec/.hermes/config.yaml, 1126 total lines, 26773 bytes; only lines 1-7 were read (truncated, offset=8 needed for the rest).
- model.default is /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, a locally served quantized Qwen3-14B MLX model.
- model.provider is turboquant with base_url http://127.0.0.1:8080/v1 and api_key set to not-needed (no authentication required on the local endpoint).
- ollama_num_ctx is set to 65536, indicating a large context window for model inference.
- The file begins with a model section and a providers section that starts at line 7, so provider definitions and other settings remain unread.

## Concepts
- YAML configuration
- local LLM inference server
- turboquant provider
- MLX quantization
- context window (ollama_num_ctx)

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
