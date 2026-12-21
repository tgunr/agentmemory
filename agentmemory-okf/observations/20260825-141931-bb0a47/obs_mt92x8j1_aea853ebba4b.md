---
type: FileRead
title: Viewed local-model-providers skill documentation
description: skill_view read SKILL.md for configuring local OpenAI-compatible inference servers as Hermes providers
resource: agentmemory://observation/obs_mt92x8j1_aea853ebba4b
tags: ["Hermes providers", "local model providers", "Apple Foundation Models", "fm serve", "OpenAI-compatible API", "configuración de proveedores locales", "fileread"]
timestamp: 2026-08-25T19:50:03.369966+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 4
confidence: 1
---
# Summary

Read the local-model-providers skill document from SKILL.md, which documents configuring local OpenAI-compatible inference servers as Hermes custom providers, with emphasis on Apple Foundation Models via fm serve. The document includes Hermes YAML provider configuration, CLI quick start, pitfalls around port conflicts and list serialization in hermes config set, and model picker visibility requirements.

## Facts
- Skill name: local-model-providers, file: SKILL.md, version 1.0.0, author: Hermes Agent, license: MIT
- Platforms: macos, linux; tags: local-inference, providers, configuration, apple-fm, ollama
- Covers Apple Foundation Models (fm CLI on macOS 27+) and general pattern for any local server exposing /v1/chat/completions (llama.cpp, vLLM, text-generation-webui)
- fm serve starts local OpenAI-compatible server; endpoint POST /v1/chat/completions, health GET /health, models endpoint GET /v1/models; streaming default, pass stream: false to disable
- AFM 3 model details: 20B parameter sparse MoE, 1–4B active parameters per prompt; model names: system (Neural Engine), pcc (Private Cloud Compute)
- Hermes config goes under providers: in ~/.hermes/config.yaml with api:, api_key:, default_model:, discover_models:, name:, models: as a proper YAML list
- Critical warning: Do NOT set model.base_url or model.api_key at top level; provider key is the YAML key name (e.g. apple-fm), not custom:apple-fm
- Pitfalls: port 8000 may conflict (use --port 8001); fm serve has no --model flag (model selection at request time); hermes config set stores lists as strings, edit config.yaml directly or via Python yaml; model picker visibility requires name: and models: as proper YAML list
- Commands: hermes config set model.default system; hermes config set model.provider apple-fm

## Concepts
- Hermes providers
- local model providers
- Apple Foundation Models
- fm serve
- OpenAI-compatible API
- configuración de proveedores locales

## Files
- `SKILL.md`

_Importance: 4 · Confidence: 1_
