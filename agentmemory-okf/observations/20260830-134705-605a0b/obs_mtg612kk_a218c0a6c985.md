---
type: discovery
title: Search for Ollama configuration and environment files
description: Exploring .ollama directory for settings and usage patterns
resource: agentmemory://observation/obs_mtg612kk_a218c0a6c985
tags: ["Ollama configuration", "Environment variables", "Shell scripting", "External storage mounting", "discovery"]
timestamp: 2026-08-30T18:51:24.352610+00:00
source: agentmemory
session_id: 20260830_134705_605a0b
importance: 5
confidence: 1
---
# Summary

Searched the .ollama directory to identify configuration patterns and storage locations. Discovered that models are redirected to an external AI volume and found a startup script managing environment variables like OLLAMA_HOST and OLLAMA_MODELS.

## Facts
- Ollama models are stored on an external volume at /Volumes/AI/ollama/.ollama/models
- The server is configured to bind to 0.0.0.0:11434 via start-ollama.sh
- Ollama cloud features are disabled in server.json
- A custom shell script /Users/davec/.ollama/start-ollama.sh manages the service and environment variables

## Concepts
- Ollama configuration
- Environment variables
- Shell scripting
- External storage mounting

## Files
- `/Users/davec/.ollama/config.yaml`
- `/Users/davec/.ollama/server.json`
- `/Users/davec/.ollama/start-ollama.sh`
- `/Users/davec/.ollama/history`

_Importance: 5 · Confidence: 1_
