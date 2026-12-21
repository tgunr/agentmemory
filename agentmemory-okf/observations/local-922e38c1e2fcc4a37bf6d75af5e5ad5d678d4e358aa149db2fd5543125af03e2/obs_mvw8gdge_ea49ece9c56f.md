---
type: CommandRun
title: Probed Ollama num_ctx and compressor context length
description: Diagnostic Python run in /Users/davec/.hermes/hermes-agent checking context clamping for the configured model.
resource: agentmemory://observation/obs_mvw8gdge_ea49ece9c56f
tags: ["Ollama num_ctx", "context compressor", "Hermes CLI config", "Python diagnostic probe", "commandrun"]
timestamp: 2026-10-31T10:03:01.020110+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 4
confidence: 1
---
# Summary

A diagnostic probe was run to inspect how Ollama num_ctx is applied and whether the context compressor is clamped for the configured model. The result shows no Ollama num_ctx value was set, while the compressor remained at a 1000000-token context length with a 500000-token compression threshold.

## Facts
- Created and ran /tmp/probe_clamp.py from /Users/davec/.hermes/hermes-agent.
- Set HERMES_HOME to ~/.hermes and added /Users/davec/.hermes/hermes-agent to sys.path before importing Hermes modules.
- Loaded config and printed model config keys: api_key, api_mode, base_url, default, provider.
- Constructed ContextCompressor with model, base_url, api_key, provider, and api_mode from the model config.
- After _configure_ollama_num_ctx, a._ollama_num_ctx was None.
- After _clamp_compressor_to_ollama_num_ctx, compressor.context_length was 1000000 and threshold_tokens was 500000.
- Command exited with code 0; output was limited by tail -8.

## Concepts
- Ollama num_ctx
- context compressor
- Hermes CLI config
- Python diagnostic probe

## Files
- `/tmp/probe_clamp.py`

_Importance: 4 · Confidence: 1_
