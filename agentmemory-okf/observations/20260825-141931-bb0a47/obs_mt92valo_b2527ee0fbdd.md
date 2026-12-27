---
type: discovery
title: Local Model Providers skill viewed
description: skill_view for local-model-providers
resource: agentmemory://observation/obs_mt92valo_b2527ee0fbdd
tags: ["local model providers", "Hermes provider configuration", "Apple Foundation Models", "fm serve", "OpenAI-compatible API", "discovery"]
timestamp: 2026-08-25T19:48:32.745342+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 5
confidence: 1
---
# Summary

The agent viewed the local-model-providers skill documentation, which explains how to connect Hermes to local OpenAI-compatible inference servers such as Apple Foundation Models (fm serve), llama.cpp, and vLLM. The skill details configuring providers under ~/.hermes/config.yaml with an apple-fm example, warns against top-level model.base_url/model.api_key overrides, and notes that hermes config set stores lists as strings requiring direct YAML editing for proper list values.

## Facts
- Skill name: local-model-providers, version 1.0.0, author Hermes Agent, license MIT
- Description: Configure local OpenAI-compatible inference servers (Apple FM, llama.cpp, vLLM, etc.) as Hermes providers
- Tags: local-inference, providers, configuration, apple-fm, ollama
- Platforms: macos, linux
- Config path: ~/.hermes/config.yaml under providers: section
- Apple FM example provider: apple-fm with api http://localhost:8001/v1, api_key not-needed, default_model system, discover_models true
- Apple Foundation Models: fm serve starts OpenAI-compatible server, endpoint POST /v1/chat/completions, health GET /health, models GET /v1/models, model system (AFM 3)
- Pitfall: Do NOT set top-level model.base_url or model.api_key; providers: section already defines api: and api_key:
- Pitfall: hermes config set stores lists as strings; edit config.yaml directly or use Python yaml for list values
- fm CLI commands: fm respond, fm chat, fm serve, fm available, fm token-count, fm quota-usage

## Concepts
- local model providers
- Hermes provider configuration
- Apple Foundation Models
- fm serve
- OpenAI-compatible API

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
