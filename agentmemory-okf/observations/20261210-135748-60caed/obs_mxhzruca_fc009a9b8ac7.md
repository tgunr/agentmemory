---
type: CommandRun
title: SSH check confirms projects-2 volume absent on mini.local
description: Terminal search for projects-2 share on local volumes and mini.local via SSH
resource: agentmemory://observation/obs_mxhzruca_fc009a9b8ac7
tags: ["Samba share mount", "macOS /Volumes", "SSH remote volume inspection", "commandrun"]
timestamp: 2026-12-10T20:10:37.786722+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command to locate a projects-2 share, checking local mount points and config files before SSHing into mini.local. The result confirmed /Volumes/projects-2 is absent on mini.local, while a projects directory does exist there. This indicates the target Samba share is not mounted or is named differently on the remote host.

## Facts
- Command searched local /Volumes, ~/bin/mount-samba-shares.sh, and /etc/fstab for "projects-2", then SSH'd to mini.local
- /Volumes/projects-2 does not exist on mini.local ("No such file or directory")
- mini.local /Volumes contains: 3cl, 4TB, Backups of Mini, Macintosh HD, Time Machine, ai, alpha, beta, com.apple.TimeMachine.localsnapshots, davec, design, mcp, projects, www, zips
- A projects directory exists on mini.local but projects-2 does not
- Command duration 882ms, exit code 0, status ok

## Concepts
- Samba share mount
- macOS /Volumes
- SSH remote volume inspection

## Files
- `~/bin/mount-samba-shares.sh`
- `/etc/fstab`

_Importance: 4 · Confidence: 1_
