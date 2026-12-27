---
type: CommandRun
title: Inspected ollama-lan LaunchAgent status
description: Verified macOS LaunchAgent plist and launchctl state for user davec
resource: agentmemory://observation/obs_mwa70mn2_eb8eec36aa50
tags: ["macOS LaunchAgent", "launchctl", "ollama", "commandrun"]
timestamp: 2026-11-10T04:31:33.276044+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect the com.davec.ollama-lan LaunchAgent via PlistBuddy and launchctl. Confirmed the service is running under user davec's Aqua domain, executing the ollama start script with HF_HOME set to an external volume.

## Facts
- Plist label: com.davec.ollama-lan at ~/Library/LaunchAgents/com.davec.ollama-lan.plist, ProcessType: Interactive
- User: davec (uid=501, gid=20), launch domain: Aqua
- Service gui/501/com.davec.ollama-lan state: running, type: LaunchAgent
- Program: /bin/bash /Users/davec/.ollama/start-ollama.sh
- Stdout log: /Users/davec/Library/Logs/ollama-lan.out.log; stderr log: /Users/davec/Library/Logs/ollama-lan.err.log
- Environment includes HF_HOME => /Volumes/AI/cache/huggingface (HF_TOKEN empty)

## Concepts
- macOS LaunchAgent
- launchctl
- ollama

## Files
- `~/Library/LaunchAgents/com.davec.ollama-lan.plist`
- `/Users/davec/.ollama/start-ollama.sh`
- `/Users/davec/Library/Logs/ollama-lan.out.log`
- `/Users/davec/Library/Logs/ollama-lan.err.log`

_Importance: 5 · Confidence: 1_
