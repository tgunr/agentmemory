---
type: CommandRun
title: Ollama local LLM inference returned empty completion due to token limit
description: curl POST to http://127.0.0.1:11434/v1/chat/completions with model satgeze/gemma4-12b-uncensored-1.5m:latest
resource: agentmemory://observation/obs_mxk273oq_24e1047db6f2
tags: ["Ollama API", "LLM inference", "max_tokens limit", "ローカル LLM (local LLM)", "commandrun"]
timestamp: 2026-12-12T06:54:01.322293+00:00
source: agentmemory
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
importance: 4
confidence: 1
---
# Summary

A curl request was sent to a locally running Ollama OpenAI-compatible API asking the Gemma 4 12B model to reply with exactly "OK". The model consumed the full 10-token max_tokens budget and returned an empty completion with finish_reason "length", indicating the generation was cut off before producing any visible text. The request itself succeeded with HTTP 200 after roughly 70 seconds.

## Facts
- Tool: terminal, command: curl -s -m 240 to local Ollama chat completions endpoint
- Model: satgeze/gemma4-12b-uncensored-1.5m:latest, max_tokens: 10, stream: false, num_ctx: 32768
- User prompt: "Reply with exactly: OK"
- HTTP 200 response in 69.76s; finish_reason: "length"; completion_tokens: 10; content was empty
- Tool call status: ok, is_error: false, duration_ms: 70077, exit_code: 0

## Concepts
- Ollama API
- LLM inference
- max_tokens limit
- ローカル LLM (local LLM)

_Importance: 4 · Confidence: 1_
