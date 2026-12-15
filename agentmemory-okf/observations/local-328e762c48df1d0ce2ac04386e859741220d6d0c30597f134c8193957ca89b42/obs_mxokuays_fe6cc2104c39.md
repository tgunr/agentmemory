---
type: CommandRun
title: Inspect loaded macOS launch agents
description: Checking system background processes and external supervisor
resource: agentmemory://observation/obs_mxokuays_fe6cc2104c39
tags: ["macOS launchd", "launchctl", "process monitoring", "background agents", "commandrun"]
timestamp: 2026-12-15T10:47:01.636537+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 3
confidence: 1
---
# Summary

The user ran a diagnostic command to list active macOS launch agents and check for the existence of an "external-supervisor" process. This was done to establish a baseline of running background services and verify if a specific supervisor process is currently active.

## Facts
- Command executed: launchctl list, pgrep -af "external-supervisor"
- A snapshot of launch agents was saved to /tmp/launchagents-before.txt
- The process "external-supervisor" was not found via pgrep
- Identified several user agents including ai.hermes.webui and ai.hermes.webui-watchdog

## Concepts
- macOS launchd
- launchctl
- process monitoring
- background agents

## Files
- `/tmp/launchagents-before.txt`

_Importance: 3 · Confidence: 1_
