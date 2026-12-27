---
type: CommandRun
title: syncoid ZFS replication failures in alpha/sources log
description: Ran ssh pve.root tail of /var/log/syncoid/alpha/sources.log from workspace pveroot
resource: agentmemory://observation/obs_mvdx1dok_d055b29f97c1
tags: ["ZFS replication", "syncoid", "zfs send / zfs receive", "broken pipe", "incremental snapshot", "mbuffer", "lzop compression", "commandrun"]
timestamp: 2026-10-18T14:23:34.525924+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

The command tailed the syncoid source log on pve.root and revealed repeated ZFS replication failures for dataset alpha/sources. Multiple incremental and resumed zfs send operations to root@syncoid.polymicro.net:data1/sources failed due to missing initial snapshots, mbuffer broken pipe errors, and lzop ioctl errors, interrupting transfers of hundreds of gigabytes. The SSH/tail command itself succeeded, but the logged replication jobs did not.

## Facts
- Command: ssh pve.root 'tail -20 /var/log/syncoid/alpha/sources.log 2>/dev/null', exit code 0
- CRITICAL ERROR: initial send snapshot alpha/sources@autosnap_2026-10-17_22:00:20_hourly no longer exists; zfs send failed: 256
- Incremental send ~502.7 GB alpha/sources@autosnap_2026-05-31_04:03:29_daily → syncoid_pve_2026-10-18_10:32:56-GMT00:00 to root@syncoid.polymicro.net:data1/sources failed: 65280
- Resumed interrupted send ~427.1 GB remaining alpha/sources → data1/sources failed: 65280
- mbuffer errors: Broken pipe writing to stdout at offsets; HOME environment variable not set
- lzop error: Inappropriate ioctl for device: <stdin>
- Warning: --exclude option deprecated, use --exclude-datasets instead
- SSH identity /root/.ssh/id_rsa.pve.root; target root@syncoid.polymicro.net

## Concepts
- ZFS replication
- syncoid
- zfs send / zfs receive
- broken pipe
- incremental snapshot
- mbuffer
- lzop compression

## Files
- `/var/log/syncoid/alpha/sources.log`

_Importance: 5 · Confidence: 1_
