---
type: Observation
title: Local LLM to Hermes context window fix skill
description: Skill view for resolving Hermes rejecting a local LLM due to an underreported context window.
resource: agentmemory://observation/obs_mta6mvuo_25adf8b51b51
tags: ["local LLM serving", "Hermes agent context window", "TurboQuant-MLX", "OpenAI-compatible API", "max_position_embeddings", "YAML provider configuration", "observation"]
timestamp: 2026-08-26T14:21:45.022306+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

The skill clarifies how to distinguish a genuinely small local model from a server that simply underreports its context window before changing Hermes configuration. The correct response is to declare the model's true max_position_embeddings when it meets the 64K floor, but to choose a larger model when the real window is too small. This matters because blindly raising context_length can cause runtime failures, while leaving it at the default can reject capable models.

## Facts
- Skill local-llm-hermes-serving version 1.0.0 addresses Hermes rejecting a local LLM when the server reports a context window below Hermes minimum; tags include local-llm, turboquant, mlx, hermes, context-length, openai-compatible, and serving.
- Root cause: many local servers do not advertise context_length on /v1/models, so a client enforcing a floor falls back to the OpenAI default 32,768 and rejects the model with agent_init_failed even when the true window is larger.
- Diagnose before editing: probe http://127.0.0.1:8083/v1/models for model ids and any context_length, then read the model config file's max_position_embeddings, including nested text_config.max_position_embeddings for hybrid/VLM models; the example Qwen3.8-27B reports 262144.
- Decision rule: if max_position_embeddings is at least 65000, override context_length to the true value because the server underreported; if it is 32768 or less, the model genuinely cannot meet Hermes's 64K floor, so do not set a higher context_length and use a different model such as a Qwen3-14B TurboQuant build with 128K+ context.
- Qwen2.5-Coder-14B caps at 32768, so turboquant style switches on it always fail; use a model with a larger real window for that profile.
- Fix: in the profile config.yaml turboquant provider set api to http://127.0.0.1:8083/v1 and discover_models false, then register the exact server model id(s) with context_length 262144; serve_vlm registers both the absolute weights path and the repo id, so register both such as /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 and Qwen/Qwen3.8-27B.
- After editing, run /reset or start a new Hermes session because a running session caches the bad 32768 value.
- Edit caveats: use a YAML-aware tool such as ruamel or a terminal one-liner or hermes config set, not file tools because config is security-sensitive; hermes config set mangles dict keys containing slash, so use the literal path-id key or a terminal ruamel edit.
- Related skill turboquant-mlx-run covers install, convert, and serve TurboQuant-MLX; the observed skill output was truncated after the related-skills section.

## Concepts
- local LLM serving
- Hermes agent context window
- TurboQuant-MLX
- OpenAI-compatible API
- max_position_embeddings
- YAML provider configuration

_Importance: 4 · Confidence: 1_
