---
type: CommandRun
title: llama.cpp chat completion request times out after 300s
description: SSH to pve.local, curl POST to http://127.0.0.1:8080/v1/chat/completions
resource: agentmemory://observation/obs_mthfts6h_20db08499860
tags: ["llama.cpp", "HTTP API", "chat completions", "GGUF model", "connection timeout", "commandrun"]
timestamp: 2026-08-31T16:13:26.629773+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A chat completion request was sent to a local llama.cpp-compatible inference server on port 8080, but curl received HTTP 000 and timed out after the full 300 seconds, indicating the server was unreachable or not running. The request payload and command executed successfully; only the network call failed.

## Facts
- Ran via SSH on pve.local with a 320s timeout
- Wrote /tmp/example_req.json with model /home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- POSTed to http://127.0.0.1:8080/v1/chat/completions asking "What is 2+2? Reply with just the number."
- curl returned HTTP 000 after 300.001081s, hitting --max-time 300
- Exit code was 0 with no tool error

## Concepts
- llama.cpp
- HTTP API
- chat completions
- GGUF model
- connection timeout

## Files
- `/tmp/example_req.json`

_Importance: 4 · Confidence: 1_
