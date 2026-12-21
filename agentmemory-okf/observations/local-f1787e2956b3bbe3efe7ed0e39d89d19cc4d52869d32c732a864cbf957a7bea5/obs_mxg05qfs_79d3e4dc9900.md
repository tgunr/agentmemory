---
type: CommandRun
title: Inspect Samba Time Machine share and backup paths via SSH
description: Remote check on 10.1.2.1 for Samba config, /tank/private, and Time Machine sparsebundles
resource: agentmemory://observation/obs_mxg05qfs_79d3e4dc9900
tags: ["Samba smb.conf", "Time Machine", "sparsebundle", "SSH remote inspection", "NAS storage pools", "commandrun"]
timestamp: 2026-12-09T10:45:53.560163+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A remote SSH inspection confirmed the Samba [TimeMachine] share points to /tmpool/timemachine with davec as the only valid user and restrictive creation masks. The actual Time Machine backup is Mini.sparsebundle under /tmpool/timemachine, while /tank/private holds unrelated user data. This establishes where Time Machine backups live versus the general private storage pool.

## Facts
- SSH to root@10.1.2.1 with BatchMode succeeded (exit 0, ~31s duration).
- /etc/samba/smb.conf [TimeMachine] share: comment = "Time Machine Backups", path = /tmpool/timemachine, valid users = davec, writable = yes, browsable = yes, force create mode = 0000, force directory mode = 0000, create mask = 0640.
- /tank/private is owned by davec and contains AI, certs, ID, images, Pix directories, .DS_Store, and a root-only root-archive directory (drwx------ root root).
- /tmpool/timemachine contains many .com.apple.timemachine.supported-* marker files and Mini.sparsebundle.
- Mini.sparsebundle contains com.apple.TimeMachine.SnapshotHistory.plist, com.apple.TimeMachine.MachineID.plist, and com.apple.TimeMachine.Results.plist.
- No .sparsebundle files were found under /tank; Time Machine data lives under /tmpool/timemachine.

## Concepts
- Samba smb.conf
- Time Machine
- sparsebundle
- SSH remote inspection
- NAS storage pools

## Files
- `/etc/samba/smb.conf`
- `/tmpool/timemachine`
- `/tmpool/timemachine/Mini.sparsebundle`
- `/tmpool/timemachine/Mini.sparsebundle/com.apple.TimeMachine.SnapshotHistory.plist`
- `/tmpool/timemachine/Mini.sparsebundle/com.apple.TimeMachine.MachineID.plist`
- `/tmpool/timemachine/Mini.sparsebundle/com.apple.TimeMachine.Results.plist`
- `/tank/private`

_Importance: 5 · Confidence: 1_
