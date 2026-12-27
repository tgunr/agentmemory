---
type: CommandRun
title: Verified active ZFS receive pipeline on remote host
description: SSH chain through pve.root to syncoid.polymicro.net
resource: agentmemory://observation/obs_mvdx35il_ae1a929c2fa1
tags: ["ZFS replication", "zfs receive", "mbuffer", "lzop compression", "SSH jump host", "commandrun"]
timestamp: 2026-10-18T14:24:57.255857+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

Executed a remote process check via nested SSH to confirm whether a ZFS receive stream was active on syncoid.polymicro.net. The output shows an active pipeline where mbuffer buffers incoming data, lzop decompresses it, and zfs receives it into dataset data1/sources with force rollback. This indicates an ongoing ZFS replication/sync operation using compression and buffering.

## Facts
- Command used SSH jump host pve.root to reach root@syncoid.polymicro.net with key /root/.ssh/id_rsa.pve.root
- Found running pipeline: mbuffer -q -s 128k -m 16M | lzop -dfc | zfs receive -s -F 'data1/sources'
- PID 9089 is mbuffer, PID 9091 is zfs receive, both started at 07:12
- zfs receive flags are -s (synchronous) and -F (force rollback) targeting dataset data1/sources
- Command completed with exit code 0 and no errors

## Concepts
- ZFS replication
- zfs receive
- mbuffer
- lzop compression
- SSH jump host

## Files
- `/root/.ssh/id_rsa.pve.root`

_Importance: 4 · Confidence: 1_
