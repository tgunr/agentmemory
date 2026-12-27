---
type: CommandRun
title: Checked macOS screen sharing and Remote Management services
description: Ran launchctl list and pgrep via mcp__desktop_commander__start_process (PID 99344)
resource: agentmemory://observation/obs_mt7hngx6_5bdf03f84e88
tags: ["macOS launchctl service inspection", "screen sharing agent (screensharingd)", "Apple Remote Management / ARDAgent", "pgrep process lookup", "commandrun"]
timestamp: 2026-08-24T17:06:49.576750+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 2
confidence: 1
---
# Summary

A diagnostic shell command was launched to inspect whether macOS screen sharing and Apple Remote Management agents are loaded and running. launchctl shows several screensharing-related services and RemoteManagementAgent are registered, but pgrep found no active screensharingd or ARDAgent processes, indicating the services are loaded but not currently running.

## Facts
- Command: launchctl list 2>/dev/null | grep -iE 'screensharing|RemoteManagement|ARDAgent'; echo '---'; pgrep -lf 'screensharingd|ARDAgent'
- Shell used: /bin/zsh, timeout: 30000ms, process PID: 99344
- launchctl output listed com.apple.screensharing.agent, com.apple.screensharing.menuextra, com.apple.RemoteManagementAgent (exit -9), com.apple.screensharing.MessagesAgent
- pgrep returned no matching processes (empty after '---')

## Concepts
- macOS launchctl service inspection
- screen sharing agent (screensharingd)
- Apple Remote Management / ARDAgent
- pgrep process lookup

_Importance: 2 · Confidence: 1_
