---
type: CommandRun
title: SSH reconnaissance of remote host startup configuration
description: Connected via SSH to 192.168.88.128 as davec and inspected startup scripts and LaunchAgents
resource: agentmemory://observation/obs_mu73jcss_2a3f92c222e7
tags: ["SSH remote command execution", "macOS LaunchAgents", "startup scripts enumeration", "commandrun"]
timestamp: 2026-09-18T15:11:25.320134+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 3
confidence: 1
---
# Summary

Ran an SSH command against 192.168.88.128 to enumerate the remote user's startup scripts and LaunchAgents. The startup scripts directory exists but contains no mount-related entries. The LaunchAgents directory is populated with several third-party macOS agents, indicating common desktop applications are set to auto-start. This was a read-only discovery operation with no system changes.

## Facts
- SSH connected to 192.168.88.128 as user davec using BatchMode; ED25519 host key added to known_hosts
- Remote directory ~/.startup/scripts exists on the target host
- No lines containing "mount" were found in ~/.startup/scripts (grep returned empty)
- ~/Library/LaunchAgents contains plist agents for Dropbox, JetBrains (AppCode, Toolbox), Nextcloud, Pieces OS, Rewind, and multiple Setapp agents
- Command exit code was 0 with no errors

## Concepts
- SSH remote command execution
- macOS LaunchAgents
- startup scripts enumeration

## Files
- `~/.startup/scripts`
- `~/Library/LaunchAgents`

_Importance: 3 · Confidence: 1_
