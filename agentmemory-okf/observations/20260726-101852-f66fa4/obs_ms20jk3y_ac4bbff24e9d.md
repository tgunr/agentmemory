---
type: CommandRun
title: Start Ollama server in background
description: Configuring Ollama environment variables and starting the service
resource: agentmemory://observation/obs_ms20jk3y_ac4bbff24e9d
tags: ["Ollama", "LLM inference server", "environment variables", "background process", "commandrun"]
timestamp: 2026-07-26T16:29:20.395871+00:00
source: agentmemory
session_id: 20260726_101852_f66fa4
importance: 6
confidence: 1
---
# Summary

The Ollama server was started as a background process with specific environment configurations for model storage, context length, and network binding. This sets up the local LLM inference engine for subsequent tasks.

## Facts
- OLLAMA_HOST set to http://0.0.0.0:11434
- OLLAMA_MODELS path: /Volumes/AI/ollama/.ollama/models
- OLLAMA_CONTEXT_LENGTH set to 65536
- OLLAMA_KEEP_ALIVE set to 24h
- Process running with PID 46569

## Concepts
- Ollama
- LLM inference server
- environment variables
- background process

## Files
- `/Volumes/AI/ollama/.ollama/models`

_Importance: 6 · Confidence: 1_
