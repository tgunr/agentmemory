---
type: Observation
title: Viewed local-model-providers skill documentation
description: skill_view retrieved configuration guide for local OpenAI-compatible inference servers
resource: agentmemory://observation/obs_msam232w_d2132144fa1b
tags: ["local LLM provider configuration", "OpenAI-compatible API", "parameter incompatibility handling", "custom provider", "observation"]
timestamp: 2026-08-01T16:53:46.125879+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

Viewed the local-model-providers skill documentation which describes how to configure local OpenAI-compatible inference servers (Ollama, vLLM, llama.cpp, Apple FM) with Hermes. The documentation covers custom provider setup in ~/.hermes/config.yaml, server startup commands, and solutions for common parameter incompatibilities like unsupported reasoning parameters and developer role messages.

## Facts
- Skill name: local-model-providers, version 1.0.0
- Tags: local, ollama, vllm, llama.cpp, apple-fm, openai-compatible, custom-provider
- Configures providers in ~/.hermes/config.yaml with api, api_key, default_model, discover_models fields
- Supports Ollama (port 11434), vLLM (port 8000), llama.cpp server (port 8080), Apple Foundation Models (port 8001)
- Documents parameter incompatibilities: reasoning_effort rejection, developer role messages, context window parameters
- References agent/prompt_builder.py DEVELOPER_ROLE_MODELS for GPT-5/Codex model role swapping
- References references/apple-fm-incompatibilities.md for Apple FM transport fixes

## Concepts
- local LLM provider configuration
- OpenAI-compatible API
- parameter incompatibility handling
- custom provider

## Files
- `~/.hermes/config.yaml`
- `agent/prompt_builder.py`
- `references/apple-fm-incompatibilities.md`

_Importance: 5 · Confidence: 1_
