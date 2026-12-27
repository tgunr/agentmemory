---
type: CommandRun
title: Ollama start script fails repeatedly due to missing directories
description: tail -n 50 /Users/davec/Library/Logs/ollama-lan.err.log 2>&1
resource: agentmemory://observation/obs_mto9tluf_199e08a15c17
tags: ["Ollama startup script", "missing directory", "start-ollama.sh", "commandrun"]
timestamp: 2026-09-05T10:59:43.955671+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 5
confidence: 1
---
# Summary

The terminal command tailed the Ollama LAN error log, revealing that start-ollama.sh is repeatedly failing because required directories (/Users/davec/.ollama/models and /Users/davec/.ollama/logs) do not exist. The script attempts to create the models directory and write to server.log on line 33, but both operations fail, preventing Ollama from starting in this environment.

## Facts
- Command executed: tail -n 50 /Users/davec/Library/Logs/ollama-lan.err.log 2>&1
- Repeated error: mkdir: /Users/davec/.ollama/models: No such file or directory
- Repeated error: /Users/davec/.ollama/start-ollama.sh: line 33: /Users/davec/.ollama/logs/server.log: No such file or directory
- Errors occur in a tight loop, indicating repeated Ollama startup attempts
- Directory /Users/davec/.ollama/models does not exist
- Directory /Users/davec/.ollama/logs does not exist

## Concepts
- Ollama startup script
- missing directory
- start-ollama.sh

## Files
- `/Users/davec/Library/Logs/ollama-lan.err.log`
- `/Users/davec/.ollama/start-ollama.sh`

_Importance: 5 · Confidence: 1_
