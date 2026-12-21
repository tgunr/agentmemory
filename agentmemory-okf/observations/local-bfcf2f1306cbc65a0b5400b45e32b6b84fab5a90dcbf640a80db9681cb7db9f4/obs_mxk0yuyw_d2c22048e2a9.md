---
type: subagent
title: Local Model Providers skill documentation retrieved
description: skill_view for local-model-providers v1.0.0 by Hermes Agent
resource: agentmemory://observation/obs_mxk0yuyw_d2c22048e2a9
tags: ["local-inference", "Hermes providers", "Apple Foundation Models", "fm CLI", "OpenAI-compatible API", "YAML configuration", "subagent"]
timestamp: 2026-12-12T06:19:37.160167+00:00
source: agentmemory
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
importance: 5
confidence: 1
---
# Summary

A skill_view call retrieved the local-model-providers skill documentation, which explains how to configure local OpenAI-compatible inference servers as Hermes custom providers. It details Apple Foundation Models setup via the fm CLI, general provider configuration in ~/.hermes/config.yaml, and common pitfalls like port conflicts and top-level config overrides. This matters for connecting Hermes to local inference backends on macOS and Linux.

## Facts
- Skill name: local-model-providers, version 1.0.0, author Hermes Agent, platforms macos/linux
- Tags: local-inference, providers, configuration, apple-fm, ollama
- Covers Apple Foundation Models (fm serve), llama.cpp, vLLM, text-generation-webui, and any local server exposing /v1/chat/completions
- fm serve runs on macOS 27+, endpoint POST /v1/chat/completions, health GET /health, models: system (AFM 3, 20B sparse MoE) and pcc (Private Cloud Compute)
- Hermes config goes in ~/.hermes/config.yaml under providers: section with api, api_key, default_model, discover_models, name, models fields
- Do NOT set model.base_url or model.api_key at top level; provider settings already define api and api_key
- Port 8000 may conflict; recommended to use --port 8001; fm serve has no --model flag, model selection via API body model field

## Concepts
- local-inference
- Hermes providers
- Apple Foundation Models
- fm CLI
- OpenAI-compatible API
- YAML configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
