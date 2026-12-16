---
type: FileRead
title: Read server_models.cpp implementation
description: Examining model loading and preset cascading logic
resource: agentmemory://observation/obs_msal0wd4_8823bff94343
tags: ["model preset cascading", "configuration precedence", "C++ class implementation", "server_model_meta", "fileread"]
timestamp: 2026-08-01T16:24:51.153404+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The code defines `server_models::load_models()`, which implements a multi-stage precedence hierarchy for model configuration presets. This is critical for understanding how the server resolves model settings from different configuration sources.

## Facts
- Models are loaded from three sources: cached models, local models directory, and custom INI presets.
- Precedence order (lowest to highest): cached models -> local models -> custom INI presets -> CLI base presets.
- The cascading logic uses a `cascade` method and `merge` function to combine presets.
- Loaded presets are converted into `server_model_meta` objects with an initial status of `SERVER_MODEL_STATUS_UNLOADED`.

## Concepts
- model preset cascading
- configuration precedence
- C++ class implementation
- server_model_meta

## Files
- `/Volumes/AI/llama.cpp/tools/server/server-models.cpp`

_Importance: 5 · Confidence: 1_
