---
type: file_edit
title: Patch ollama-management SKILL.md with macOS launchd startup
description: Added a LaunchAgent configuration and external-volume fallback to the Ollama skill documentation.
resource: agentmemory://observation/obs_mti6wbds_a9ab6ff31884
tags: ["macOS launchd LaunchAgent", "launchctl load and KeepAlive", "Ollama server startup", "external volume fallback", "OLLAMA_MODELS_PATH and OLLAMA_MODELS", "SKILL.md documentation patch", "file_edit"]
timestamp: 2026-09-01T04:51:14.461012+00:00
source: agentmemory
session_id: 20260831_232740_5f9d43
importance: 5
confidence: 1
---
# Summary

The ollama-management skill was updated with macOS launchd instructions for starting Ollama via a user LaunchAgent and handling external-model-volume unavailability. The patch adds a concrete plist example, a startup pitfall, a safe fallback path, and verification commands.

## Facts
- skill_manage patched the skill 'ollama-management', replacing the heading '## Pitfalls' with a new '## macOS launchd Startup' section; the tool reported success with 1 replacement.
- The new section recommends a user LaunchAgent at ~/Library/LaunchAgents/com.davec.ollama-lan.plist with Label com.davec.ollama-lan and ProgramArguments /bin/bash /Users/davec/.ollama/start-ollama.sh.
- The plist sets EnvironmentVariables PATH to /usr/local/bin:/usr/bin:/bin, RunAtLoad true, KeepAlive true, ThrottleInterval 5, StandardOutPath /Users/davec/Library/Logs/ollama-lan.out.log, and StandardErrorPath /Users/davec/Library/Logs/ollama-lan.err.log; load it with launchctl load -w ~/Library/LaunchAgents/com.davec.ollama-lan.plist.
- It documents a pitfall where a startup wait loop for /Volumes/AI/ollama/.ollama/models/blobs can block startup and cause launchd to respawn a stuck job, leaving port 11434 down.
- The recommended fallback checks for /Volumes/AI/ollama/.ollama/models/blobs; if absent it warns, uses /Users/davec/.ollama/models, creates it with mkdir -p, and exports OLLAMA_MODELS before exec /usr/local/bin/ollama serve.
- Verification commands include launchctl list | grep -i ollama, lsof -iTCP:11434 -sTCP:LISTEN, ollama ps, and tail -n 40 ~/Library/Logs/ollama-lan.err.log.

## Concepts
- macOS launchd LaunchAgent
- launchctl load and KeepAlive
- Ollama server startup
- external volume fallback
- OLLAMA_MODELS_PATH and OLLAMA_MODELS
- SKILL.md documentation patch

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
