---
type: CommandRun
title: Remote quota probe on /mnt/data1 succeeded
description: SSH chain to 10.1.2.1 and syncoid.polymicro.net to test filesystem capacity.
resource: agentmemory://observation/obs_mw53fjfv_82d36b09c684
tags: ["SSH remote command execution", "filesystem capacity probe", "df disk usage", "smart approval", "commandrun"]
timestamp: 2026-11-06T14:52:19.624751+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 3
confidence: 1
---
# Summary

A remote filesystem capacity probe was run over SSH to verify that /mnt/data1 can accept writes. The 1 MiB probe was created and deleted successfully, and df showed ample free space with no capacity issue.

## Facts
- Executed nested SSH commands from local host to root@10.1.2.1, then to root@syncoid.polymicro.net using BatchMode=yes and an SSH key.
- Wrote and removed a 1 MiB zero-filled probe at /mnt/data1/data/.quota-probe; transfer completed successfully with 1048576 bytes in about 0.001428 seconds, roughly 734188950 bytes/sec.
- df -h /mnt/data1 showed data1 filesystem 39G size, 96K used, 39G available, 0% capacity, mounted at /mnt/data1.
- Command exited with code 0; it was flagged for delete in root path and auto-approved by smart approval.

## Concepts
- SSH remote command execution
- filesystem capacity probe
- df disk usage
- smart approval

## Files
- `/mnt/data1`
- `/mnt/data1/data/.quota-probe`

_Importance: 3 · Confidence: 1_
