---
type: CommandRun
title: Investigated SMBFS mounts and missing design/beta volumes
description: macOS terminal diagnostics for SMB share availability
resource: agentmemory://observation/obs_mw7xtask_e2051c9b0144
tags: ["SMBFS mount", "smbfs reconnect", "macOS volume mount", "dmesg kernel logs", "sandbox denial", "commandrun"]
timestamp: 2026-11-08T14:38:22.433332+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic command to check SMBFS mounts and the existence of /Volumes/design and /Volumes/beta. One SMBFS mount is active, but neither target volume is mounted. Kernel logs show SMB connection id 1 is in a reconnecting state, suggesting the expected shares may not be available or mounted yet. Unrelated sandbox denial messages for Time Machine backups also appeared in dmesg.

## Facts
- mount | grep -c smbfs returned 1, indicating one active SMBFS mount
- /Volumes/design does not exist (No such file or directory)
- /Volumes/beta does not exist (No such file or directory)
- dmesg shows smbfs reconnection activity: "id 1 start reconnect" and "smb_iod_start_reconnect: id 1 start reconnect"
- Kernel logs contain sandbox denials for Time Machine backup disk-space queries from tccd and SystemUIServer

## Concepts
- SMBFS mount
- smbfs reconnect
- macOS volume mount
- dmesg kernel logs
- sandbox denial

## Files
- `/Volumes/design`
- `/Volumes/beta`

_Importance: 5 · Confidence: 1_
