---
type: CommandRun
title: Verify qwen3:14b model via Ollama API
description: Local LLM inference test on localhost:11434
resource: agentmemory://observation/obs_mtbmz6yb_a6871ccae5a7
tags: ["Ollama API", "LLM inference", "qwen3:14b", "chat completions", "commandrun"]
timestamp: 2026-08-27T14:46:59.311469+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

The agent tested the qwen3:14b model running locally via Ollama's OpenAI-compatible chat completions endpoint, sending a simple confirmation prompt. The model returned empty content with finish_reason "length", indicating it exhausted the 30-token max_tokens limit before generating any output. This verifies the API is reachable and the response structure parses correctly, though generation needs adjustment.

## Facts
- Sent POST to http://127.0.0.1:11434/v1/chat/completions with model qwen3:14b
- Prompt: "Say the word: CONFIRMED", max_tokens: 30, think disabled, stream: false
- Response saved to /tmp/verify_14b.json, 409 bytes
- Content was empty (''), finish_reason: length, likely hit max_tokens limit
- Usage: 17 prompt tokens, 30 completion tokens, 47 total tokens
- Exit code: 0, no error

## Concepts
- Ollama API
- LLM inference
- qwen3:14b
- chat completions

## Files
- `/tmp/verify_14b.json`

_Importance: 5 · Confidence: 1_
