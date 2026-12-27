---
type: FileRead
title: Read turboquant config section in Hermes profile config.yaml
description: Lines 313-326 of /Users/davec/.hermes/profiles/default/config.yaml (372 total lines)
resource: agentmemory://observation/obs_muqo91y7_efdc1d49089e
tags: ["Hermes config", "turboquant MLX model configuration", "YAML profile settings", "fileread"]
timestamp: 2026-10-02T07:58:53.981187+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

Read lines 313-326 of the Hermes default profile config.yaml, revealing the turboquant LLM backend configuration with API endpoint, model paths, and per-model context lengths. The file is 372 lines total and the read was truncated, so more configuration remains below line 326.

## Facts
- File path: /Users/davec/.hermes/profiles/default/config.yaml
- turboquant API endpoint: http://127.0.0.1:8000/v1
- turboquant api_key: not-needed
- Default model: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Configured models include qwen3-14b-tq4 (131072 ctx), Qwen3.8-27B-tq4-g64 (262144 ctx), qwen3-8b-tq4 (131072 ctx)
- Global context_length at line 313: 65536
- Output truncated; continue reading at offset=327

## Concepts
- Hermes config
- turboquant MLX model configuration
- YAML profile settings

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
