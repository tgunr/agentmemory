---
type: CommandRun
title: Added Qwen3 8B model to TurboQuant config
description: Modified /Users/davec/.hermes/config.yaml via Python YAML script
resource: agentmemory://observation/obs_mtbcllqv_f57817229f7f
tags: ["YAML config", "model catalog", "turboquant", "LLM model registration", "Hermes config", "commandrun"]
timestamp: 2026-08-27T09:56:29.138478+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 5
confidence: 1
---
# Summary

A Python script loaded the Hermes YAML config, ensured the turboquant provider's models catalog contained the qwen3-8b-tq4 model path (adding it with a 128k context length when missing), then wrote the config back. The 14B model remained the default, and the 8B model was successfully registered.

## Facts
- Provider: turboquant in Hermes config
- Model path added: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 with context_length 131072
- default_model remains: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Full models list: Qwen3.8-27B-tq4-g64, qwen3-14b-tq4, qwen3-8b-tq4
- Script exited with code 0 and saved the file

## Concepts
- YAML config
- model catalog
- turboquant
- LLM model registration
- Hermes config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
