---
type: CommandRun
title: Blocked macOS system diagnostic command
description: mcp__desktop_commander__start_process rejected a sudo/launchctl/ARD inspection command
resource: agentmemory://observation/obs_mt7hn3zl_9d68eb88f9f7
tags: ["desktop-commander", "command restriction / sandbox policy", "macOS system administration", "launchctl", "ARD (Apple Remote Desktop) kickstart", "sudo passwordless check", "commandrun"]
timestamp: 2026-08-24T17:06:32.815213+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 4
confidence: 1
---
# Summary

The agent attempted to run a diagnostic shell command to verify sudo passwordless access, Screen Sharing launchd state, and the ARD kickstart utility on macOS. The desktop_commander tool blocked the entire command before execution, returning "Command not allowed," indicating a policy or sandbox restriction on arbitrary shell execution involving sudo and system administration binaries.

## Facts
- Tool mcp__desktop_commander__start_process was invoked with a shell command checking sudo passwordless status, Screen Sharing via launchctl, and ARD kickstart binary
- The command was rejected with error: Command not allowed
- No part of the command executed; the block occurred before execution
- Target paths included /System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart
- Environment is macOS (launchctl, ARDAgent.app, kickstart)

## Concepts
- desktop-commander
- command restriction / sandbox policy
- macOS system administration
- launchctl
- ARD (Apple Remote Desktop) kickstart
- sudo passwordless check

## Files
- `/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart`

_Importance: 4 · Confidence: 1_
