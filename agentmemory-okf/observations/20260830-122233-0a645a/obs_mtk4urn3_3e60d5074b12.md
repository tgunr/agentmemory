---
type: CommandRun
title: Inspected Hermes LLM config via SSH to pve.local
description: Ran grep on ~/.hermes/config.yaml to check model/provider settings
resource: agentmemory://observation/obs_mtk4urn3_3e60d5074b12
tags: ["Hermes LLM configuration", "llamacpp provider", "qwen2.5-14b-instruct-q4_k_m GGUF model", "opencode-free fallback provider", "commandrun"]
timestamp: 2026-09-02T13:29:35.339160+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

Executed an SSH command on pve.local to inspect the Hermes AI configuration, specifically searching for model, provider, base_url, and api_key settings. The output confirms a local llamacpp provider serving a quantized Qwen2.5-14B model, with opencode-free as a fallback. Several unused auto-provider blocks are present with empty credentials.

## Facts
- SSH target host: pve.local
- Config file: /home/davec/.hermes/config.yaml
- Active provider: custom:llamacpp
- Default model path: /home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- llamacpp provider has discover_models: false
- Fallback provider: opencode-free with model hy3-free
- Multiple empty auto-provider entries exist with blank base_url, api_key, and model

## Concepts
- Hermes LLM configuration
- llamacpp provider
- qwen2.5-14b-instruct-q4_k_m GGUF model
- opencode-free fallback provider

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
