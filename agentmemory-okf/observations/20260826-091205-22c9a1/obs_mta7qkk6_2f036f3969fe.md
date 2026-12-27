---
type: file_write
title: Rewrote local-llm-hermes-serving skill v1.1.0
description: Full rewrite of the skill covering local LLM serving plus switching Hermes to it
resource: agentmemory://observation/obs_mta7qkk6_2f036f3969fe
tags: ["Hermes agent configuration", "context_length override", "TurboQuant-MLX local inference", "OpenAI-compatible /v1/models probing", "model selector and provider block routing", "global vs profile config precedence", "file_write"]
timestamp: 2026-08-26T14:52:36.622110+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 7
confidence: 1
---
# Summary

The agent rewrote the local-llm-hermes-serving skill to document wiring TurboQuant-MLX, MacMLX, llama.cpp, and Ollama into Hermes while also ensuring Hermes actually switches to the local model. The content covers diagnosing a 32,768-token context rejection by reading the model's config.json, deciding whether to override context_length honestly, and fixing the gateway's model selector in the global config. This matters because starting the local serve alone is not enough; the model selector must point at the local provider or Hermes keeps using the cloud model.

## Facts
- Skill 'local-llm-hermes-serving' updated via full rewrite at /Users/davec/.hermes/skills/mlops/local-llm-hermes-serving
- Skill version bumped to 1.1.0 with tags local-llm, turboquant, mlx, hermes, context-length, openai-compatible, serving, model-switch, quick_command
- Skill documents two distinct failure modes: context-window rejection and healthy local serve while Hermes still uses the cloud model
- Context-window error reported as agent_init_failed with 32,768 default vs Hermes minimum 64,000
- Root cause: local servers often omit context_length on /v1/models, so clients fall back to 32,768 even when the true window is much larger
- Authoritative window comes from model config.json, typically max_position_embeddings, nested under text_config for hybrid/VLM models (example Qwen3.8-27B gives 262144)
- Decision rule: max_position_embeddings of 65000 or more means override context_length to that value; 32768 or less means the model genuinely cannot meet the 64K floor so use a different model rather than lying about the limit
- Fix places a turboquant provider block in Hermes config with api matching the live serve port and discover_models false, keyed by the exact model id from /v1/models; serve_vlm registers under both the absolute weights path and the repo id so either request id works
- Always-on gateway launched as ai.hermes.gateway without a --profile flag resolves model and provider from the global ~/.hermes/config.yaml model block, not from ~/.hermes/profiles/name config
- Post-edit system prompt preview warns that the trigger description must stay self-contained within the first 57 characters

## Concepts
- Hermes agent configuration
- context_length override
- TurboQuant-MLX local inference
- OpenAI-compatible /v1/models probing
- model selector and provider block routing
- global vs profile config precedence

## Files
- `/Users/davec/.hermes/skills/mlops/local-llm-hermes-serving`

_Importance: 7 · Confidence: 1_
