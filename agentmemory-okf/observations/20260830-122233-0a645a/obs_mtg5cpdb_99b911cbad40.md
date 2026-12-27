---
type: task
title: Local Qwen2.5-14B LLM setup via llama-server on pve
description: Self-hosted inference stack being wired into the Hermes agent: 4 of 7 todos complete, config edit in progress
resource: agentmemory://observation/obs_mtg5cpdb_99b911cbad40
tags: ["llama.cpp", "llama-server", "llama-cpp-python", "GGUF quantization q4_k_m", "OpenAI-compatible API", "Hermes config.yaml", "systemd --user", "AVX2", "task"]
timestamp: 2026-08-30T18:32:27.497229+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 6
confidence: 1
---
# Summary

The agent has finished building and validating a local inference stack on pve: llama.cpp tooling, a llama-server binary, and a quantized Qwen2.5-14B model, all served OpenAI-compatibly on port 8080. Next steps are editing the Hermes config.yaml to register the local provider, restarting the systemd --user hermes-dashboard gateway, and running an end-to-end prompt test.

## Facts
- llama-cpp-python 0.3.9 was built from the PyPI sdist and is GLIBC-2.36 compatible
- llama-server binary was built from source on pve using cmake with CPU AVX2 target
- Qwen2.5-14B-Instruct q4_k_m GGUF downloaded as 3 shards located in ~/models
- llama-server runs on pve in OpenAI-compatible mode on port 8080 and was verified responding
- Todo 5 (in progress): add a local provider entry to pve's Hermes config.yaml and set the model selector
- Todo 6 (pending): restart the hermes-dashboard gateway under systemd --user and confirm it switches to the local model
- Todo 7 (pending): end-to-end test by sending a prompt through Hermes using the local model
- Todo summary: 7 total, 4 completed, 1 in progress, 2 pending

## Concepts
- llama.cpp
- llama-server
- llama-cpp-python
- GGUF quantization q4_k_m
- OpenAI-compatible API
- Hermes config.yaml
- systemd --user
- AVX2
- Qwen2.5-14B-Instruct

## Files
- `~/models`

_Importance: 6 · Confidence: 1_
