---
type: CommandRun
title: Inspect Hermes profile model configurations
description: Compared model settings and structure across default, ollama, and worker profiles
resource: agentmemory://observation/obs_muqnk32i_1b2a7323cb58
tags: ["Hermes configuration profiles", "model configuration", "TurboQuant provider", "Ollama context length", "secret redaction", "commandrun"]
timestamp: 2026-10-02T07:39:29.032047+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

The command inspected model configuration blocks in the Hermes default and ollama profiles and the tail of the worker profile. It confirmed that default and ollama both point to the same local TurboQuant model endpoint and 131072-token context, while worker includes a different provider configuration and a 20-line file. This supports comparing profile-specific model setup before making changes.

## Facts
- default profile model block starts at line 330: default /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, provider turboquant, base_url http://127.0.0.1:8000/v1, context_length 131072.
- default profile documents that secret redaction is ON by default for API-key-like strings, tokens, and passwords in tool output, logs, and chat.
- ollama profile model block starts at line 1: base_url http://localhost:8000/v1, default /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, ollama_num_ctx 131072, provider turboquant.
- ollama profile defines an apple-fm provider with API http://localhost:8001/v1.
- worker profile ends with context_length 1000000, kilo-auto/free context_length 256000, name Kilo Code, and _config_version 49.
- worker profile config.yaml contains 20 lines.

## Concepts
- Hermes configuration profiles
- model configuration
- TurboQuant provider
- Ollama context length
- secret redaction

## Files
- `profiles/default/config.yaml`
- `profiles/ollama/config.yaml`
- `profiles/worker/config.yaml`

_Importance: 3 · Confidence: 1_
