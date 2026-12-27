---
type: CommandRun
title: Local LLM API returns HTTP 500 for simple completion request
description: SSH to pve.local; posted /tmp/example_req.json to http://127.0.0.1:9091/v1/chat/completions
resource: agentmemory://observation/obs_mtk9p87n_d73ec9a3f5f8
tags: ["LLM inference API", "GGUF model", "HTTP 500 error", "commandrun"]
timestamp: 2026-09-02T15:45:14.960397+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A request was sent over SSH to a local inference server at pve.local:9091 using a Qwen2.5-7B GGUF model via the OpenAI-compatible /v1/chat/completions endpoint. The server immediately returned HTTP 500 Internal Server Error, indicating the local LLM backend is misconfigured or failing to load/run the model.

## Facts
- Request model: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- User prompt: "What is 2+2? Reply with just the number."
- Temperature: 0.7, max_tokens: 64, stream: false
- API responded with "Internal Server Error", HTTP 500, in 0.032477s
- SSH command exit code was 0 despite the API error

## Concepts
- LLM inference API
- GGUF model
- HTTP 500 error

## Files
- `/tmp/example_req.json`

_Importance: 5 · Confidence: 1_
