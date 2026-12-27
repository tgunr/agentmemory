---
type: Observation
title: Local LLM → Hermes serving skill view
description: skill_view for local-llm-hermes-serving v1.1.0
resource: agentmemory://observation/obs_mtk688c1_3f81e3e101cd
tags: ["local LLM serving", "Hermes model switching", "context window", "OpenAI-compatible API", "turboquant", "MLX", "observation"]
timestamp: 2026-09-02T14:08:03.099690+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The skill_view returned documentation for wiring local LLMs (TurboQuant-MLX, MacMLX, llama.cpp, Ollama) into Hermes and forcing Hermes to switch to them. It covers both context-window rejection below Hermes's 64K minimum and the case where the local serve is healthy but Hermes never switches from the cloud model. The prescribed fix is declaring the true native context length from max_position_embeddings and setting the model block in the gateway's actual config file, followed by re-init or live restart.

## Facts
- Skill name: local-llm-hermes-serving, version 1.1.0, tags include local-llm, turboquant, mlx, hermes, context-length, openai-compatible, serving, model-switch, quick_command
- Two failure modes addressed: context-window rejection (Hermes requires 64,000 minimum, server underreports) and serve-up-but-not-switched (local serve healthy on :8000/:8083 but Hermes stays on cloud model)
- Context window fix: declare true max_position_embeddings in model.context_length in config.yaml, keyed by the exact model id registered on /v1/models
- Decision rule: max_position_embeddings ≥ 65000 → override context_length; ≤ 32768 → model genuinely cannot meet Hermes floor, use a different model
- Provider block example: turboquant provider with api http://127.0.0.1:8000/v1, discover_models: false, and model path with context_length: 262144
- Serve_vlm registers under both absolute weights path and repo id; register both so either request id passes
- Always-on gateway requires editing the config file the gateway actually reads plus a live gateway restart (no /reset needed)

## Concepts
- local LLM serving
- Hermes model switching
- context window
- OpenAI-compatible API
- turboquant
- MLX

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 5 · Confidence: 1_
