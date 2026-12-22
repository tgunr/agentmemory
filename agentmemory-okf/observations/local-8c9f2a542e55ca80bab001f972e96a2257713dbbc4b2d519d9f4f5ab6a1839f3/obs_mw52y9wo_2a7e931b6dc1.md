---
type: FileRead
title: Offsite ZFS replication scripts retrieved via SSH
description: root@10.1.2.1 cat of four offsite sync/seeding scripts
resource: agentmemory://observation/obs_mw52y9wo_2a7e931b6dc1
tags: ["ZFS replication", "syncoid", "offsite backup", "receive_resume_token", "ZFS send/receive", "fileread"]
timestamp: 2026-11-06T14:38:54.115961+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 6
confidence: 1
---
# Summary

Retrieved the contents of four offsite replication shell scripts from root@10.1.2.1. The scripts manage ZFS offsite backups using syncoid and raw zfs send/receive, including seeding the data and repository datasets, anchor synchronization of three datasets, and a resumable reseed of alpha/sources from a May 31 snapshot after the offsite pool was previously full.

## Facts
- Scripts use syncoid with SSH key /root/.ssh/id_rsa.pve.root to replicate to root@syncoid.polymicro.net:data1
- offsite-anchor-sync.sh syncs alpha/sources, alpha/repository, and alpha/data to offsite pool data1
- offsite-data-seed.sh seeds alpha/data with a 6-attempt retry loop, 120s sleep between failures
- offsite-repo-seed.sh seeds alpha/repository with 3 attempts, 60s sleep, then unpauses destination_2 in /etc/syncoid/syncoid.conf
- offsite-sources-reseed.sh reseeds alpha/sources from snapshot autosnap_2026-05-31_04:03:29_daily using ZFS send/receive with receive_resume_token support
- syncoid.conf previously had destination_2 for repository commented out with note "PAUSED 2026-11-03 (offsite pool full)"
- Transfers use mbuffer and pv for throughput monitoring and progress display

## Concepts
- ZFS replication
- syncoid
- offsite backup
- receive_resume_token
- ZFS send/receive

## Files
- `/root/offsite-anchor-sync.sh`
- `/root/offsite-data-seed.sh`
- `/root/offsite-repo-seed.sh`
- `/root/offsite-sources-reseed.sh`
- `/etc/syncoid/syncoid.conf`

_Importance: 6 · Confidence: 1_
