---
type: FileRead
title: Ollama num_ctx detection and compressor clamping logic
description: Read of agent_init_ollama.py in the hermes-agent codebase
resource: agentmemory://observation/obs_mvw8fsie_4499fffa7010
tags: ["Ollama num_ctx", "context window detection", "compressor calibration", "local LLM endpoint", "VRAM allocation", "fileread"]
timestamp: 2026-10-31T10:02:33.874577+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 7
confidence: 1
---
# Summary

The file implements init-time local-server context handling for Ollama, detecting the served num_ctx window and applying a compressor clamp. This matters because a compaction threshold derived from a probed model window can exceed the actual served context and never fire, causing silent dead zones. The code distinguishes explicit num_ctx overrides from auto-detection and caps detection to model.context_length.

## Facts
- _configure_ollama_num_ctx sets agent._ollama_num_ctx; Ollama defaults num_ctx to 2048 and detection queries the local server's max context via query_ollama_num_ctx when base_url is a local endpoint.
- model.ollama_num_ctx overrides the detected value; when no override exists, model.context_length caps the detected num_ctx to limit VRAM allocation.
- api_key may be a callable (Entra token provider), so detection passes an empty string when api_key is not a plain string.
- _clamp_compressor_to_ollama_num_ctx reduces the context compressor's context_length to the effective num_ctx so the compaction trigger cannot sit above the window the server actually serves.
- The clamp calls agent.context_compressor.update_model with model, context_length, base_url, api_key, and provider; it is noted as the init-order half of a silent-clamp dead zone overlapping issue #60103.

## Concepts
- Ollama num_ctx
- context window detection
- compressor calibration
- local LLM endpoint
- VRAM allocation

## Files
- `/Users/davec/.hermes/hermes-agent/agent/agent_init_ollama.py`

_Importance: 7 · Confidence: 1_
