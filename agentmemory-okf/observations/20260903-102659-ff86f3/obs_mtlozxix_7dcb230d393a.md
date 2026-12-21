---
type: CommandRun
title: Inspect Hermes model/provider config and plugins
description: Terminal check of ~/.hermes configuration and plugin directories
resource: agentmemory://observation/obs_mtlozxix_7dcb230d393a
tags: ["Hermes configuration", "Kilo Code gateway", "model provider settings", "Ollama local provider", "ComfyUI image generation plugin", "agent memory observer plugin", "commandrun"]
timestamp: 2026-09-03T15:41:14.743197+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 3
confidence: 1
---
# Summary

The terminal command inspected the active Hermes model/provider settings and available plugin directories. It shows a Kilo Code gateway configuration plus an Ollama fallback provider, and confirms an image-generation ComfyUI plugin and an agent-memory observer plugin are present.

## Facts
- Hermes model default is kilo-auto/frontier with provider kilocode and base_url https://api.kilo.ai/api/gateway.
- context_length is 131072, ollama_num_ctx is 65536, and api_key is not-needed in the model config.
- hermes config get provider returned "Config key not set: provider" even though ~/.hermes/config.yaml contains model.provider: kilocode.
- config.yaml defines ollama-launch at http://127.0.0.1:11434/v1 with default_model gemma4:12b-mlx and discover_models false, and kilocode with default_model kilo-auto/efficient and discover_models false.
- Agent settings use provider kilocode and model stepfun/step-3.7-flash:free with timeout 120 and download_timeout 30; toolsets are hermes-cli and web.
- ~/.hermes/plugins/image_gen contains a comfyui subdirectory; agentmemory_observer has plugin.yaml, __init__.py, and agentmemory_observer.py.

## Concepts
- Hermes configuration
- Kilo Code gateway
- model provider settings
- Ollama local provider
- ComfyUI image generation plugin
- agent memory observer plugin

## Files
- `~/.hermes/config.yaml`
- `/Users/davec/.hermes/plugins/agentmemory_observer/plugin.yaml`
- `/Users/davec/.hermes/plugins/agentmemory_observer/__init__.py`
- `/Users/davec/.hermes/plugins/agentmemory_observer.py`

_Importance: 3 · Confidence: 1_
