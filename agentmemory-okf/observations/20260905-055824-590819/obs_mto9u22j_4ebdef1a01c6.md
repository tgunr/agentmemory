---
type: FileRead
title: Ollama startup script read
description: /Users/davec/.ollama/start-ollama.sh
resource: agentmemory://observation/obs_mto9u22j_4ebdef1a01c6
tags: ["Ollama server startup configuration", "Environment variable configuration", "External volume fallback for model storage", "fileread"]
timestamp: 2026-09-05T11:00:04.982420+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 3
confidence: 1
---
# Summary

Read the Ollama server startup script. It selects a models directory based on whether an external volume (/Volumes/AI) is available, sets runtime environment variables (including a 24h keep-alive to prevent cold-load stalls), and starts ollama serve in the background with split stdout/stderr logging.

## Facts
- Script path: /Users/davec/.ollama/start-ollama.sh, 33 lines, 1830 bytes
- Uses /Volumes/AI/ollama/.ollama/models as models path if that directory exists, otherwise falls back to /Users/davec/.ollama/models with a warning
- Exports OLLAMA_DEBUG=0, OLLAMA_HOST=http://0.0.0.0:11434, OLLAMA_KEEP_ALIVE=24h, OLLAMA_MAX_LOADED_MODELS=1
- Comment notes OLLAMA_KEEP_ALIVE changed from 15m to 24h to avoid cold-load stall over /Volumes/AI mount
- Exports OLLAMA_MODELS and HOME=/Users/davec
- Launches /usr/local/bin/ollama serve in background, stdout to ~/.ollama/logs/server.log, stderr to ~/.ollama/logs/error.log

## Concepts
- Ollama server startup configuration
- Environment variable configuration
- External volume fallback for model storage

## Files
- `/Users/davec/.ollama/start-ollama.sh`

_Importance: 3 · Confidence: 1_
