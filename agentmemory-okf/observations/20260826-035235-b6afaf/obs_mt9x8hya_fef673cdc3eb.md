---
type: file_edit
title: Added 8B model to turboquant provider across three Hermes profiles
description: Updated default, develop, and ollama config.yaml files
resource: agentmemory://observation/obs_mt9x8hya_fef673cdc3eb
tags: ["turboquant provider configuration", "Hermes profile management", "YAML config editing", "file_edit"]
timestamp: 2026-08-26T09:58:37.278963+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A Python script updated the turboquant provider configuration in all three Hermes profiles (default, develop, ollama) to include the newly added Qwen3 8B quantized model. The 8B model was absent from all profiles and was appended alongside the existing 14B and 27B entries, with model discovery disabled so the explicit list is used.

## Facts
- Modified /Users/davec/.hermes/profiles/default/config.yaml, develop/config.yaml, and ollama/config.yaml
- Added model path /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 with context_length 131072 to turboquant provider in all three profiles
- Set discover_models to False in each profile so models are listed explicitly
- default profile now lists 14B, 27B, and 8B models; develop lists 27B and 8B only; ollama lists 14B, 27B, and 8B

## Concepts
- turboquant provider configuration
- Hermes profile management
- YAML config editing

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 5 · Confidence: 1_
