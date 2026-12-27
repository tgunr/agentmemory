---
type: CommandRun
title: Patched hermes config.yaml to use local llama.cpp provider
description: SSH to pve.local, edited ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mtkato9m_2d3fdd7f6253
tags: ["LLM provider configuration", "llama.cpp", "configuration patching with sed", "YAML configuration", "commandrun"]
timestamp: 2026-09-02T16:16:42.007789+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A remote terminal command SSHed into pve.local, created a timestamped backup of ~/.hermes/config.yaml, then used sed to switch the title_generation section to a local llama.cpp server running a quantized Qwen2.5-7B-Instruct GGUF model. The patch was confirmed by displaying the updated YAML block.

## Facts
- Backed up config.yaml with timestamp before editing
- Changed title_generation provider from auto to custom:llamacpp
- Set model to /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- Set base_url to http://127.0.0.1:9091/v1
- Set api_key to not-needed
- Verified changes by printing lines 203-209; exit code 0

## Concepts
- LLM provider configuration
- llama.cpp
- configuration patching with sed
- YAML configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
