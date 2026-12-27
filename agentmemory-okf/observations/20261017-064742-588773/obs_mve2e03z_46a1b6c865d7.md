---
type: decision
title: Syncoid config cleanup: remove stale blocks and exclude podman layers
description: Recorded in agent memory after add action
resource: agentmemory://observation/obs_mve2e03z_46a1b6c865d7
tags: ["syncoid", "ZFS dataset replication", "podman container layers", "cron regeneration", "dataset exclusion", "decision"]
timestamp: 2026-10-18T16:53:21.398222+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 6
confidence: 1
---
# Summary

Stale syncoid.conf dataset blocks referencing non-existent pve.root datasets need removal with cron regeneration. Separately, recursive sync of dpool pulls short-lived podman container layers causing an error storm, so the [dpool] entry should exclude dpool/podmod/.* datasets.

## Facts
- Stale syncoid.conf blocks [alpha/windows] and [beta/data] reference non-existent datasets (alpha/windows, beta/data do not exist on pve.root)
- Action required: remove those blocks and regenerate cron
- dpool/podman error storm caused by option_recursive=true pulling short-lived container layers
- Add option_exclude_datasets = "dpool/podmod/.*" to the [dpool] entry
- Memory now at 83% usage (1,839/2,200 chars), 5 entries

## Concepts
- syncoid
- ZFS dataset replication
- podman container layers
- cron regeneration
- dataset exclusion

_Importance: 6 · Confidence: 1_
