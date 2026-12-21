---
type: file_edit
title: Parameterize OLLAMA_MODELS path in start-ollama.sh
description: Replaced hardcoded models directory with $OLLAMA_MODELS_PATH variable
resource: agentmemory://observation/obs_mti6uiq4_5a9b019c532a
tags: ["Ollama configuration", "environment variable parameterization", "shell script startup", "file_edit"]
timestamp: 2026-09-01T04:49:50.663406+00:00
source: agentmemory
session_id: 20260831_232740_5f9d43
importance: 5
confidence: 1
---
# Summary

Updated the Ollama startup script to use the OLLAMA_MODELS_PATH environment variable instead of a hardcoded external-volume path, making the model storage location configurable per environment. The script can no longer rely on that default being present unless OLLAMA_MODELS_PATH is defined before launch.

## Facts
- File edited: /Users/davec/.ollama/start-ollama.sh
- Changed line: export OLLAMA_MODELS="/Volumes/AI/ollama/.ollama/models" → export OLLAMA_MODELS="$OLLAMA_MODELS_PATH"
- Patch applied successfully; lint skipped (no linter for .sh files)
- Nearby lines include commented Ollama env vars (OLLAMA_LLM_LIBRARY, OLLAMA_GPU_OVERHEAD, OLLAMA_LOAD_TIMEOUT) and export HOME="/Users/davec"

## Concepts
- Ollama configuration
- environment variable parameterization
- shell script startup

## Files
- `/Users/davec/.ollama/start-ollama.sh`

_Importance: 5 · Confidence: 1_
