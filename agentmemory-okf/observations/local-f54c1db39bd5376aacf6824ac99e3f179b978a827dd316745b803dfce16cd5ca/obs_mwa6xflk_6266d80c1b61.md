---
type: FileRead
title: Local Model Providers skill document
description: Skill for configuring local OpenAI-compatible inference servers as Hermes providers
resource: agentmemory://observation/obs_mwa6xflk_6266d80c1b61
tags: ["local-inference", "OpenAI-compatible providers", "Apple Foundation Models", "fm CLI", "Hermes provider configuration", "custom providers", "fileread"]
timestamp: 2026-11-10T04:29:04.175454+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 3
confidence: 1
---
# Summary

Viewed the local-model-providers skill, which documents how to configure local OpenAI-compatible inference servers as Hermes providers. It details Apple Foundation Models setup via the fm CLI (macOS 27+), including server startup, health checks, Hermes YAML provider configuration, activation commands, and common pitfalls. The content was truncated mid-document after the pitfalls section.

## Facts
- Skill covers configuring local OpenAI-compatible inference servers (Apple FM, llama.cpp, vLLM, etc.) as Hermes custom providers
- Apple Foundation Models available on macOS 27+ via pre-installed fm CLI; fm serve starts local OpenAI-compatible Chat Completions server
- fm serve default port varies; recommended --port 8001 to avoid port 8000 conflicts; health check via GET /health, models via /v1/models
- fm CLI commands: respond, chat, serve, available, token-count, quota-usage
- Available models: system (on-device Neural Engine), pcc (Private Cloud Compute, requires entitlement)
- Streaming is default; pass stream:false for non-streaming; tool calling supported; AFM 3 is 20B sparse MoE with 1-4B active params per prompt
- Hermes config goes under providers: in ~/.hermes/config.yaml with api, api_key, default_model, discover_models, name, models fields
- Activate via hermes config set model.default system and hermes config set model.provider apple-fm
- Do NOT set model.base_url or model.api_key at top level; provider key is the YAML key name (e.g. apple-fm), not custom:apple-fm
- Pitfalls: port 8000 conflicts; fm serve has no --model flag; hermes config set stores lists as strings (use Python/yaml to fix)
- Platforms: macos, linux; version 1.0.0; license MIT

## Concepts
- local-inference
- OpenAI-compatible providers
- Apple Foundation Models
- fm CLI
- Hermes provider configuration
- custom providers

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
