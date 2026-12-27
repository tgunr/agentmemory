---
type: file_write
title: Write script to patch Hermes config with llama.cpp provider
description: Create /tmp/pve-llm/edit_config.py to add a local GGUF model and update the global model selector
resource: agentmemory://observation/obs_mtg5d0vs_cc8003b023f5
tags: ["ruamel.yaml", "YAML config editing", "OpenAI-compatible provider", "llama.cpp", "GGUF model", "Hermes config", "model selector", "file_write"]
timestamp: 2026-08-30T18:32:42.419415+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A Python helper was written to surgically patch the Hermes configuration so the global model points to a local llama.cpp-served GGUF. The script preserves existing config keys and adds only the provider and model selector entries. It was written and verified without lint errors.

## Facts
- Created a Python helper at /tmp/pve-llm/edit_config.py (resolved to /private/tmp/pve-llm/edit_config.py) that edits /home/davec/.hermes/config.yaml.
- The script uses ruamel.yaml with preserve_quotes and custom indentation, loading and dumping the config while preserving all other keys.
- It adds or updates a top-level providers.llamacpp block with api http://127.0.0.1:8080/v1, discover_models False, and model qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf configured with context_length 131072.
- It sets model.default to the GGUF path, model.provider to llamacpp, model.base_url to http://127.0.0.1:8080/v1, and model.context_length to 131072.
- The write reported 1516 bytes, verified true, and lint status ok with no output.

## Concepts
- ruamel.yaml
- YAML config editing
- OpenAI-compatible provider
- llama.cpp
- GGUF model
- Hermes config
- model selector

## Files
- `/private/tmp/pve-llm/edit_config.py`
- `/home/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
