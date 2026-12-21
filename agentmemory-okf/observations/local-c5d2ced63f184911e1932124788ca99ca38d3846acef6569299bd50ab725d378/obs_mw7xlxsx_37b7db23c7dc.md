---
type: CommandRun
title: List SMB share contents via SSH
description: SSH to root@10.1.2.1, smbclient list //127.0.0.1/design
resource: agentmemory://observation/obs_mw7xlxsx_37b7db23c7dc
tags: ["SSH", "SMB/CIFS", "smbclient", "remote command execution", "network share", "commandrun"]
timestamp: 2026-11-08T14:32:39.006964+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 4
confidence: 1
---
# Summary

A terminal command used SSH to connect to a remote host at 10.1.2.1, then invoked smbclient to list the contents of a local SMB share at //127.0.0.1/design. The listing shows multiple directories and one zip file, confirming the SMB share is accessible and readable from the remote host.

## Facts
- SSH connected to root@10.1.2.1 using BatchMode=yes and ConnectTimeout=5
- smbclient accessed SMB share //127.0.0.1/design on the remote host with username davec
- Directory listing returned 6 entries: directories DXF, CNCCookbookDXFFiles, Parts; file Snap dust.zip (24040 bytes)
- Command completed successfully with exit code 0 and no error output

## Concepts
- SSH
- SMB/CIFS
- smbclient
- remote command execution
- network share

_Importance: 4 · Confidence: 1_
