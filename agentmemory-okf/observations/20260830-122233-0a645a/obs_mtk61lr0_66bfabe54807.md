---
type: discovery
title: Viewed local-llm-hermes-serving skill document
description: skill_view returned skill v1.1.0 content about wiring local LLMs into Hermes
resource: agentmemory://observation/obs_mtk61lr0_66bfabe54807
tags: ["local LLM serving", "Hermes model switching", "context-length override", "OpenAI-compatible API", "TurboQuant-MLX", "gateway re-init without /reset", "discovery"]
timestamp: 2026-09-02T14:02:53.910844+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

The agent viewed the local-llm-hermes-serving skill, which documents how to wire TurboQuant-MLX, MacMLX, llama.cpp, or Ollama into Hermes and force an actual model switch. It distinguishes context-window rejection from the "serve is up but Hermes still uses cloud model" bug, and prescribes declaring the true context_length in the provider block plus re-init. This is reference material for resolving local-LLM integration issues.

## Facts
- Skill name: local-llm-hermes-serving, version 1.1.0
- Tags: local-llm, turboquant, mlx, hermes, context-length, openai-compatible, serving, model-switch, quick_command
- Covers two failure modes: context-window rejection (Hermes requires min 64,000 tokens; server underreports) and serve-up-but-no-switch (model: block not set in config the gateway reads)
- Fix for context window: declare true max_position_embeddings as model.context_length in the provider block keyed by exact server model id; do not lie if real value is ≤ 32768
- Example: Qwen3.8-27B reports 262144 via text_config.max_position_embeddings; Qwen/Qwen2.5-Coder-14B caps at 32768 and fails honestly
- Gateway case requires editing the config file the gateway actually reads plus a live re-init/restart with no /reset needed
- Diagnosis uses curl http://127.0.0.1:8000/v1/models and reading model_dir/config.json

## Concepts
- local LLM serving
- Hermes model switching
- context-length override
- OpenAI-compatible API
- TurboQuant-MLX
- gateway re-init without /reset

## Files
- `local-llm-hermes-serving`

_Importance: 4 · Confidence: 1_
