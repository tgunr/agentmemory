---
type: CommandRun
title: Timed curl POST to local Ollama chat completions endpoint
description: Measured latency of qwen3:1.7b non-streaming chat completion via /v1/chat/completions
resource: agentmemory://observation/obs_mrxgfogs_052a3df2178f
tags: ["Ollama", "OpenAI-compatible chat completions API", "LLM inference latency benchmarking", "curl POST timing", "qwen3:1.7b", "commandrun"]
timestamp: 2026-07-23T11:55:22.372018+00:00
source: agentmemory
session_id: 20260723_062742_cf43a2
importance: 4
confidence: 1
---
# Summary

A timed curl request was issued against a local Ollama server's OpenAI-compatible /v1/chat/completions endpoint using the qwen3:1.7b model with stream disabled. The request succeeded (exit code 0) in approximately 8.75 seconds wall-clock time with negligible local CPU usage. This establishes a latency baseline for non-streaming small-model inference on the local server.

## Facts
- Command: time curl -s --max-time 30 -X POST http://127.0.0.1:11434/v1/chat/completions
- Model requested: qwen3:1.7b
- Payload: single user message asking to summarize a sentence about Earth orbiting the Sun (~365 days) and the Moon orbiting Earth (~27 days)
- Request params: stream=false, max_tokens=50; headers Content-Type: application/json
- Response body discarded via redirect to /dev/null
- Result: real 0m8.749s, user 0m0.006s, sys 0m0.009s; exit_code 0
- Server is local Ollama on port 11434 exposing OpenAI-compatible API

## Concepts
- Ollama
- OpenAI-compatible chat completions API
- LLM inference latency benchmarking
- curl POST timing
- qwen3:1.7b

_Importance: 4 · Confidence: 1_
