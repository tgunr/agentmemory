---
type: FileRead
title: Read ~/.hermes/config.yaml via SSH on pve.local
description: Retrieved Hermes AI agent configuration from remote host
resource: agentmemory://observation/obs_mtkc628g_cb985e0ac7e0
tags: ["LLM agent configuration", "llamacpp provider", "YAML config file", "Hermes AI personalities", "fileread"]
timestamp: 2026-09-02T16:54:19.597697+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

Read the first 60 lines of ~/.hermes/config.yaml on pve.local via SSH to inspect the Hermes AI agent configuration. The config reveals a local llamacpp LLM provider backed by a Qwen2.5-7B GGUF model, an opencode-free fallback, and a rich set of agent personalities and behavioral settings.

## Facts
- SSH target host: pve.local
- Config file path: ~/.hermes/config.yaml
- Model provider: custom:llamacpp with API at http://127.0.0.1:9091/v1
- Default model: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- Fallback provider: opencode-free with model hy3-free
- Agent settings: max_turns 150, gateway_timeout 1800, api_max_retries 3, reasoning_effort medium
- Defined personalities: helpful, concise, technical, creative, teacher, kawaii, catgirl, pirate, shakespeare, surfer, noir

## Concepts
- LLM agent configuration
- llamacpp provider
- YAML config file
- Hermes AI personalities

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
