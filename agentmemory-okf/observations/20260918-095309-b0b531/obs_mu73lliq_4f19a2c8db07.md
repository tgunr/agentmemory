---
type: CommandRun
title: Inspected Samba auto-mount LaunchAgent and mount script
description: User ran cat/head to view com.user.mount-samba-shares.plist and the referenced shell script
resource: agentmemory://observation/obs_mu73lliq_4f19a2c8db07
tags: ["launchd", "LaunchAgent", "Samba auto-mount", "mount_smbfs", "macOS keychain", "plist", "commandrun"]
timestamp: 2026-09-18T15:13:09.937003+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 5
confidence: 1
---
# Summary

The user inspected a macOS LaunchAgent that auto-mounts Samba shares every 5 minutes and at load. The plist references a bash script that fetches credentials from the keychain and mounts ten shares from server SAMBA using mount_smbfs, with logging to the user's Library/Logs directory. This reveals the user's local filesystem automation and network share setup.

## Facts
- LaunchAgent plist at ~/Library/LaunchAgents/com.user.mount-samba-shares.plist with Label com.user.mount-samba-shares
- ProgramArguments runs /Users/davec/bin/mount-samba-shares.sh with RunAtLoad true and StartInterval 300 seconds
- Logs go to /Users/davec/Library/Logs/mount-samba-shares.log and mount-samba-shares.error.log
- Mount script targets server SAMBA (pve.local) as user davec, retrieving password via security find-internet-password from keychain
- Shares mounted: ai, davec, alpha, beta, 3cl, www, mcp, zips, design, projects under /Volumes
- Script uses mount_smbfs and checks mount status before attempting to mount; creates mount points with sudo mkdir/chown if missing

## Concepts
- launchd
- LaunchAgent
- Samba auto-mount
- mount_smbfs
- macOS keychain
- plist

## Files
- `~/Library/LaunchAgents/com.user.mount-samba-shares.plist`
- `/Users/davec/bin/mount-samba-shares.sh`
- `/Users/davec/Library/Logs/mount-samba-shares.log`
- `/Users/davec/Library/Logs/mount-samba-shares.error.log`

_Importance: 5 · Confidence: 1_
