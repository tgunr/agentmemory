---
type: CommandRun
title: SSH command to load launchd agent and verify mounts on remote Mac
description: Executed on 192.168.88.128 as user davec
resource: agentmemory://observation/obs_mu73rem1_7a2aa3b1d2b9
tags: ["launchd", "launchctl bootstrap", "Samba mount", "SSH", "macOS", "symlink", "commandrun"]
timestamp: 2026-09-18T15:17:40.920027+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 5
confidence: 1
---
# Summary

An SSH command was run on a remote macOS machine to symlink a Samba-mounted sources directory, reload a launchd agent responsible for mounting Samba shares, and verify the mount state. The agent loaded successfully and 57 volumes are mounted, but the expected hermes-knowledge/skills directory is absent from the symlinked path, suggesting the knowledge repository may not be synced or mounted yet.

## Facts
- SSH connected to 192.168.88.128 as davec; host key added to known_hosts
- Symlink created: ~/sources -> /Volumes/alpha/sources
- Existing launchd agent com.user.mount-samba-shares was booted out and re-bootstrapped via launchctl
- Launchd agent loaded successfully ("agent loaded" printed)
- mount | grep -c "/Volumes/" returned 57 mounted volumes
- Directory /Users/davec/sources/hermes-knowledge/skills does not exist
- Command required user approval because it restarts launchd agents

## Concepts
- launchd
- launchctl bootstrap
- Samba mount
- SSH
- macOS
- symlink

## Files
- `~/Library/LaunchAgents/com.user.mount-samba-shares.plist`
- `/Volumes/alpha/sources`
- `~/sources`

_Importance: 5 · Confidence: 1_
