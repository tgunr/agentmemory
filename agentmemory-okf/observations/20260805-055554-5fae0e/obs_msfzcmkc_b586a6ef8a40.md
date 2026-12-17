---
type: FileRead
title: Read macOS LaunchAgent configuration
description: Inspection of ai.hermes.webui-watchdog.plist
resource: agentmemory://observation/obs_msfzcmkc_b586a6ef8a40
tags: ["macOS LaunchAgent", "plist", "background process", "watchdog script", "fileread"]
timestamp: 2026-08-05T11:04:43.832777+00:00
source: agentmemory
session_id: 20260805_055554_5fae0e
importance: 3
confidence: 1
---
# Summary

The system read a macOS property list file used to configure a background watchdog process. This process monitors the Hermes web UI and runs every 5 minutes via a shell script.

## Facts
- The LaunchAgent label is ai.hermes.webui-watchdog
- It executes a bash script located at /Users/davec/.hermes/scripts/webui-watchdog.sh
- The agent runs at a StartInterval of 300 seconds (5 minutes)
- Logs are directed to /Users/davec/.hermes/logs/webui-watchdog-stdout.log and stderr.log

## Concepts
- macOS LaunchAgent
- plist
- background process
- watchdog script

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.webui-watchdog.plist`

_Importance: 3 · Confidence: 1_
