---
type: CommandRun
title: SSH check xattr vs permissions on PVE music dirs
description: Ran via terminal tool on root@pve.local
resource: agentmemory://observation/obs_my213o1v_c1c3f61e8e37
tags: ["extended attributes (xattr)", "Linux file permissions", "sticky bit", "setgid directory", "SSH remote execution", "commandrun"]
timestamp: 2026-12-24T20:43:12.643103+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

A terminal command was executed over SSH to root@pve.local to compare extended attribute user.protected against filesystem permissions on directories under /alpha/media/itunes/Music/Media.localized. The result confirmed music directories are group-writable with setgid and mostly owned by plex:plex, with the top-level Music directory additionally carrying the sticky bit. This matters for understanding permission inheritance and access control on the Proxmox storage.

## Facts
- Tool: terminal, duration 846ms, status ok, no error
- Command: ssh root@pve.local 'find /alpha/media/itunes/Music/Media.localized -maxdepth 4 -type d ...' comparing user.protected xattr against stat permissions
- Output lists directories owned by plex:plex with setgid and sticky bits (drwsrwsr-t / drwxrwsr-x)
- Top-level /alpha/media/itunes/Music/Media.localized/Music has sticky bit (t); subsequent subdirs lack sticky bit
- All listed dirs match drwxrwsr-x plex plex except Music/ which is drwsrwsr-t plex plex

## Concepts
- extended attributes (xattr)
- Linux file permissions
- sticky bit
- setgid directory
- SSH remote execution

## Files
- `/alpha/media/itunes/Music/Media.localized`

_Importance: 5 · Confidence: 1_
