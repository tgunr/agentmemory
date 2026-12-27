---
type: FileRead
title: Read Samba share auto-mount script
description: macOS Bash script for mounting SMB shares from SAMBA
resource: agentmemory://observation/obs_mwa4yflk_6fa005723719
tags: ["Samba mounting", "macOS mount_smbfs", "Keychain password retrieval", "Shell script automation", "Spotlight indexing", "fileread"]
timestamp: 2026-11-10T03:33:51.604562+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 2
confidence: 1
---
# Summary

The script automates mounting predefined Samba shares on macOS by fetching credentials from Keychain and mounting each share under a /Volumes path. It waits for the SAMBA host to be reachable and handles existing or failed mounts. This is relevant for understanding user-specific network share automation and credential handling.

## Facts
- The script is a 98-line Bash file at /Users/davec/bin/mount-samba-shares.sh.
- It sets SERVER=SAMBA and USER=davec, while the header comment mentions pve.local.
- It retrieves the SMB password from macOS Keychain using security find-internet-password with the server and username.
- The share list includes ai, davec, alpha, beta, 3cl, www, mcp, zips, design, and projects.
- Mounts use mount_smbfs to /Volumes/MOUNT_NAME, waits for SAMBA with ping, skips already mounted volumes, and uses sudo for mount-point creation, ownership, and cleanup of failed mounts.
- The header comment says it also enables Spotlight indexing, but the shown code only mounts shares.

## Concepts
- Samba mounting
- macOS mount_smbfs
- Keychain password retrieval
- Shell script automation
- Spotlight indexing

## Files
- `/Users/davec/bin/mount-samba-shares.sh`

_Importance: 2 · Confidence: 1_
