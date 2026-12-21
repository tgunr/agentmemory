---
type: CommandRun
title: Ollama API health check and environment inspection
description: Verified Ollama server version, process env vars, and model list on localhost:11434
resource: agentmemory://observation/obs_mtoa8riy_8deaee1787d9
tags: ["Ollama LLM server", "API health check", "environment variables", "ollama モデル管理", "commandrun"]
timestamp: 2026-09-05T11:11:31.159863+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 4
confidence: 1
---
# Summary

Ran a terminal health check against the local Ollama API. Confirmed version 0.32.14 is reachable, inspected environment variables of the Ollama process (PID 97051), and attempted to list installed models. The models endpoint returned no visible content and curl exited with code 255, indicating either no models are available or the request failed.

## Facts
- Ollama version 0.32.14 is running on http://localhost:11434
- Process 97051 env: OLLAMA_MAX_LOADED_MODELS=1, OLLAMA_KEEP_ALIVE=24h, OLLAMA_DEBUG=0
- OLLAMA_MODELS path: /Volumes/AI/ollama/.ollama/models
- OLLAMA_HOST=http://0.0.0.0:11434
- Models endpoint returned empty output with exit code 255

## Concepts
- Ollama LLM server
- API health check
- environment variables
- ollama モデル管理

## Files
- `/Volumes/AI/ollama/.ollama/models`

_Importance: 4 · Confidence: 1_
