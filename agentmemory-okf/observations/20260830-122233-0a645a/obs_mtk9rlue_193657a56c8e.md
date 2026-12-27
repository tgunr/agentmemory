---
type: discovery
title: View local-llm-hermes-serving skill documentation
description: skill_view for name: local-llm-hermes-serving
resource: agentmemory://observation/obs_mtk9rlue_193657a56c8e
tags: ["local LLM serving", "Hermes model switching", "context window configuration", "OpenAI-compatible API", "discovery"]
timestamp: 2026-09-02T15:47:05.937220+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

The agent viewed the local-llm-hermes-serving skill (v1.1.0), which documents how to integrate local LLM servers into Hermes and resolve two failure modes where Hermes ignores the local model. The skill explains that local servers often underreport context window, requiring manual context_length override in the turboquant provider config, and includes diagnostic commands and YAML configuration examples.

## Facts
- Skill name: local-llm-hermes-serving, version 1.1.0
- Purpose: wire local LLMs (TurboQuant-MLX, MacMLX, llama.cpp, Ollama) into Hermes and force Hermes to switch to the local model
- Covers two failure modes: context-window rejection (32K floor vs real window) and serve-up-but-cloud-model-still-used
- Root cause: local servers often omit context_length on /v1/models, causing Hermes to fall back to the 32,768 OpenAI default and reject the model
- Fix: declare max_position_embeddings as model.context_length in the turboquant provider block in config.yaml
- Decision rule: if max_position_embeddings ≥ 65000 override context_length; if ≤ 32768 the model genuinely cannot meet Hermes's 64K floor and a different model is needed
- Diagnosis: probe server with curl http://127.0.0.1:8000/v1/models and read model config.json for the true window
- Provider block keys models by the exact ID the server registers, including both absolute weights path and repo id for serve_vlm

## Concepts
- local LLM serving
- Hermes model switching
- context window configuration
- OpenAI-compatible API

_Importance: 3 · Confidence: 1_
