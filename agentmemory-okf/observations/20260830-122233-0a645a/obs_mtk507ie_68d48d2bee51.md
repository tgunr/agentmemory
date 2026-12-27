---
type: CommandRun
title: Hermes gateway, proxy, and llama server status check
description: SSH to pve.local verified model provider, proxy health, and llama listener
resource: agentmemory://observation/obs_mtk507ie_68d48d2bee51
tags: ["hermes agent", "llamacpp provider", "proxy health check", "llama server listener", "commandrun"]
timestamp: 2026-09-02T13:33:49.187536+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

Ran an SSH command on pve.local to verify the Hermes agent gateway status, proxy health endpoint, and whether the llama server was listening. All three checks succeeded: the model is loaded from a local GGUF path with custom llamacpp provider, the proxy returned ok with no active or queued requests, and the llama server is bound to 127.0.0.1:8080.

## Facts
- Model: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- Provider: custom:llamacpp
- Proxy health: {"status":"ok","queued_slots":0,"active":[]}
- Llama server listening on 127.0.0.1:8080 via python pid=2344864
- Exit code 0, all checks passed

## Concepts
- hermes agent
- llamacpp provider
- proxy health check
- llama server listener

## Files
- `/home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf`
- `~/.hermes/hermes-agent/venv/bin/hermes`

_Importance: 4 · Confidence: 1_
