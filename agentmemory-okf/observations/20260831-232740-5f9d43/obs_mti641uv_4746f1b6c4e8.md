---
type: discovery
title: Inspect Ollama configuration and startup script
description: Analyzing environment variables and model storage paths
resource: agentmemory://observation/obs_mti641uv_4746f1b6c4e8
tags: ["Ollama configuration", "Environment variables", "External volume mounting", "Shell scripting", "discovery"]
timestamp: 2026-09-01T04:29:15.749040+00:00
source: agentmemory
session_id: 20260831_232740_5f9d43
importance: 5
confidence: 1
---
# Summary

The user inspected the custom Ollama startup script to understand how the environment is configured. The configuration specifically manages an external volume mount for models and logs to mitigate performance issues associated with remote storage.

## Facts
- Ollama binary is located at /usr/local/bin/ollama
- Models are stored on an external volume: /Volumes/AI/ollama/.ollama/models
- OLLAMA_KEEP_ALIVE is set to 24h to prevent cold-load stalls over the external mount
- OLLAMA_HOST is configured to listen on 0.0.0.0:11434
- Logs are symlinked to /Volumes/AI/ollama/.ollama/logs/
- Ollama client version is 0.32.14

## Concepts
- Ollama configuration
- Environment variables
- External volume mounting
- Shell scripting

## Files
- `/Users/davec/.ollama/start-ollama.sh`
- `/usr/local/bin/ollama`
- `/Volumes/AI/ollama/.ollama/models`

_Importance: 5 · Confidence: 1_
