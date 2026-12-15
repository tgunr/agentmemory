---
type: CommandRun
title: Restart and debug ollama-lan service
description: Attempting to kickstart the ollama-lan launch agent and inspecting logs
resource: agentmemory://observation/obs_mtoa4h8k_eaf9481a56f9
tags: ["macOS launchctl", "service startup failure", "directory missing error", "ollama configuration", "commandrun"]
timestamp: 2026-09-05T11:08:11.200957+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 5
confidence: 1
---
# Summary

The user attempted to restart the ollama-lan service using launchctl. The service failed to start correctly because the expected directory structure (specifically the logs directory and models directory under ~/.ollama/) is missing or inaccessible.

## Facts
- /Volumes/AI is not available; falling back to ~/.ollama/models
- The script /Users/davec/.ollama/start-ollama.sh fails because /Users/davec/.ollama/logs/server.log does not exist
- The command 'mkdir /Users/davec/.ollama/models' fails due to 'No such file or directory'
- The service relies on a custom launch agent com.davec.ollama-lan

## Concepts
- macOS launchctl
- service startup failure
- directory missing error
- ollama configuration

## Files
- `/Users/davec/.ollama/start-ollama.sh`
- `/Users/davec/Library/Logs/ollama-lan.out.log`
- `/Users/davec/Library/Logs/ollama-lan.err.log`

_Importance: 5 · Confidence: 1_
