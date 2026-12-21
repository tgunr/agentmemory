---
type: CommandRun
title: SMB mount /Volumes/design permission denied for user, accessible via sudo
description: Terminal diagnostic of smbfs share access
resource: agentmemory://observation/obs_mw7xlbzf_5c6c51d10c76
tags: ["SMB mount", "smbfs", "file permissions", "commandrun"]
timestamp: 2026-11-08T14:32:10.729841+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

A terminal command diagnosed access to the SMB share /Volumes/design. The mount exists via smbfs, but the current user cannot list its contents due to permission denial, while sudo -n can read the directory, revealing entries like .DS_Store and .hermes-streamtest. This indicates a permission/ownership issue on the SMB mount rather than a missing mount.

## Facts
- /Volumes/design is mounted as smbfs at //davec@SAMBA/design
- Regular user ls returns "Permission denied" for /Volumes/design
- sudo -n ls succeeds, listing .DS_Store, .hermes-guishtest, .hermes-streamtest
- smbutil statshares output showed SHARE/ATTRIBUTE/TYPE/VALUE header but share details were truncated

## Concepts
- SMB mount
- smbfs
- file permissions

## Files
- `/Volumes/design`

_Importance: 5 · Confidence: 1_
