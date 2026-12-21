---
type: CommandRun
title: SSH Time Machine backup pool inspection on PVE host
description: Remote status check of /tmpool/timemachine and ZFS tank on 10.1.2.1
resource: agentmemory://observation/obs_mxg0y062_ce4f6f9fd623
tags: ["Time Machine backup", "SSH remote execution", "Proxmox VE", "ZFS pool", "tmpool", "commandrun"]
timestamp: 2026-12-09T11:07:52.538354+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command was run against a Proxmox VE host at 10.1.2.1 to inspect Time Machine backup storage under /tmpool/timemachine and ZFS tank pool usage. The listing revealed numerous Apple Time Machine support marker files, but output was cut off before showing in-progress backups, locks, or pool details. The command completed successfully in about 42 seconds.

## Facts
- Terminal command ran with 120s timeout, completed in 41910ms, status ok, no error
- Local hostname: Mini.local; remote host: root@10.1.2.1 via SSH (BatchMode=yes, ConnectTimeout=8)
- /tmpool/timemachine/ contains multiple zero-byte .com.apple.timemachine.supported-<UUID> marker files owned by davec:users
- Command also probed for *.inprogress files, lock files, and ZFS tank pool status via zfs list and df -h /tank/backup /tank
- Output truncated by head -50; ZFS pool and in-progress/lock results not visible

## Concepts
- Time Machine backup
- SSH remote execution
- Proxmox VE
- ZFS pool
- tmpool

## Files
- `/tmpool/timemachine`
- `tank`

_Importance: 5 · Confidence: 1_
