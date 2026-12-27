---
type: FileRead
title: Inspect llama_cpp ChatCompletionRequest type definitions
description: SSH to pve.local to view server/types.py lines 200-245
resource: agentmemory://observation/obs_mtg5tihp_12fbd16c02a3
tags: ["llama.cpp", "ChatCompletionRequest", "function calling", "tool use", "fileread"]
timestamp: 2026-08-30T18:45:31.737063+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

Read the ChatCompletionRequest Pydantic model from the installed llama_cpp package to understand supported request fields and which are ignored. Useful for confirming tool/function-calling support and parameter compatibility in the local llama.cpp server.

## Facts
- File inspected: ~/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/types.py
- Lines 200-245 define ChatCompletionRequest model fields
- Fields include tools, tool_choice, function_call, max_tokens, min_tokens, logprobs, top_logprobs, temperature, top_p, min_p, stop, stream, presence_penalty, frequency_penalty, logit_bias, seed, response_format
- Ignored/unsupported fields: model, n, user
- llama.cpp-specific parameters include top_k

## Concepts
- llama.cpp
- ChatCompletionRequest
- function calling
- tool use

## Files
- `~/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/types.py`

_Importance: 3 · Confidence: 1_
