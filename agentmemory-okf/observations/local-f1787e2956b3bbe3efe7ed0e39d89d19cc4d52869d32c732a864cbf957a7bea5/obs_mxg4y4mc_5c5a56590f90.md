---
type: CommandRun
title: SSH remote check of SMB sparsebundle locks and rsync progress
description: Executed on root@10.1.2.1; rsync at 24% (~110GB, ~210MB/s)
resource: agentmemory://observation/obs_mxg4y4mc_5c5a56590f90
tags: ["SSH remote execution", "SMB/CIFS status monitoring", "rsync progress monitoring", "sparsebundle Time Machine backups", "commandrun"]
timestamp: 2026-12-09T12:59:56.772155+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

An SSH command was executed on remote host 10.1.2.1 to check for active SMB locks on sparsebundle files and monitor rsync progress. Results show no SMB locks on Time Machine sparsebundle images, while an rsync operation is approximately 24% complete transferring around 110 GB at over 200 MB/s.

## Facts
- Ran ssh -o BatchMode=yes root@10.1.2.1 with a compound command checking smbstatus locks and rsync log
- smbstatus --locks returned 0 matches for iMacM1.sparsebundle
- No active SMB locks found for pro.sparsebundle, iMacM1.sparsebundle, or Mini.sparsebundle
- RSYNC progress from /root/rsync-imacm1.log: ~24% complete, 110.6–110.9 GB transferred, 208.96–244.44 MB/s
- rsync log shows xfr#419–420, to-chk=2908/3330 remaining
- Exit code 0, duration 48023 ms (~48 seconds)

## Concepts
- SSH remote execution
- SMB/CIFS status monitoring
- rsync progress monitoring
- sparsebundle Time Machine backups

## Files
- `/root/rsync-imacm1.log`

_Importance: 4 · Confidence: 1_
