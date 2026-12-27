---
type: CommandRun
title: launchctl hermes gateway labels check
description: Verifying Hermes-related launch agents and plist files on macOS
resource: agentmemory://observation/obs_mtd7uwtw_2be852bcbaf6
tags: ["launchctl", "LaunchAgents", "macOS launchd", "hermes gateway", "commandrun"]
timestamp: 2026-08-28T17:19:17.682161+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect Hermes-related launchd services and LaunchAgent plist files. Multiple hermes services are registered, with the gateway process (PID 55515) having exited with status 143, suggesting it was terminated. All expected plist files are present in the user's LaunchAgents directory.

## Facts
- Running hermes launchctl labels: ai.hermes.webui-watchdog, ai.hermes.webui (PID 1292), com.davec.hermes.gitautocommit, ai.hermes.gateway (PID 55515, exit 143), application.com.nousresearch.hermes.696631759.696652912 (PID 71551)
- Plist files in ~/Library/LaunchAgents/: ai.hermes.gateway-ollama.plist, ai.hermes.gateway.plist, ai.hermes.webui-watchdog.plist, ai.hermes.webui.plist, com.davec.hermes.gitautocommit.plist
- ai.hermes.gateway process shows exit status 143 (terminated by SIGTERM)
- Command exit code was 0 with no errors

## Concepts
- launchctl
- LaunchAgents
- macOS launchd
- hermes gateway

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`
- `~/Library/LaunchAgents/ai.hermes.gateway-ollama.plist`
- `~/Library/LaunchAgents/ai.hermes.webui.plist`
- `~/Library/LaunchAgents/ai.hermes.webui-watchdog.plist`
- `~/Library/LaunchAgents/com.davec.hermes.gitautocommit.plist`

_Importance: 4 · Confidence: 1_
