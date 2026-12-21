---
type: CommandRun
title: Test local chat API with various auth headers
description: curl loop against localhost:8001/v1/chat/completions
resource: agentmemory://observation/obs_mujtmx5x_02d9bc5a602a
tags: ["OpenAI API", "Server-Sent Events streaming", "HTTP authentication headers", "local LLM inference server", "commandrun"]
timestamp: 2026-09-27T12:55:15.811263+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

A shell loop sent six different authorization and client-identification headers to a local OpenAI-compatible chat completions endpoint. Every header produced a valid streaming response, suggesting the server accepts multiple auth patterns or runs without strict authentication. The test confirms the local inference server on port 8001 is operational and compatible with Kilo Code client headers.

## Facts
- Tested six HTTP headers: Authorization: Bearer none, Authorization: none, Authorization: Bearer, x-api-key: none, X-Title: Kilo Code, http-referer: https://kilo.ai
- All requests returned streaming SSE chat.completion.chunk data with unique chatcmpl IDs
- Request payload used model system, max_tokens 10, single user message hi
- Server responded successfully to every header variant with exit code 0

## Concepts
- OpenAI API
- Server-Sent Events streaming
- HTTP authentication headers
- local LLM inference server

_Importance: 4 · Confidence: 1_
