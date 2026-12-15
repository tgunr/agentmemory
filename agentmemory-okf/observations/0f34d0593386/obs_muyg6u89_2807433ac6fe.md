---
type: CommandRun
title: Debug Ollama logs and start script
description: Investigating permission errors and model storage configuration
resource: agentmemory://observation/obs_muyg6u89_2807433ac6fe
tags: ["file permission error", "environment fallback logic", "mount point availability", "ollama configuration", "commandrun"]
timestamp: 2026-10-07T18:35:23.143334+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 6
confidence: 1
---
# Summary

The user attempted to debug Ollama by checking error logs, output logs, and the startup script. The investigation revealed permission issues when writing to the server log and a missing external volume configuration.

## Facts
- The script ~/.ollama/start-ollama.sh fails to write to /Users/davec/.ollama/logs/server.log with "Operation not permitted".
- The external volume /Volumes/AI is not available, causing a fallback to local ~/.ollama/models.
- The start-ollama.sh script contains logic to switch between /Volumes/AI/ollama/.ollama/models and local storage.

## Concepts
- file permission error
- environment fallback logic
- mount point availability
- ollama configuration

## Files
- `~/.ollama/start-ollama.sh`
- `~/Library/Logs/ollama-lan.err.log`
- `~/Library/Logs/ollama-lan.out.log`
- `/Users/davec/.ollama/logs/server.log`

_Importance: 6 · Confidence: 1_
