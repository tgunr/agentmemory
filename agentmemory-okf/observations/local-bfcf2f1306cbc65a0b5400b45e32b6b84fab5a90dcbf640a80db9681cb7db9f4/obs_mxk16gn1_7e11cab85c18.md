---
type: discovery
title: Viewed local-model-providers skill documentation
description: Hermes skill_view for configuring local OpenAI-compatible inference servers
resource: agentmemory://observation/obs_mxk16gn1_7e11cab85c18
tags: ["local inference providers", "Hermes configuration", "Apple Foundation Models", "OpenAI-compatible API", "discovery"]
timestamp: 2026-12-12T06:25:31.837353+00:00
source: agentmemory
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
importance: 5
confidence: 1
---
# Summary

The agent viewed the local-model-providers skill documentation, which details how to configure local OpenAI-compatible inference servers (Apple Foundation Models, llama.cpp, vLLM) as Hermes custom providers. The skill includes YAML configuration examples for ~/.hermes/config.yaml, fm CLI command reference, and warnings about port conflicts and top-level config overrides hijacking provider routing.

## Facts
- Skill name: local-model-providers, version 1.0.0, author: Hermes Agent, license: MIT
- Platforms: macos, linux; tags: local-inference, providers, configuration, apple-fm, ollama
- Covers Apple Foundation Models (fm CLI, macOS 27+), llama.cpp, vLLM, text-generation-webui as Hermes custom providers
- Hermes configuration belongs under providers: in ~/.hermes/config.yaml; do NOT set model.base_url or model.api_key at top level
- fm serve default endpoint: POST /v1/chat/completions, health: GET /health, models: GET /v1/models
- Pitfall: port 8000 may conflict; use --port 8001; fm serve has no --model flag, model selection via API body
- Tool call: skill_view, duration 167ms, status ok, task_id b0487579-43ae-47db-a903-b9070efda6c1

## Concepts
- local inference providers
- Hermes configuration
- Apple Foundation Models
- OpenAI-compatible API

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
