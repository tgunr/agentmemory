---
type: CommandRun
title: Local LLM smoke test confirms qwen2.5-14b responding
description: SSH to pve.local, POST to http://127.0.0.1:8080/v1/chat/completions
resource: agentmemory://observation/obs_mtg6uv64_7ccedae6f11f
tags: ["Local LLM inference", "llama.cpp server API", "Qwen2.5-14B GGUF model", "smoke test", "commandrun"]
timestamp: 2026-08-30T19:14:34.442177+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local created a JSON request for the local LLM server, sent it to the llama.cpp-compatible API on port 8080, and parsed the response. The Qwen2.5-14B GGUF model successfully returned the expected token LOCAL_LLM_OK in about 6 seconds, confirming the local inference endpoint is operational.

## Facts
- SSH target host: pve.local
- Local LLM API endpoint: http://127.0.0.1:8080/v1/chat/completions
- Model file: /home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Test prompt instructed model to say LOCAL_LLM_OK
- HTTP response: 200, total time 6.046702s
- Model replied: LOCAL_LLM_OK
- Exit code 0, no error

## Concepts
- Local LLM inference
- llama.cpp server API
- Qwen2.5-14B GGUF model
- smoke test

## Files
- `/tmp/req.json`
- `/tmp/reply.json`

_Importance: 5 · Confidence: 1_
