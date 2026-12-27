---
type: CommandRun
title: Backend and proxy health checks on pve.local timed out
description: SSH diagnostic against 127.0.0.1:8080 and 127.0.0.1:9091
resource: agentmemory://observation/obs_mtkbse8e_a45ff9cbd775
tags: ["LLM inference backend", "HTTP health check", "reverse proxy", "command timeout", "pve.local", "commandrun"]
timestamp: 2026-09-02T16:43:41.962794+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH diagnostic to pve.local checked backend health on port 8080 and proxy chat on port 9091. The backend returned a 404/timeout, the proxy health check returned empty, and the chat completion request to the Qwen2.5-7B GGUF model timed out after 130 seconds, indicating the inference backend or proxy is not reachable or not functioning.

## Facts
- Command executed via ssh pve.local with a 130s timeout
- Backend health on 127.0.0.1:8080/health returned "backend 404/timeout"
- Proxy backend reachability on 127.0.0.1:8080/health returned empty response
- Proxy chat POST to 127.0.0.1:9091/v1/chat/completions timed out after 130s
- Model requested: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- Exit code 124 (command timed out)

## Concepts
- LLM inference backend
- HTTP health check
- reverse proxy
- command timeout
- pve.local

## Files
- `/home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf`

_Importance: 5 · Confidence: 1_
