---
type: file_edit
title: Update ollama binary path in start script
description: Replace Homebrew path with /usr/local/bin in start-ollama.sh
resource: agentmemory://observation/obs_ms20ihqi_efdccde9f5b0
tags: ["ollama", "shell script", "binary path configuration", "inicio de servidor", "Homebrew vs /usr/local install", "file_edit"]
timestamp: 2026-07-26T16:28:30.664509+00:00
source: agentmemory
session_id: 20260726_101852_f66fa4
importance: 4
confidence: 1
---
# Summary

Updated the ollama start script to reference the binary at /usr/local/bin/ollama instead of the Homebrew location. This suggests ollama was reinstalled outside of Homebrew, and the startup script needed to point to the new binary location to launch the server correctly.

## Facts
- Changed exec path from /opt/homebrew/bin/ollama to /usr/local/bin/ollama in /Users/davec/.ollama/start-ollama.sh
- Command remains: exec /usr/local/bin/ollama serve 1>>~/.ollama/logs/server.log 2>>~/.ollama/logs/error.log &
- Script exports HOME="/Users/davec" before starting ollama
- Lint skipped: no linter configured for .sh files
- Patch applied successfully

## Concepts
- ollama
- shell script
- binary path configuration
- inicio de servidor
- Homebrew vs /usr/local install

## Files
- `/Users/davec/.ollama/start-ollama.sh`

_Importance: 4 · Confidence: 1_
