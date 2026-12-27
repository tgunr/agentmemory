---
type: CommandRun
title: Time Machine status check on two Mac clients and SMB server lock inspection
description: Checked backup state on pro.local and imacm1.local plus sparsebundle locks on 10.1.2.1
resource: agentmemory://observation/obs_mxg604t2_d90f56e8b46a
tags: ["Time Machine backup", "SMB sparsebundle locks", "stale lock detection", "commandrun"]
timestamp: 2026-12-09T13:29:29.942467+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

Queried Time Machine status on pro.local and imacm1.local; both show Running=0 and no mounted TimeMachine2 volumes, indicating no active backup. However, the SMB server at 10.1.2.1 reports active locks on sparsebundle band files and metadata, suggesting either stale locks or a backup state not captured by tmutil.

## Facts
- pro.local: tmutil Running=0, Percent=-1, no TimeMachine2 mounts (0)
- imacm1.local: tmutil Running=0, Percent=-1, no TimeMachine2 mounts (0)
- Both clients report Time Machine is NOT currently running
- Server 10.1.2.1 smbstatus --locks shows active locks on sparsebundle contents: numerous band files, Info.plist (3), MachineID.plist (4), lock (1), token (2)
- Active SMB locks exist on the server while clients report no backup in progress — possible stale locks or in-progress backup not reflected by tmutil

## Concepts
- Time Machine backup
- SMB sparsebundle locks
- stale lock detection

_Importance: 5 · Confidence: 1_
