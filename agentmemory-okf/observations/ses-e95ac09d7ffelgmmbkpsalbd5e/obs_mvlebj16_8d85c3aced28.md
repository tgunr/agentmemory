---
type: CommandRun
title: Inspect Ollama installation and configuration
description: Investigating model storage and application settings
resource: agentmemory://observation/obs_mvlebj16_8d85c3aced28
tags: ["Ollama configuration", "macOS application support", "symbolic links", "macOS defaults", "commandrun"]
timestamp: 2026-10-23T20:01:44.719Z
source: agentmemory
session_id: ses_e95ac09d7ffelgMMbKpsalbd5e
importance: 3
confidence: 1
---
# Summary

The agent is performing environmental discovery to locate Ollama model files and application settings. This is necessary to understand where models are stored and how the Ollama application is configured on the local macOS system.

## Facts
- Attempting to list directory contents of ~/.ollama/ to locate models
- Checking symbolic link status of ~/.ollama/models
- Probing ~/Library/Application Support/Ollama/ for application-specific data
- Reading macOS defaults for com.electron.ollama to inspect application configuration

## Concepts
- Ollama configuration
- macOS application support
- symbolic links
- macOS defaults

## Files
- `~/.ollama/models`
- `~/Library/Application Support/Ollama/`

_Importance: 3 · Confidence: 1_
