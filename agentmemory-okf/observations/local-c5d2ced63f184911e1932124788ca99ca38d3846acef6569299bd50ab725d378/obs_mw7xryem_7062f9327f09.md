---
type: CommandRun
title: Client mount missing files that exist on server
description: Tested deletion of files in .hermes-streamtest; local mount empty/missing, SSH shows files present
resource: agentmemory://observation/obs_mw7xryem_7062f9327f09
tags: ["NFS mount visibility", "client-server filesystem inconsistency", "rm operation", "commandrun"]
timestamp: 2026-11-08T14:37:19.719739+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

The command attempted to remove two test files from a locally mounted volume, but the mount point or directory is absent on the client, causing both rm operations to fail. The same directory is reachable via SSH on the remote server and still contains both files, indicating a client-side mount visibility or synchronization gap rather than actual file absence.

## Facts
- Local path /Volumes/design/.hermes-streamtest does not exist; ls and rm both return "No such file or directory" with exit=1
- Server 10.1.2.1 path /beta/design/.hermes-streamtest exists and contains a_plain.txt (3 bytes) and b_withattr.txt (6148 bytes), owned by davec:davec
- Command was flagged as "delete in root path" and auto-approved by smart approval
- SSH connection used BatchMode=yes with ConnectTimeout=5 and timeout 20 wrapper

## Concepts
- NFS mount visibility
- client-server filesystem inconsistency
- rm operation

## Files
- `/Volumes/design/.hermes-streamtest/a_plain.txt`
- `/Volumes/design/.hermes-streamtest/b_withattr.txt`
- `/beta/design/.hermes-streamtest`

_Importance: 5 · Confidence: 1_
