---
type: CommandRun
title: Inspect live title_generation config block on pve.local
description: SSH grep of ~/.hermes/config.yaml title_generation section
resource: agentmemory://observation/obs_mtkbbxfg_64a16addb182
tags: ["llama.cpp", "config inspection", "title_generation", "commandrun"]
timestamp: 2026-09-02T16:30:53.688850+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

Ran an SSH command against pve.local to display the live title_generation block in ~/.hermes/config.yaml along with surrounding context. The config shows title_generation routed to a local llama.cpp endpoint serving the Qwen 2.5 7B instruct GGUF model with a 30s timeout.

## Facts
- title_generation provider is custom:llamacpp
- model path is /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- base_url is http://127.0.0.1:9091/v1
- api_key is not-needed, timeout is 30
- Adjacent blocks include approval, mcp, tts_audio_tags, triage_specifier

## Concepts
- llama.cpp
- config inspection
- title_generation

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
