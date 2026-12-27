---
type: FileRead
title: Read ollama startup shell script
description: /Users/davec/.ollama/start-ollama.sh
resource: agentmemory://observation/obs_mwa6rb0w_58821a8eeb84
tags: ["shell script", "ollama server startup", "environment variables", "macOS TCC permissions", "Samba mount fallback", "fileread"]
timestamp: 2026-11-10T04:24:18.317562+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 4
confidence: 1
---
# Summary

Read the ollama startup shell script that conditionally sets the models path based on external volume availability, configures ollama environment variables, and launches ollama serve with local-disk logging to bypass macOS TCC permission restrictions on Samba mounts.

## Facts
- Script selects OLLAMA_MODELS_PATH from /Volumes/AI/ollama/.ollama/models if available, else falls back to /Users/davec/.ollama/models
- Exports OLLAMA_HOST=http://0.0.0.0:11434, OLLAMA_DEBUG=0, OLLAMA_KEEP_ALIVE=24h, OLLAMA_MAX_LOADED_MODELS=1
- Logs are written to /Users/davec/.ollama/logs-local to avoid TCC \"Operation not permitted\" errors when writing to Samba-mounted /Volumes/AI
- Starts ollama via exec /usr/local/bin/ollama serve with stdout/stderr redirected to local logs
- File is 38 lines, 2230 bytes, not truncated

## Concepts
- shell script
- ollama server startup
- environment variables
- macOS TCC permissions
- Samba mount fallback

## Files
- `/Users/davec/.ollama/start-ollama.sh`

_Importance: 4 · Confidence: 1_
