---
type: CommandRun
title: Remote Samba configuration inspection via SSH
description: Checking veto files and delete veto files settings on 10.1.2.1
resource: agentmemory://observation/obs_mw7wqxsm_8a3518cf19e8
tags: ["Samba configuration", "veto files", "smb.conf", "testparm", "commandrun"]
timestamp: 2026-11-08T14:08:32.654870+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 4
confidence: 1
---
# Summary

The agent attempted to audit Samba veto file configurations on a remote machine. While the specific parameter queries failed with an error, the global view confirmed that /.DS_Store/ is currently being vetoed.

## Facts
- Executed testparm via SSH to inspect smb.conf parameters
- The 'veto files' parameter returned an ERROR: You must specify both a machine name and an IP address
- The 'delete veto files' parameter also returned an error
- The 'global view' successfully loaded /etc/samba/smb.conf
- The active 'veto files' setting is /.DS_Store/
- Shell errors observed: 'getcwd: cannot access parent directories' on the remote host

## Concepts
- Samba configuration
- veto files
- smb.conf
- testparm

## Files
- `/etc/samba/smb.conf`

_Importance: 4 · Confidence: 1_
