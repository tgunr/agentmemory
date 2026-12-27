---
type: CommandRun
title: Syncoid alpha/sources replication failing: destination out of space and snapshot missing
description: SSH to pve.root inspecting /var/log/syncoid/alpha/sources.log
resource: agentmemory://observation/obs_mvds99tf_84f26f32fa1c
tags: ["ZFS replication", "Syncoid", "out of space", "snapshot retention", "incremental send/receive", "commandrun"]
timestamp: 2026-10-18T12:09:44.688512+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 7
confidence: 1
---
# Summary

Syncoid replication of alpha/sources to polymicro.net is failing repeatedly. Destination data1/sources reports out of space, causing broken-pipe aborts. A subsequent resume attempt failed because the original hourly snapshot was pruned, forcing a full re-send of ~502.7 GB. Cleanup of stale syncoid snapshots also failed. The job needs destination space remediation and snapshot retention review.

## Facts
- Log path: /var/log/syncoid/alpha/sources.log on host pve.root
- Syncing dataset alpha/sources to root@syncoid.polymicro.net:data1/sources (~502.7 GB incremental)
- Secondary target tank/alpha/sources also referenced
- Failure: "cannot receive incremental stream: out of space" on destination
- mbuffer Broken pipe errors during send/receive
- Resume failed: initial-send snapshot alpha/sources@autosnap_2026-10-17_22:00:20_hourly no longer exists
- Snapshot destroy commands failed: "could not find any snapshots to destroy"
- Syncoid resetting partially receive state because snapshot source no longer exists
- Deprecated --exclude option warnings present

## Concepts
- ZFS replication
- Syncoid
- out of space
- snapshot retention
- incremental send/receive

## Files
- `/var/log/syncoid/alpha/sources.log`

_Importance: 7 · Confidence: 1_
