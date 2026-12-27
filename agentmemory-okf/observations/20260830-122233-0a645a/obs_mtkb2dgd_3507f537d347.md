---
type: discovery
title: Viewed local-llm-hermes-serving skill (v1.1.0)
description: Skill covering wiring a local LLM into Hermes and making Hermes actually switch to it
resource: agentmemory://observation/obs_mtkb2dgd_3507f537d347
tags: ["local LLM serving", "context window rejection", "Hermes model switch", "OpenAI-compatible server", "max_position_embeddings", "providers block config", "turboquant", "discovery"]
timestamp: 2026-09-02T16:23:27.898254+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the local-llm-hermes-serving skill documenting how to wire a local LLM (TurboQuant-MLX, MacMLX, llama.cpp, Ollama) into Hermes and force Hermes to actually switch to it. It covers diagnosing context-window rejection, declaring the true native window in the providers block, and the model-switch case where the gateway reads a different config file. The returned content was truncated before the full switching/re-init instructions.

## Facts
- Skill name local-llm-hermes-serving, version 1.1.0; tags include local-llm, turboquant, mlx, hermes, context-length, openai-compatible, serving, model-switch, quick_command
- Two failure modes: (1) context-window rejection — Hermes aborts init with "context window of 32,768 tokens, below minimum 64,000" because server underreports window; (2) serve up but Hermes never switched — model selector never pointed at local provider or edit landed in wrong config file for the always-on gateway
- Root cause: many local servers omit context_length on /v1/models, so client falls back to OpenAI default 32768 and rejects the model even when real window is larger
- Diagnose by probing curl /v1/models and reading model config.json max_position_embeddings (may nest under text_config, e.g. Qwen3.8-27B → 262144)
- Decision rule: max_position_embeddings ≥ 65000 → override context_length to that value; ≤ 32768 → model genuinely cannot satisfy 64K floor, do not lie, use a different model
- Fix in providers block keyed by exact id server registers on /v1/models, with context_length set; serve_vlm registers under both absolute weights path and repo id, so register both
- Content was truncated mid-sentence in the "Switch t..." section; full skill text not available in this observation

## Concepts
- local LLM serving
- context window rejection
- Hermes model switch
- OpenAI-compatible server
- max_position_embeddings
- providers block config
- turboquant

_Importance: 5 · Confidence: 1_
