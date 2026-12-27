---
type: file_edit
title: Rewrote providers block in Hermes config.yaml to use local llamacpp endpoint
description: SSH to pve.local; config at /home/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mtkc75e0_c0f939bf59e0
tags: ["Hermes config", "llama.cpp provider", "YAML edit", "file_edit"]
timestamp: 2026-09-02T16:55:10.340714+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 6
confidence: 1
---
# Summary

The providers section of /home/davec/.hermes/config.yaml was rewritten via a Python script over SSH to point Hermes at a local llama.cpp server on port 9091 with the qwen2.5-7b-instruct-q4_k_m GGUF model. The resulting file parses as valid YAML and no title_generation block exists.

## Facts
- providers block replaced with single llamacpp provider
- api: http://127.0.0.1:9091/v1
- discover_models: false
- default_model: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- models list contains the same qwen2.5-7b-instruct gguf path
- YAML validation passed (yaml.safe_load)
- No title_generation block present in config

## Concepts
- Hermes config
- llama.cpp provider
- YAML edit

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
