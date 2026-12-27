---
type: FileRead
title: Read Hermes personal profile config (lines 1-14)
description: Partial read of /Users/davec/.hermes/profiles/personal/config.yaml, 865 lines total
resource: agentmemory://observation/obs_msaxsbnb_38271614d907
tags: ["model configuration", "provider configuration", "Ollama local API", "Kilo AI gateway", "Hermes profile config", "fileread"]
timestamp: 2026-08-01T22:22:06.061937+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 2
confidence: 1
---
# Summary

A partial read of the personal Hermes profile config exposed the top-level routing settings: the default model goes through the Kilo AI gateway, while a local Ollama provider is also declared for offline/local inference. The remaining ~851 lines were not shown, so any further provider or profile settings are unknown.

## Facts
- File is /Users/davec/.hermes/profiles/personal/config.yaml, 21260 bytes, 865 lines; read only lines 1-14 (truncated, use offset=15 for the rest).
- model.provider is "kilocode" with base_url https://api.kilo.ai/api/gateway and default model "kilo-auto/free"; ollama_num_ctx is 65536.
- A provider named "ollama-launch" is defined with api http://127.0.0.1:11434/v1, default_model qwen2.5-coder:14b, and discover_models: false.
- The ollama-launch models list contains "north-mini-code-1.0:mlx-nvfp4", "mistral:latest", and "llava:latest".

## Concepts
- model configuration
- provider configuration
- Ollama local API
- Kilo AI gateway
- Hermes profile config

## Files
- `/Users/davec/.hermes/profiles/personal/config.yaml`

_Importance: 2 · Confidence: 1_
