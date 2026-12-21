---
type: CommandRun
title: Syncoid/sanoid replication status check on pve host
description: SSH to pve.root inspected sanoid cron/systemd and syncoid logs for beta, alpha, and dpool datasets
resource: agentmemory://observation/obs_mvzg0839_17fffbdad879
tags: ["ZFS replication", "syncoid", "sanoid", "systemd timer", "ZFS snapshot management", "commandrun"]
timestamp: 2026-11-02T15:57:43.026334+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

An SSH diagnostic command on pve gathered sanoid configuration and syncoid replication logs. Replication to tank/beta and alpha datasets is mostly completing incrementally, but cnc targets are blocked by missing snapshot matches, remote snapshot pruning over SSH to syncoid.polymicro.net is failing, and dpool.log shows critical errors requiring investigation.

## Facts
- Host is pve; sanoid at /usr/sbin/sanoid with cron entry in /etc/cron.d/sanoid (commented 15-min cadence plus direct invocation)
- Systemd units present: sanoid.service, sanoid-prune.service, sanoid.timer
- Dataset tank/beta/3cl/cnc blocked: target exists but has no matching snapshots; syncoid refuses to destroy existing target
- Successful incremental sends: beta/3cl/design (~4 KB), beta/3cl/laser (~4 KB), beta/ai/ollama (~36 KB), alpha/data (~97 KB), alpha/sources (~2.0 GB), alpha/repository (~5 KB)
- Remote snapshot cleanup failing via ssh to root@syncoid.polymicro.net: zfs destroy on data1/data, data1/sources, data1/repository returning failures
- /var/log/syncoid/dpool.log contains CRITICAL ERROR entries (details truncated)
- --exclude option deprecated in favor of --exclude-datasets (alpha/data log warning)

## Concepts
- ZFS replication
- syncoid
- sanoid
- systemd timer
- ZFS snapshot management

## Files
- `/etc/cron.d/sanoid`
- `/usr/sbin/sanoid`
- `/lib/systemd/system/sanoid.service`
- `/lib/systemd/system/sanoid-prune.service`
- `/lib/systemd/system/sanoid.timer`
- `/var/log/syncoid/beta/3cl.log`
- `/var/log/syncoid/beta/ai.log`
- `/var/log/syncoid/alpha/data.log`
- `/var/log/syncoid/alpha/sources.log`
- `/var/log/syncoid/alpha/repository.log`
- `/var/log/syncoid/dpool.log`

_Importance: 5 · Confidence: 1_
