---
type: CommandRun
title: Inspect Hermes configuration
description: Reading model configuration from config.yaml
resource: agentmemory://observation/obs_mtamal1w_152e6c3319e4
tags: ["YAML configuration", "local LLM serving", "context window", "commandrun"]
timestamp: 2026-08-26T21:40:05.009249+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 4
confidence: 1
---
# Summary

The user executed a Python snippet to parse the Hermes YAML configuration. This revealed the local model path, provider settings, and API endpoints used for the current environment.

## Facts
- Default model: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Provider: turboquant
- Base URL: http://127.0.0.1:8000/v1
- Context length: 131072 (ollama_num_ctx: 65536)

## Concepts
- YAML configuration
- local LLM serving
- context window

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
