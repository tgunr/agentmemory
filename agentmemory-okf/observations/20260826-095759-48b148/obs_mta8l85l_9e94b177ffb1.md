---
type: CommandRun
title: Ollama launchd GUI job discovered via launchctl scan
description: Scanned loaded GUI user jobs for ollama references
resource: agentmemory://observation/obs_mta8l85l_9e94b177ffb1
tags: ["launchd", "launchctl", "macOS launch agent", "Ollama desktop app", "commandrun"]
timestamp: 2026-08-26T15:16:26.885923+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 4
confidence: 1
---
# Summary

A shell command scanned all loaded GUI user launchd jobs for references to ollama. It discovered one job, com.ollama.ollama, owned by user 501, associated with the Electron Ollama app bundle com.electron.ollama. The job exists but is currently not running.

## Facts
- Command used launchctl list and launchctl print to find GUI jobs referencing ollama
- Found job: com.ollama.ollama for user 501 (gui/501/com.ollama.ollama)
- Job state: not running; parent bundle identifier: com.electron.ollama
- Signing identifier: com.electron.ollama; XPC_SERVICE_NAME: com.ollama.ollama
- Path submitted by smd.108; PATH environment: /usr/bin:/bin:/usr/sbin:/sbin

## Concepts
- launchd
- launchctl
- macOS launch agent
- Ollama desktop app

_Importance: 4 · Confidence: 1_
