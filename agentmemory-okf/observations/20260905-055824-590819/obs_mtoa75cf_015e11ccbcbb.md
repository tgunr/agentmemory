---
type: CommandRun
title: Diagnose Ollama install, logs dir, and launchd agent state
description: Checked Ollama binary, log location, and com.davec.ollama-lan LaunchAgent status
resource: agentmemory://observation/obs_mtoa75cf_015e11ccbcbb
tags: ["Ollama", "launchd LaunchAgent", "macOS launchctl print", "service diagnostics", "commandrun"]
timestamp: 2026-09-05T11:10:15.756526+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 4
confidence: 1
---
# Summary

The command gathered state about a local Ollama installation: binary at /usr/local/bin/ollama (client 0.32.14), a logs directory on /Volumes/AI/ollama/.ollama/logs, and a LaunchAgent com.davec.ollama-lan that runs /Users/davec/.ollama/start-ollama.sh. The LaunchAgent is installed but shows active count 0 and spawn scheduled, and the CLI cannot connect to a running Ollama instance, indicating the service is not currently serving requests.

## Facts
- Log directory /Volumes/AI/ollama/.ollama/logs exists (drwx------, davec:staff), last modified Aug 27 05:56
- Ollama binary located at /usr/local/bin/ollama
- `ollama --version` reported client version 0.32.14 and "Warning: could not connect to a running Ollama instance"
- LaunchAgent gui/501/com.davec.ollama-lan exists at /Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist
- LaunchAgent state is "spawn scheduled", active count = 0, type = LaunchAgent, domain gui/501
- LaunchAgent program is /bin/bash running /Users/davec/.ollama/start-ollama.sh
- stdout path = /Users/davec/Library/Logs/ollama-lan.out.log; stderr path = /Users/davec/Library/Logs/ollama-lan.err.log
- LaunchAgent environment PATH = /usr/local/bin:/usr/bin:/bin, XPC_SERVICE_NAME = com.davec.ollama-lan, OSLogRateLimit = 64
- No Ollama server is currently running despite the LaunchAgent being installed

## Concepts
- Ollama
- launchd LaunchAgent
- macOS launchctl print
- service diagnostics

## Files
- `/usr/local/bin/ollama`
- `/Volumes/AI/ollama/.ollama/logs`
- `/Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist`
- `/Users/davec/.ollama/start-ollama.sh`
- `/Users/davec/Library/Logs/ollama-lan.out.log`
- `/Users/davec/Library/Logs/ollama-lan.err.log`

_Importance: 4 · Confidence: 1_
