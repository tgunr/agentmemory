---
type: CommandRun
title: Inspect turboquant provider block in Ollama config
description: grep output from ~/.hermes/profiles/ollama/config.yaml
resource: agentmemory://observation/obs_mt9xmyzo_b96ab7763024
tags: ["Ollama provider configuration", "TurboQuant local model serving", "context length", "commandrun"]
timestamp: 2026-08-26T10:09:52.543128+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

The command retrieved the turboquant provider section from the Ollama configuration. It confirms the local endpoint, default model, three configured models with their context windows, and that model discovery is disabled.

## Facts
- Provider turboquant uses API endpoint http://127.0.0.1:8000/v1 with api_key not-needed
- Default model is /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Configured model context lengths: qwen3-14b-tq4 131072, Qwen3.8-27B-tq4-g64 262144, qwen3-8b-tq4 131072
- Provider-level context_length is 131072 and discover_models is false
- fallback_providers is empty

## Concepts
- Ollama provider configuration
- TurboQuant local model serving
- context length

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 3 · Confidence: 1_
