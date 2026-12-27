---
type: CommandRun
title: Probed local Llama model store and API ports
description: post_tool_call hook observed terminal inspection of Apple Llama setup
resource: agentmemory://observation/obs_msaknywg_f09e7ed56456
tags: ["local LLM API server", "Llama.cpp", "GGUF models", "port probing", "OpenAI-compatible API", "commandrun"]
timestamp: 2026-08-01T16:14:47.817021+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

Ran a shell probe to check the Apple Llama app model store and test whether local inference API ports are active. The models.ini file and GGUF model store turned up empty, but an OpenAI-compatible API server is reachable on localhost:8080 via /v1/models. Ports 8081 and 8082 have no listeners, so 8080 is the sole active endpoint for model queries.

## Facts
- models.ini at /Users/davec/Library/Application Support/Llama/models.ini is missing or empty
- No .gguf files found in /Users/davec/Library/Application Support/Llama within maxdepth 3
- Port 8080 responds HTTP 200 to GET /v1/models (local API server running)
- Ports 8081 and 8082 return 000 (no server listening)

## Concepts
- local LLM API server
- Llama.cpp
- GGUF models
- port probing
- OpenAI-compatible API

## Files
- `/Users/davec/Library/Application Support/Llama/models.ini`

_Importance: 5 · Confidence: 1_
