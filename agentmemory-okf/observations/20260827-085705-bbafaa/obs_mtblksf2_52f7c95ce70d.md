---
type: CommandRun
title: Ollama local LLM chat completion test via curl
description: Verified localhost:11434 /v1/chat/completions with qwen3:latest-128k
resource: agentmemory://observation/obs_mtblksf2_52f7c95ce70d
tags: ["Ollama", "OpenAI-compatible chat completions API", "qwen3:latest-128k", "local LLM inference", "commandrun"]
timestamp: 2026-08-27T14:07:47.636135+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

Ran a curl request to the local Ollama OpenAI-compatible chat completions endpoint to verify connectivity and model response. The qwen3:latest-128k model accepted the "Say hi." prompt but returned empty content with a reasoning trace and finish_reason "length" after 10 completion tokens, indicating the response was truncated by the max_tokens limit. The command exited successfully with code 0.

## Facts
- Ollama server is running on localhost:11434 with OpenAI-compatible /v1/chat/completions endpoint
- Model used: qwen3:latest-128k; request: user said "Say hi.", max_tokens 10, stream false
- Response returned 23 total tokens, empty assistant content, reasoning field present, finish_reason "length", exit code 0

## Concepts
- Ollama
- OpenAI-compatible chat completions API
- qwen3:latest-128k
- local LLM inference

_Importance: 5 · Confidence: 1_
