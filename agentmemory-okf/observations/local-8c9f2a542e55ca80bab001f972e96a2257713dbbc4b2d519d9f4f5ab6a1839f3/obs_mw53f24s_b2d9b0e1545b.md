---
type: CommandRun
title: Remote ZFS snapshot listing via nested SSH
description: SSH through root@10.1.2.1 to syncoid.polymicro.net using key /root/.ssh/id_rsa.pve.root
resource: agentmemory://observation/obs_mw53f24s_b2d9b0e1545b
tags: ["ZFS snapshots", "SSH bastion / nested SSH", "syncoid ZFS replication", "commandrun"]
timestamp: 2026-11-06T14:51:57.193088+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 4
confidence: 1
---
# Summary

A nested SSH command verified ZFS snapshots on remote host syncoid.polymicro.net via bastion 10.1.2.1. The command listed recent snapshots across four datasets under data1, showing autosnap and syncoid-created snapshots ranging from August 2022 to November 2026, all reporting 0B used. Exit code 0 indicates successful retrieval of the snapshot list.

## Facts
- Command ran nested SSH: outer host 10.1.2.1, inner target syncoid.polymicro.net, identity key /root/.ssh/id_rsa.pve.root
- Executed zfs list -t snapshot -o name,used,creation -s creation -r data1 on the inner host
- Snapshots span datasets data1/home, data1/sources, data1/data, data1/repository
- Snapshot range: oldest 2022-08-13, newest 2026-11-06
- Snapshot types include autosnap_hourly, autosnap_daily, autosnap_yearly, syncoid_pve, syncoid_offsite_pve
- All snapshots report 0B used; exit code 0, no error

## Concepts
- ZFS snapshots
- SSH bastion / nested SSH
- syncoid ZFS replication

_Importance: 4 · Confidence: 1_
