---
type: discovery
title: View local-model-providers skill documentation
description: skill_view for configuring local OpenAI-compatible inference servers as Hermes providers
resource: agentmemory://observation/obs_mudzekdu_c3b99699547f
tags: ["local inference providers", "Hermes custom providers", "Apple Foundation Models", "fm serve", "OpenAI-compatible API", "YAML configuration", "discovery"]
timestamp: 2026-09-23T10:50:06.636174+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the local-model-providers skill document, which documents how to configure local OpenAI-compatible inference servers (Apple FM, llama.cpp, vLLM) as Hermes custom providers. It includes fm CLI commands, Hermes YAML configuration examples, pitfalls around port conflicts and list serialization, and warnings against top-level config overrides that hijack provider routing.

## Facts
- Skill name: local-model-providers, version 1.0.0, author: Hermes Agent, license: MIT, platforms: [macos, linux]
- Tags: local-inference, providers, configuration, apple-fm, ollama
- Covers Apple Foundation Models (fm serve), llama.cpp, vLLM, text-generation-webui as Hermes custom providers
- fm serve exposes POST /v1/chat/completions, GET /health, GET /v1/models; models include system (Neural Engine) and pcc (Private Cloud Compute)
- AFM 3 is a 20B parameter sparse MoE with 1-4B active parameters per prompt
- Hermes config goes under providers: in ~/.hermes/config.yaml; do NOT set top-level model.base_url or model.api_key
- Provider key is the YAML key name (e.g., apple-fm), not custom:apple-fm
- hermes config set stores lists as strings; edit config.yaml directly or use Python yaml module for list values
- Port 8000 may conflict; use --port 8001 or another free port for fm serve

## Concepts
- local inference providers
- Hermes custom providers
- Apple Foundation Models
- fm serve
- OpenAI-compatible API
- YAML configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
