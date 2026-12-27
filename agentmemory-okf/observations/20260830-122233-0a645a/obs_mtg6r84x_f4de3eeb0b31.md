---
type: discovery
title: Viewed local-llm-hermes-serving skill (v1.1.0)
description: skill_view tool invocation retrieving skill documentation
resource: agentmemory://observation/obs_mtg6r84x_f4de3eeb0b31
tags: ["local LLM serving", "Hermes model switching", "context length configuration", "OpenAI-compatible API", "TurboQuant MLX", "discovery"]
timestamp: 2026-08-30T19:11:44.621450+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

The skill_view tool retrieved the local-llm-hermes-serving skill documentation, which explains how to wire a local LLM (TurboQuant-MLX, MacMLX, llama.cpp, Ollama) into Hermes and force Hermes to switch from the cloud model to the local provider. It covers context-window rejection where Hermes aborts with a 64K minimum requirement despite the real window being larger, and the case where the local server is healthy but Hermes keeps using the cloud model due to wrong model selector or config file. The resolution is declaring the true context_length and performing a live gateway restart without /reset.

## Facts
- Skill name: local-llm-hermes-serving, version 1.1.0
- Covers two failure modes: context-window rejection (Hermes requires 64,000 minimum tokens; server underreports) and serve-up-but-cloud-model-used (local server healthy on :8000/:8083 but Hermes never switches)
- Fix: declare true max_position_embeddings as context_length in the provider block of config.yaml, keyed by the exact model id registered on /v1/models
- Decision rule: max_position_embeddings ≥ 65000 → override context_length; ≤ 32768 → model genuinely cannot satisfy Hermes floor, use a different model
- Includes live gateway restart procedure requiring no /reset
- Tags: local-llm, turboquant, mlx, hermes, context-length, openai-compatible, serving, model-switch, quick_command

## Concepts
- local LLM serving
- Hermes model switching
- context length configuration
- OpenAI-compatible API
- TurboQuant MLX

## Files
- `config.yaml`

_Importance: 4 · Confidence: 1_
