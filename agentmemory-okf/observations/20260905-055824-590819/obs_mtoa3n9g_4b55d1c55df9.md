---
type: CommandRun
title: ollama-lan service failing due to missing directories
description: Diagnostics run on remote host 192.168.88.7 via hermes SSH session
resource: agentmemory://observation/obs_mtoa3n9g_4b55d1c55df9
tags: ["ollama", "launchd service", "macOS service debugging", "missing directories", "commandrun"]
timestamp: 2026-09-05T11:07:32.351740+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 4
confidence: 1
---
# Summary

The agent ran ps, log tail, and launchctl diagnostics to check ollama status. The com.davec.ollama-lan launchd service is crash-looping because required directories /Users/davec/.ollama/models and /Users/davec/.ollama/logs do not exist, causing start-ollama.sh to fail repeatedly. No ollama process is currently running.

## Facts
- No ollama process is running; only the grep command itself matched
- /Users/davec/.ollama/start-ollama.sh repeatedly fails at line 33: /Users/davec/.ollama/logs/server.log: No such file or directory
- mkdir: /Users/davec/.ollama/models: No such file or directory is logged repeatedly
- launchctl print gui/$(id -u)/com.davec.ollama-lan was queried to inspect service status
- Command executed through hermes agent snapshotting wrapper on /Volumes/davec

## Concepts
- ollama
- launchd service
- macOS service debugging
- missing directories

## Files
- `/Users/davec/.ollama/start-ollama.sh`
- `/Users/davec/Library/Logs/ollama-lan.err.log`
- `/Users/davec/Library/Logs/ollama-lan.out.log`

_Importance: 4 · Confidence: 1_
