---
type: discovery
title: Loaded local-model-providers skill for Hermes local LLM config
description: Skill documents configuring Apple FM and other local OpenAI-compatible servers as Hermes providers.
resource: agentmemory://observation/obs_muctg56i_7d2bd1bebd06
tags: ["local-model-providers", "Hermes provider configuration", "Apple Foundation Models", "fm serve OpenAI-compatible server", "YAML config pitfalls", "model provider routing", "discovery"]
timestamp: 2026-09-22T15:15:36.377459+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

The agent viewed the local-model-providers skill, which documents how to expose local inference servers to Hermes as OpenAI-compatible providers. The key path is adding a providers.apple-fm block pointing at fm serve on port 8001, while avoiding top-level base_url/api_key overrides. Common pitfalls include port conflicts, per-request model selection, and list values being stored as strings by hermes config set.

## Facts
- Skill name is local-model-providers, version 1.0.0, author Hermes Agent, license MIT, platforms macOS and Linux.
- Skill configures local OpenAI-compatible inference servers as Hermes custom providers, covering Apple Foundation Models fm serve and any server exposing /v1/chat/completions.
- On macOS 27+, fm serve starts a local OpenAI-compatible Chat Completions server backed by Apple Foundation Model AFM 3, a 20B parameter sparse MoE with 1-4B active parameters per prompt.
- fm serve default endpoint is POST /v1/chat/completions; health is GET /health; models are listed at /v1/models; streaming is default and requires stream false in the request body for non-streaming responses.
- fm serve exposes models system (on-device Neural Engine) and pcc (Private Cloud Compute, requires entitlement); tool calling is supported.
- fm CLI includes fm respond for single pipe-friendly responses, fm chat for interactive sessions, fm serve for the local server, fm available to check model readiness, fm token-count, and fm quota-usage.
- Hermes config goes in ~/.hermes/config.yaml under providers.apple-fm with api http://localhost:8001/v1, api_key not-needed, default_model system, discover_models true, name Apple FM, and models list containing system.
- Activate with hermes config set model.default system and hermes config set model.provider apple-fm.
- Do not set top-level model.base_url or model.api_key because providers already define api and api_key; top-level overrides hijack routing. The provider key is the YAML key name such as apple-fm, not custom:apple-fm.
- Pitfalls: port 8000 may conflict with vision models or other services, so use --port 8001 or another free port; fm serve has no --model flag and model selection is per request via the model field; hermes config set stores lists as strings, so setting providers.apple-fm.models to [system] can create a literal string and must be fixed by editing config.yaml directly or using a Python YAML load/dump.

## Concepts
- local-model-providers
- Hermes provider configuration
- Apple Foundation Models
- fm serve OpenAI-compatible server
- YAML config pitfalls
- model provider routing

_Importance: 3 · Confidence: 1_
