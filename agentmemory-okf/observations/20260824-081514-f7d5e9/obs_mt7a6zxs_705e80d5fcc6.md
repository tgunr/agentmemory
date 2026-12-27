---
type: discovery
title: local-llm-hermes-serving skill: diagnosing Hermes rejecting local LLM for low context window
description: Skill documents root-cause (server underreporting context_length) and fix (declare true native window in config.yaml)
resource: agentmemory://observation/obs_mt7a6zxs_705e80d5fcc6
tags: ["context window underreporting", "local LLM serving", "Hermes config", "TurboQuant-MLX", "max_position_embeddings", "discovery"]
timestamp: 2026-08-24T13:38:03.755822+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 6
confidence: 1
---
# Summary

The skill explains that Hermes rejects a local LLM when the server underreports its context window, causing fallback to the 32768 OpenAI default. The correct fix is to declare the model's true native window (from config.json max_position_embeddings) in the client config, never to inflate a genuinely small window, and to /reset the session afterward.

## Facts
- Skill: local-llm-hermes-serving v1.0.0, tags: local-llm, turboquant, mlx, hermes, context-length, openai-compatible, serving
- Root cause: many local servers omit context_length on /v1/models; clients enforcing a 64K floor fall back to OpenAI default 32768 and reject the model even when real window is larger
- Diagnose by probing /v1/models for context_length and reading model config.json max_position_embeddings (may nest under text_config, e.g. Qwen3.8-27B → 262144)
- Decision rule: max_position_embeddings ≥65000 → override context_length to that value; ≤32768 → model genuinely cannot satisfy 64K floor, do not lie, use a different model
- Hermes fix: declare true window in turboquant provider block of profile config.yaml, keyed by exact server-registered id; serve_vlm registers both absolute weights path and repo id, so register both
- Edit config.yaml via YAML-aware tool or hermes config set (not file tools); hermes config set mangles dict keys containing /
- A running Hermes session caches the bad 32768 until /reset (new session)

## Concepts
- context window underreporting
- local LLM serving
- Hermes config
- TurboQuant-MLX
- max_position_embeddings

## Files
- `config.yaml`

_Importance: 6 · Confidence: 1_
