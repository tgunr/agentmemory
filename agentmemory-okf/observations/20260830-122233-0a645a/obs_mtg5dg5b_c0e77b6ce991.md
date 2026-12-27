---
type: CommandRun
title: Inspect Hermes config on pve.local
description: SSH command showing model block, llamacpp provider settings, and YAML validation
resource: agentmemory://observation/obs_mtg5dg5b_c0e77b6ce991
tags: ["LLM provider configuration", "llamacpp", "Hermes agent config", "YAML validation", "commandrun"]
timestamp: 2026-08-30T18:33:02.202312+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

An SSH command to pve.local inspected the Hermes agent configuration, revealing a local llamacpp provider at http://127.0.0.1:8080/v1 serving a Qwen2.5-14B GGUF model with 131072 context length, with opencode-free as fallback. The YAML file was confirmed syntactically valid.

## Facts
- Ran via SSH to pve.local inspecting ~/.hermes/config.yaml
- model.provider is llamacpp; default model is /home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- base_url is http://127.0.0.1:8080/v1; context_length is 131072
- fallback_providers: opencode-free with model hy3-free
- llamacpp provider block starts at line 877; discover_models is false
- llamacpp models entry matches the default GGUF model path with context_length 131072
- YAML validated as OK using ruamel.yaml in /home/davec/.hermes/hermes-agent/venv

## Concepts
- LLM provider configuration
- llamacpp
- Hermes agent config
- YAML validation

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
