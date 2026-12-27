---
type: CommandRun
title: LLM proxy health check and inference test failed
description: SSH to pve.local; service on port 9091 is down and chat completion timed out
resource: agentmemory://observation/obs_mtkbmadf_820b523bee37
tags: ["LLM inference proxy", "health check", "GGUF model", "HTTP timeout", "commandrun"]
timestamp: 2026-09-02T16:38:57.022244+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local checked the health of a local LLM inference proxy on port 9091 and then attempted a non-streaming chat completion. The health endpoint reported the service is down, and the inference request hung until the 120-second curl max-time, returning HTTP 000 with an empty body. This indicates the proxy service is not running or not accepting connections.

## Facts
- Health check curl to http://127.0.0.1:9091/health returned "down"
- Non-streaming POST to http://127.0.0.1:9091/v1/chat/completions returned HTTP 000 after 120.000747s (timeout)
- Test model: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- Exit code was 0 with no error reported by the terminal wrapper

## Concepts
- LLM inference proxy
- health check
- GGUF model
- HTTP timeout

## Files
- `/home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf`

_Importance: 5 · Confidence: 1_
