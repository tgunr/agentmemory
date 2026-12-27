---
type: CommandRun
title: Tested file permissions locally and via SSH on media share
description: Created probe file/dir locally and remotely to compare ownership and mode
resource: agentmemory://observation/obs_my23qypt_85d59aae2101
tags: ["file permissions", "SSH remote stat", "SMB share permission mapping", "ownership and mode comparison", "commandrun"]
timestamp: 2026-12-24T21:57:18.785808+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

A terminal command tested how file and directory permissions appear on a local macOS volume versus how they are seen remotely over SSH on a Proxmox host (pve.local). The local mount shows restrictive owner-only modes (700), while the remote stat via SSH reports group/world-readable modes (664 file, 775 directory) owned by davec:davec. This reveals a permission mapping difference between the local client and the remote server for the same underlying share.

## Facts
- Command created .hermes_ownprobe and .hermes_dirprobe in /Volumes/alpha/media/itunes/Music/Media.localized, then used SSH to stat the same paths on pve.local
- Local file: -rwx------ davec staff; local directory: drwx------ davec staff
- Remote via SSH root@pve.local: file davec:davec -rw-rw-r--; directory davec:davec drwxrwxr-x
- Command exit code 0, duration 1629ms, status ok; auto-approved after recursive delete flag
- Test artifacts were removed with rm -rf after stat completed

## Concepts
- file permissions
- SSH remote stat
- SMB share permission mapping
- ownership and mode comparison

## Files
- `/Volumes/alpha/media/itunes/Music/Media.localized/.hermes_ownprobe`
- `/Volumes/alpha/media/itunes/Music/Media.localized/.hermes_dirprobe`
- `/alpha/media/itunes/Music/Media.localized/.hermes_ownprobe`
- `/alpha/media/itunes/Music/Media.localized/.hermes_dirprobe`

_Importance: 5 · Confidence: 1_
