---
type: CommandRun
title: Inspect Hermes background processes and logs
description: Checking running launchctl services and log files for Hermes webui
resource: agentmemory://observation/obs_mufc6pwm_b5861f773aa7
tags: ["launchctl", "process management", "Hermes services", "macOS logging", "commandrun"]
timestamp: 2026-09-24T09:35:41.729040+00:00
source: agentmemory
session_id: 20260922_110052_a3f553
importance: 3
confidence: 0.9
---
# Summary

The user executed a command to list active Hermes-related services via launchctl and inspect recent logs. While several core services are running, no recent log entries were found in the expected directories.

## Facts
- Detected running processes: ai.hermes.webui-watchdog, ai.hermes.webui, com.davec.hermes.gitautocommit, ai.hermes.gateway, ai.hermes.basic-memory-obsidian-backfill, and application.com.nousresearch.hermes.
- Log files in ~/Library/Logs/ai.hermes.webui*.log and ~/Library/Logs/Hermes/webui*.log returned no output (empty).

## Concepts
- launchctl
- process management
- Hermes services
- macOS logging

## Files
- `~/Library/Logs/ai.hermes.webui*.log`
- `~/Library/Logs/Hermes/webui*.log`

_Importance: 3 · Confidence: 0.9_
