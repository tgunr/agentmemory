---
type: Observation
title: Local LLM → Hermes serving skill loaded
description: Skill local-llm-hermes-serving v1.1.0 covers context-window failures and making Hermes switch to a local model
resource: agentmemory://observation/obs_mta8t005_596ae5a9c7e4
tags: ["local LLM serving", "Hermes agent", "context window", "OpenAI-compatible API", "TurboQuant MLX", "model switching", "config.yaml provider block", "gateway restart", "observation"]
timestamp: 2026-08-26T15:22:29.543268+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 3
confidence: 1
---
# Summary

The agent loaded the local-llm-hermes-serving skill to address two related failure modes: Hermes rejecting a local model because its context window appears too small, and a healthy local serve still not being used because Hermes was pointed at the cloud model. The skill provides diagnosis via /v1/models and model config.json, a rule for when to override context_length versus choosing a different model, and a YAML provider fix followed by re-init or a live gateway restart. This matters because it prevents both false context-window rejections and silent fallback to the cloud model.

## Facts
- Skill version 1.1.0 tags: local-llm, turboquant, mlx, hermes, context-length, openai-compatible, serving, model-switch, quick_command.
- Failure mode 1: Hermes aborts agent init with "agent_init_failed … context window of 32,768 tokens, below the minimum 64,000 required" when the server underreports context_length.
- Failure mode 2: local serve is healthy on :8000/:8083 but Hermes still uses the cloud model because the model: selector was not pointed at the local provider or the edit landed in the wrong config file for an always-on gateway.
- Root cause: many local servers do not advertise context_length on /v1/models, so the client falls back to the OpenAI default 32,768; declare the true native window in client config rather than shrinking the floor.
- Diagnose with curl -s http://127.0.0.1:8000/v1/models, then read the model's config.json text_config.max_position_embeddings; for Qwen3.8-27B this is 262144, and that authoritative value should be trusted over server omission.
- Decision rule: if max_position_embeddings is at least 65000, set context_length to that value; if it is at most 32768 the model genuinely cannot meet Hermes's 64K floor, so do not fake a larger value and instead use a different model such as a Qwen3-14B TurboQuant build with 128K+; Qwen2.5-Coder-14B caps at 32768.
- Fix uses providers.turboquant with api http://127.0.0.1:8000/v1, discover_models false, and a model id key from /v1/models with context_length 262144; serve_vlm registers under both the absolute weights path and the repo id, so register both, then re-init, and a live gateway restart needs no /reset.

## Concepts
- local LLM serving
- Hermes agent
- context window
- OpenAI-compatible API
- TurboQuant MLX
- model switching
- config.yaml provider block
- gateway restart
- /v1/models
- max_position_embeddings
- re-init

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 3 · Confidence: 1_
