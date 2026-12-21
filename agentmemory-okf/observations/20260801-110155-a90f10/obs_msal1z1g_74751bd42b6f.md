---
type: Search
title: llama.cpp server router mode and model presets research
description: Web search on serving custom local GGUF models, models.ini presets, and LLAMA_CACHE
resource: agentmemory://observation/obs_msal1z1g_74751bd42b6f
tags: ["llama.cpp server", "router mode", "GGUF model management", "model presets INI", "LLAMA_CACHE", "本地模型服务", "search"]
timestamp: 2026-08-01T16:25:41.277391+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The agent searched for how llama.cpp's server handles multiple local GGUF models, specifically router mode, custom models.ini presets, and cache-related options. Results from the official server README and a Hugging Face blog post confirm router mode enables dynamic model load/unload and that presets are configured via an INI file with global and per-model sections. No direct confirmation of a LLAMA_CACHE-specific option appeared in the returned snippets.

## Facts
- llama-server supports router mode for dynamically loading, unloading, and switching multiple models without restart
- Local GGUF directory can be served with --models-dir ./my-models
- Model presets use a models.ini-style file with version = 1 and a [*] global section overriding defaults
- Preset keys can be existing HF-style names (e.g. [ggml-org/MY-MODEL-GGUF:Q8_0]) or custom names requiring a model = /abs/path.gguf
- Preset syntax supports string values (chat-template), numeric (n-gpu-layers, c), boolean flags (jinja = true, no- prefix for negation), env vars (LLAMA_ARG_CACHE_RAM = 0), and file paths (model-draft)
- Absolute paths are recommended for file paths in presets; relative paths resolve to server CWD
- Docker deployments use LLAMA_ARG_MODEL, LLAMA_ARG_CTX_SIZE, LLAMA_ARG_N_PARALLEL, LLAMA_ARG_ENDPOINT_METRICS, LLAMA_ARG_PORT env vars
- Other CLI examples: llama-server -m model.gguf -c 2048; llama-server -ctx 8192 -n 1024 -np 2; --ui-config JSON for Web UI preferences
- Source URL https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md documents these options

## Concepts
- llama.cpp server
- router mode
- GGUF model management
- model presets INI
- LLAMA_CACHE
- 本地模型服务

## Files
- `tools/server/README.md`

_Importance: 5 · Confidence: 1_
