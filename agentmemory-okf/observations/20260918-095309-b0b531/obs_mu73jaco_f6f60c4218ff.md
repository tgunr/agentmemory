---
type: CommandRun
title: SMB mount configuration discovery
description: Terminal command checking Samba share mounts on macOS
resource: agentmemory://observation/obs_mu73jaco_f6f60c4218ff
tags: ["SMB mounting", "LaunchAgent", "macOS startup", "Samba shares", "commandrun"]
timestamp: 2026-09-18T15:11:22.146078+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 5
confidence: 1
---
# Summary

A discovery command was run to find SMB/Samba mount configuration on a macOS system. It revealed that ~/sources is a symlink to /Volumes/alpha/sources and that a LaunchAgent named com.user.mount-samba-shares.plist exists, suggesting automated Samba share mounting at startup. No relevant mount commands were found in ~/.startup.

## Facts
- Symlink: /Users/davec/sources -> /Volumes/alpha/sources
- LaunchAgent found: com.user.mount-samba-shares.plist in ~/Library/LaunchAgents
- No matching mount_smbfs/osascript/open smb lines found in ~/.startup
- Command exit code: 0

## Concepts
- SMB mounting
- LaunchAgent
- macOS startup
- Samba shares

## Files
- `/Users/davec/sources`
- `/Volumes/alpha/sources`
- `~/.startup`
- `~/Library/LaunchAgents/com.user.mount-samba-shares.plist`

_Importance: 5 · Confidence: 1_
