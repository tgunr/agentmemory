---
type: CommandRun
title: Check Hermes dashboard service logs and model/provider config
description: SSH diagnostic on pve.local
resource: agentmemory://observation/obs_mtkb6djp_a46768f368f6
tags: ["llamacpp provider", "hermes-dashboard service", "journalctl", "commandrun"]
timestamp: 2026-09-02T16:26:34.640636+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

SSH diagnostic on pve.local checked recent hermes-dashboard service logs and gateway model/provider config. No journal files were found for the service, and config shows a single custom llamacpp provider pointing at a local llama.cpp server on port 9091 with no fallback providers configured.

## Facts
- journalctl --user -u hermes-dashboard.service returned "No journal files were found."
- model provider is custom:llamacpp
- default model path is /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- llamacpp provider API endpoint is http://127.0.0.1:9091/v1
- discover_models is false
- fallback_providers is empty

## Concepts
- llamacpp provider
- hermes-dashboard service
- journalctl

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
