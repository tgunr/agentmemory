---
type: discovery
title: Viewed local-model-providers skill documentation
description: Skill: autonomous-ai-agents/local-model-providers
resource: agentmemory://observation/obs_mt92pz7p_ab5c26efdea5
tags: ["local-inference", "Hermes providers", "Apple Foundation Models", "~/.hermes/config.yaml", "discovery"]
timestamp: 2026-08-25T19:44:24.704212+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 5
confidence: 1
---
# Summary

The user viewed the local-model-providers skill, which documents how to run local OpenAI-compatible inference servers as Hermes providers. It emphasizes that provider configuration must live under the providers: key in ~/.hermes/config.yaml rather than as top-level model overrides, and includes Apple FM specifics such as fm serve port selection and the absence of a --model flag.

## Facts
- Skill name: local-model-providers, version 1.0.0, author Hermes Agent, license MIT, platforms macos/linux
- Covers configuring local OpenAI-compatible inference servers (Apple FM, llama.cpp, vLLM, text-generation-webui) as Hermes custom providers
- Hermes provider config belongs in ~/.hermes/config.yaml under providers: section, with api:, api_key:, default_model:, discover_models:, name:, models: fields
- Apple Foundation Models quick start: fm serve --port 8001, endpoint POST /v1/chat/completions, health GET /health, models GET /v1/models
- Do NOT set model.base_url or model.api_key at top level; provider settings in providers: section already define routing
- hermes config set stores lists as strings; edit config.yaml directly or use Python yaml for list values like models
- fm serve has no --model flag; model selection happens at request time via the model field in the API body
- Port 8000 may conflict with vision models or other services; use --port 8001 or another free port

## Concepts
- local-inference
- Hermes providers
- Apple Foundation Models
- ~/.hermes/config.yaml

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
