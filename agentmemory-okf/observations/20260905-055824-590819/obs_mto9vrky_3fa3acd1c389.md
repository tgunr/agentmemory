---
type: CommandRun
title: Ollama start script fails due to missing directories
description: Repeated mkdir and log file errors in ollama-lan.err.log
resource: agentmemory://observation/obs_mto9vrky_3fa3acd1c389
tags: ["Ollama", "shell script startup", "missing directory", "macOS", "commandrun"]
timestamp: 2026-09-05T11:01:24.703575+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 4
confidence: 1
---
# Summary

The Ollama LAN start script is failing repeatedly because required directories do not exist. The error log shows ten identical pairs of errors indicating /Users/davec/.ollama/models and /Users/davec/.ollama/logs/server.log are missing, preventing the Ollama server from starting properly.

## Facts
- Command tail -n 80 on /Users/davec/Library/Logs/ollama-lan.err.log piped to tail -n 20 returned 10 repeated error pairs
- mkdir: /Users/davec/.ollama/models: No such file or directory appears 10 times
- /Users/davec/.ollama/start-ollama.sh: line 33: /Users/davec/.ollama/logs/server.log: No such file or directory appears 10 times
- Exit code was 0 with null error

## Concepts
- Ollama
- shell script startup
- missing directory
- macOS

## Files
- `/Users/davec/Library/Logs/ollama-lan.err.log`
- `/Users/davec/.ollama/start-ollama.sh`
- `/Users/davec/.ollama/models`
- `/Users/davec/.ollama/logs/server.log`

_Importance: 4 · Confidence: 1_
