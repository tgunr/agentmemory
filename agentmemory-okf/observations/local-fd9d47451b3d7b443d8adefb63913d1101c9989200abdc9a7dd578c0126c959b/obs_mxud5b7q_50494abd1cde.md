---
type: CommandRun
title: Local Ollama qwen3:8b chat test returned HTTP 200
description: Terminal curl test of the local Ollama chat completions API
resource: agentmemory://observation/obs_mxud5b7q_50494abd1cde
tags: ["Ollama API", "chat completions", "curl", "token limit truncation", "commandrun"]
timestamp: 2026-12-19T11:58:15.302261+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 1
---
# Summary

A terminal curl test called the local Ollama chat completions endpoint with qwen3:8b and a 5-token limit. The request succeeded with HTTP 200, but the model output was cut off after starting a think block and 'Okay,'. This shows the endpoint is reachable and responding, though the very low token limit prevented a full answer.

## Facts
- Ran a curl POST to http://localhost:11434/v1/chat/completions with model qwen3:8b, prompt 'say hi', and max_tokens=5.
- Request completed with exit_code 0 in about 5299 ms and no error; the endpoint returned HTTP 200.
- Response id was chatcmpl-343 with system_fingerprint fp_ollama; usage was 10 prompt tokens, 5 completion tokens, and 15 total tokens.
- Assistant content began with a think tag followed by 'Okay,' and finish_reason was length, indicating the 5-token limit truncated the answer.

## Concepts
- Ollama API
- chat completions
- curl
- token limit truncation

_Importance: 2 · Confidence: 1_
