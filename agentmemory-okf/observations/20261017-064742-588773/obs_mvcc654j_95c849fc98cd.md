---
type: CommandRun
title: Read Syncoid configuration via SSH
description: Inspecting backup replication settings on pve.root
resource: agentmemory://observation/obs_mvcc654j_95c849fc98cd
tags: ["ZFS replication", "syncoid", "data retention policy", "INI configuration", "backup automation", "commandrun"]
timestamp: 2026-10-17T11:51:38.608979+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

The user executed a remote sed command via SSH to extract lines 80-220 of /etc/syncoid/syncoid.conf. This reveals the backup schedules, retention policies, and remote destination mappings for the ZFS dataset replication infrastructure.

## Facts
- Syncoid configuration uses INI-style sections for ZFS dataset replication.
- Templates define frequency and retention policies (local/remote) for different time scales (hourly, daily, weekly, etc.).
- Specific datasets like 'alpha/repository' and 'alpha/sources' replicate to remote destination 'root@syncoid.polymicro.net:data1/'.
- Some tasks use 'option_skip_parent = true' and 'option_recursive = true' to control ZFS dataset traversal.
- Exclusion patterns are used in 'alpha/sources' (e.g., build, dist, target, .git).

## Concepts
- ZFS replication
- syncoid
- data retention policy
- INI configuration
- backup automation

## Files
- `/etc/syncoid/syncoid.conf`

_Importance: 5 · Confidence: 1_
