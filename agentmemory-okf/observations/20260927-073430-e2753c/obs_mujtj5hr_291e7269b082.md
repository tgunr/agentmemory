---
type: CommandRun
title: Tested optional chat completion params on localhost endpoint
description: seed, penalties, stop, top_k, and n behavior
resource: agentmemory://observation/obs_mujtj5hr_291e7269b082
tags: ["OpenAI-compatible API", "chat completions", "stop sequences unsupported", "commandrun"]
timestamp: 2026-09-27T12:52:19.979786+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

The local chat completions endpoint accepted seed, frequency/presence penalties, top_k, and n, but rejected stop sequences with a 400 error. Callers must truncate model output client-side instead of using stop.

## Facts
- Endpoint tested: POST http://localhost:8001/v1/chat/completions with model "system"
- seed=42 returned a streaming chat completion chunk
- frequency_penalty=0 and presence_penalty=0 returned a streaming chat completion chunk
- stop=["\n"] returned HTTP 400: stop sequences are not supported; truncate client-side
- top_k=40 returned a streaming chat completion chunk
- n=1 returned a streaming chat completion chunk

## Concepts
- OpenAI-compatible API
- chat completions
- stop sequences unsupported

_Importance: 4 · Confidence: 1_
