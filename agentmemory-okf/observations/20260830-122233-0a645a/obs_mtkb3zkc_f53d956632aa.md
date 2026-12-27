---
type: file_edit
title: Patch skill local-llm-hermes-serving to v1.2.0
description: Adds model-switch case and title-generation fix to local LLM serving skill
resource: agentmemory://observation/obs_mtkb3zkc_f53d956632aa
tags: ["local LLM serving", "context window override", "Hermes config", "OpenAI-compatible endpoint", "model switching", "TurboQuant MLX", "file_edit"]
timestamp: 2026-09-02T16:24:43.193270+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 6
confidence: 1
---
# Summary

Patched the local-llm-hermes-serving skill to version 1.2.0, expanding it to cover not only context-window rejection but also the case where the local serve is healthy yet Hermes never switched to it, plus a title-generation failure mode. The skill documents diagnosis via /v1/models and config.json, a decision rule against inflating real context limits, and the live gateway re-init procedure.

## Facts
- Skill name: local-llm-hermes-serving, version 1.2.0
- Covers two failure modes: context-window rejection and serve-up-but-Hermes-still-uses-cloud-model
- Context-window rejection: local servers often omit context_length on /v1/models, Hermes falls back to OpenAI default 32768 which is below its 64K minimum
- Authoritative window comes from model config.json max_position_embeddings, possibly nested under text_config (e.g. Qwen3.8-27B → 262144)
- Decision rule: if max_position_embeddings ≥ 65000, override context_length to that value; if ≤ 32768, do not lie about the limit, use a different model
- Hermes provider block must key models by exact id from /v1/models, with context_length declared; serve_vlm registers under both absolute path and repo id
- Ports referenced: 8000 and 8083
- Title generation failures fixed by setting title_generation.provider, model, and base_url in global config
- Live gateway restart can switch model with no /reset required

## Concepts
- local LLM serving
- context window override
- Hermes config
- OpenAI-compatible endpoint
- model switching
- TurboQuant MLX

## Files
- `local-llm-hermes-serving (skill)`

_Importance: 6 · Confidence: 1_
