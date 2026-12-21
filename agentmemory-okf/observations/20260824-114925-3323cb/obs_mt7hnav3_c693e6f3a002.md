---
type: CommandRun
title: Blocked macOS screen sharing service check
description: mcp__desktop_commander__start_process rejected launchctl/pgrep/sudo command
resource: agentmemory://observation/obs_mt7hnav3_c693e6f3a002
tags: ["macOS launchctl service discovery", "sandbox command restriction", "screen sharing service detection", "commandrun"]
timestamp: 2026-08-24T17:06:41.725168+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 4
confidence: 1
---
# Summary

The agent attempted to run a shell command to inspect whether macOS screen sharing services (screensharingd, ARDAgent, RemoteManagement) were running and to check passwordless sudo access. The desktop_commander tool blocked the command with "Command not allowed," preventing the service and privilege discovery. This indicates sandbox restrictions on process/service inspection and privilege escalation checks.

## Facts
- Tool: mcp__desktop_commander__start_process
- Command attempted: check macOS launchd for screensharing/RemoteManagement/ARDAgent, pgrep for screensharingd/ARDAgent, and sudo -n -l
- Result: Error "Command not allowed" - command rejected by sandbox policy
- Intent: Detect active screen sharing/Remote Management services and passwordless sudo access

## Concepts
- macOS launchctl service discovery
- sandbox command restriction
- screen sharing service detection

_Importance: 4 · Confidence: 1_
