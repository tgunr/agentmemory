---
type: FileRead
title: Read Hermes develop config provider section
description: Lines 78-92 of /Users/davec/.hermes/profiles/develop/config.yaml
resource: agentmemory://observation/obs_mt9u87g0_7233ae7eba67
tags: ["Hermes config", "TurboQuant provider", "local LLM endpoint", "fileread"]
timestamp: 2026-08-26T08:34:24.813367+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 2
confidence: 1
---
# Summary

The read exposed the provider and toolset portion of the Hermes develop configuration. It shows the local TurboQuant model endpoint and a smaller Ollama-style model, with no fallback providers configured.

## Facts
- File has 1034 total lines and this read was truncated at line 92.
- The displayed section includes models llama3.2:3b with context_length 65536.
- A TurboQuant provider is configured at http://127.0.0.1:8000/v1 with default model path /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64.
- The TurboQuant model has context_length 262144.
- fallback_providers is empty and toolsets include hermes-cli and web.

## Concepts
- Hermes config
- TurboQuant provider
- local LLM endpoint

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 2 · Confidence: 1_
