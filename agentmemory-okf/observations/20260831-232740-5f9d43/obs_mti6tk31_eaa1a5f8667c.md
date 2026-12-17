---
type: FileRead
title: Read Ollama startup script
description: Inspecting environment configuration for Ollama service
resource: agentmemory://observation/obs_mti6tk31_eaa1a5f8667c
tags: ["environment variables", "shell scripting", "Ollama configuration", "external volume mounting", "fileread"]
timestamp: 2026-09-01T04:49:05.770943+00:00
source: agentmemory
session_id: 20260831_232740_5f9d43
importance: 4
confidence: 1
---
# Summary

The script /Users/davec/.ollama/start-ollama.sh is used to initialize the Ollama server with specific environment variables. It includes a wait loop to ensure the external volume containing model blobs is mounted before starting the service.

## Facts
- Ollama models are stored on an external volume: /Volumes/AI/ollama/.ollama/models
- OLLAMA_KEEP_ALIVE is set to 24h to prevent cold-load stalls over the network/external mount
- OLLAMA_HOST is set to 0.0.0.0:11434 to allow external connections
- OLLAMA_MAX_LOADED_MODELS is set to 1
- Logs are redirected to ~/.ollama/logs/server.log and ~/.ollama/logs/error.log

## Concepts
- environment variables
- shell scripting
- Ollama configuration
- external volume mounting

## Files
- `/Users/davec/.ollama/start-ollama.sh`

_Importance: 4 · Confidence: 1_
