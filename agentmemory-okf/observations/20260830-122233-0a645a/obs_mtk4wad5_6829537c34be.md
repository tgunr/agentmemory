---
type: CommandRun
title: Inspected Hermes config on pve.local via SSH
description: Ran remote command to view ~/.hermes/config.yaml and grep for llamacpp/base_url entries
resource: agentmemory://observation/obs_mtk4wad5_6829537c34be
tags: ["Hermes config", "llamacpp provider", "llama.cpp", "LLM provider configuration", "commandrun"]
timestamp: 2026-09-02T13:30:46.263099+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command was executed on pve.local to inspect the Hermes configuration file and locate llamacpp-related settings. The output confirms the system uses a custom llamacpp provider backed by a local llama.cpp server at 127.0.0.1:8080/v1, serving a Qwen2.5-14B GGUF model with a 131072 context window. Several base_url values are defined across the config, including a remote endpoint at 10.1.2.7:11434/v1.

## Facts
- Config file exists at /home/davec/.hermes/config.yaml, owned by davec, 23393 bytes, mode -rw-------
- model.provider is custom:llamacpp; default model is /home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf with context_length 131072
- providers.llamacpp.api is http://127.0.0.1:8080/v1; discover_models is false
- fallback_providers includes opencode-free with model hy3-free
- agent.max_turns is 150; agent.verify_on_stop is false; agent.reasoning_effort is medium
- Multiple base_url entries exist; line 771 has base_url http://10.1.2.7:11434/v1

## Concepts
- Hermes config
- llamacpp provider
- llama.cpp
- LLM provider configuration

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
